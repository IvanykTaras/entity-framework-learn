# EF Core 10 — przewodnik od podstaw do zaawansowanego użycia

> Praktyczna referencja dla osoby zaczynającej z EF Core, która chce dojść do poziomu produkcyjnego.
>
> **Stos:** .NET 10, EF Core 10 LTS, PostgreSQL, Npgsql 10  
> **Język:** C#  
> **Ostatnia weryfikacja:** 2026-08-14  
> **Szybka ściąga:** [EF-Core-Cheat-Sheet.md](./EF-Core-Cheat-Sheet.md)

## Jak korzystać z tego przewodnika

Nie traktuj EF Core jako generatora magicznego SQL. Traktuj go jako warstwę, która:

1. buduje model mapowania między obiektami C# i bazą;
2. tłumaczy część LINQ na SQL providera;
3. śledzi zmiany w krótkim unit of work;
4. zapisuje zmiany w odpowiedniej kolejności;
5. pozwala kontrolować schemat, diagnostykę i wydajność.

Najważniejsza umiejętność zaawansowanego użytkownika EF Core to umieć odpowiedzieć na pytania:

- jaki SQL zostanie wykonany;
- ile roundtripów do bazy wykona operacja;
- które obiekty są śledzone;
- kto jest źródłem prawdy — model czy baza;
- co się stanie, gdy drugi użytkownik zmieni ten sam rekord;
- jak zachowa się kod przy dużej ilości danych;
- czy zachowanie testu odpowiada prawdziwemu PostgreSQL.

---

## Spis treści

1. [Model mentalny EF Core](#1-model-mentalny-ef-core)
2. [Pierwsza aplikacja z PostgreSQL](#2-pierwsza-aplikacja-z-postgresql)
3. [Poprawna konfiguracja `DbContext`](#3-poprawna-konfiguracja-dbcontext)
4. [Projektowanie modelu domenowego i relacji](#4-projektowanie-modelu-domenowego-i-relacji)
5. [Fluent API i organizacja konfiguracji](#5-fluent-api-i-organizacja-konfiguracji)
6. [Zapytania LINQ i translacja do SQL](#6-zapytania-linq-i-translacja-do-sql)
7. [Tracking, detached entities i grafy](#7-tracking-detached-entities-i-grafy)
8. [Zapisywanie danych, transakcje i współbieżność](#8-zapisywanie-danych-transakcje-i-współbieżność)
9. [Migracje i database-first](#9-migracje-i-database-first)
10. [Wydajność](#10-wydajność)
11. [Diagnostyka, logowanie i interceptory](#11-diagnostyka-logowanie-i-interceptory)
12. [Testowanie](#12-testowanie)
13. [Zaawansowane funkcje PostgreSQL/Npgsql](#13-zaawansowane-funkcje-postgresqlnpgsql)
14. [Checklista produkcyjna](#14-checklista-produkcyjna)
15. [Dalsza nauka i źródła](#15-dalsza-nauka-i-źródła)

---

## 1. Model mentalny EF Core

### 1.1. Najważniejsze elementy

| Element | Odpowiedzialność |
|---|---|
| Encja | Klasa C#, której instancja reprezentuje rekord lub agregat danych |
| `DbContext` | Unit of work, mapa modelu i brama do bazy |
| `DbSet<TEntity>` | Punkt dostępu do encji danego typu |
| Provider | Tłumaczy operacje EF Core na konkretną bazę, tutaj PostgreSQL |
| LINQ | Typowane wyrażenia opisujące zapytanie |
| Model EF | Metadata opisujące tabele, kolumny, klucze, relacje i konwersje |
| Change tracker | Rejestr śledzonych encji, ich wartości i stanów |
| Migration | Wersjonowana zmiana schematu bazy |

Schemat przepływu:

```text
C# / LINQ
    ↓
  EF Core model + query translator
    ↓
  Npgsql provider
    ↓
  SQL PostgreSQL
    ↓
  wynik / materializacja encji
```

### 1.2. EF Core nie jest bazą danych

EF Core nie eliminuje potrzeby rozumienia:

- kluczy i indeksów;
- transakcji i izolacji;
- planów zapytań;
- ograniczeń relacyjnych;
- blokad i współbieżności;
- typów danych PostgreSQL;
- kosztu przesyłania danych.

ORM upraszcza kod aplikacji, ale może także ukryć nieefektywny SQL. Dlatego przy problemie z wydajnością zawsze sprawdź zarówno kod LINQ, jak i SQL oraz plan bazy.

### 1.3. Unit of work

Typowy unit of work wygląda tak:

```text
1. Utwórz krótko żyjący DbContext.
2. Odczytaj dane albo dodaj encje.
3. Wykonaj reguły biznesowe.
4. Wywołaj SaveChangesAsync.
5. Obsłuż błąd / concurrency.
6. Zakończ i zwolnij DbContext.
```

Nie trzymaj jednego kontekstu przez całe życie aplikacji. Długi lifetime powiększa tracker, zwiększa ryzyko konfliktów i utrudnia ustalenie granicy transakcji.

---

## 2. Pierwsza aplikacja z PostgreSQL

### 2.1. Utworzenie projektu

```bash
dotnet new webapi -n BlogApi --framework net10.0
cd BlogApi

dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet tool install --global dotnet-ef
```

Wszystkie paczki EF Core oraz provider Npgsql powinny mieć zgodną główną wersję `10.x`. W praktycznym projekcie przypnij dokładną wersję zatwierdzoną przez zespół i aktualizuj ją świadomie.

### 2.2. Konfiguracja connection stringa

`appsettings.json`:

```json
{
  "ConnectionStrings": {
    "Blogging": "Host=localhost;Port=5432;Database=blogging;Username=app;Password=dev-only-password"
  }
}
```

Wartość pokazana powyżej jest przykładem developerskim. W produkcji użyj sekretów lub zmiennych środowiskowych i nigdy nie commituj prawdziwego hasła.

### 2.3. Encje

Zaczniemy od prostego modelu, który pozwala pokazać większość podstawowych operacji:

```csharp
public sealed class Blog
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public bool IsDeleted { get; set; }
    public DateTime CreatedAtUtc { get; set; }

    public List<Post> Posts { get; } = [];
}

public sealed class Post
{
    public int Id { get; set; }
    public required string Title { get; set; }
    public string Content { get; set; } = string.Empty;
    public bool IsPublished { get; set; }
    public bool IsArchived { get; set; }
    public DateTime? PublishedAtUtc { get; set; }

    public int BlogId { get; set; }
    public Blog Blog { get; set; } = null!;
}
```

Właściwość `BlogId` jest foreign key, a `Blog` i `Posts` są navigation properties. Konwencje EF Core potrafią rozpoznać taki model, ale w aplikacji produkcyjnej jawnie konfiguruj ważne reguły.

### 2.4. `DbContext`

```csharp
using Microsoft.EntityFrameworkCore;

public sealed class BloggingDbContext(
    DbContextOptions<BloggingDbContext> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Blog>(blog =>
        {
            blog.ToTable("blogs");
            blog.HasKey(x => x.Id);
            blog.Property(x => x.Name).HasMaxLength(200).IsRequired();
            blog.Property(x => x.CreatedAtUtc)
                .HasDefaultValueSql("now()")
                .ValueGeneratedOnAdd();

            blog.HasQueryFilter(x => !x.IsDeleted);
        });

        modelBuilder.Entity<Post>(post =>
        {
            post.ToTable("posts");
            post.HasKey(x => x.Id);
            post.Property(x => x.Title).HasMaxLength(300).IsRequired();

            post.HasOne(x => x.Blog)
                .WithMany(x => x.Posts)
                .HasForeignKey(x => x.BlogId)
                .OnDelete(DeleteBehavior.Cascade);
        });
    }
}
```

### 2.5. Rejestracja w ASP.NET Core

W `Program.cs`:

```csharp
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

var connectionString = builder.Configuration
    .GetConnectionString("Blogging")
    ?? throw new InvalidOperationException(
        "Connection string 'Blogging' was not found.");

builder.Services.AddDbContext<BloggingDbContext>(options =>
    options.UseNpgsql(
        connectionString,
        npgsql => npgsql.EnableRetryOnFailure()));

builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

`AddDbContext` rejestruje kontekst jako scoped. W typowym API jeden request ma jeden kontekst, a zakończenie requestu kończy unit of work.

### 2.6. Pierwsza migracja

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet run
```

Po zmianie modelu generujesz kolejną migrację, przeglądasz ją i dopiero stosujesz do środowiska.

---

## 3. Poprawna konfiguracja `DbContext`

### 3.1. Lifetime i thread safety

`DbContext`:

- nie jest thread-safe;
- nie powinien być używany równolegle przez kilka operacji;
- powinien być krótko żyjący;
- należy zwolnić po zakończeniu unit of work;
- po niektórych `InvalidOperationException` nie powinien być dalej używany.

Nie rób tego:

```csharp
// ŹLE: równoległe użycie jednego DbContext.
var blogsTask = db.Blogs.ToListAsync(cancellationToken);
var postsTask = db.Posts.ToListAsync(cancellationToken);
await Task.WhenAll(blogsTask, postsTask);
```

Jeśli równoległość jest rzeczywiście potrzebna, utwórz osobny kontekst dla każdej operacji przez factory.

### 3.2. `IDbContextFactory`

```csharp
builder.Services.AddPooledDbContextFactory<BloggingDbContext>(options =>
    options.UseNpgsql(connectionString));
```

```csharp
public sealed class BlogReader(
    IDbContextFactory<BloggingDbContext> contextFactory)
{
    public async Task<IReadOnlyList<Blog>> GetBlogsAsync(
        CancellationToken cancellationToken)
    {
        await using var db = await contextFactory
            .CreateDbContextAsync(cancellationToken);

        return await db.Blogs
            .AsNoTracking()
            .OrderBy(x => x.Name)
            .ToListAsync(cancellationToken);
    }
}
```

Factory jest przydatna w Blazorze, background services, aplikacjach z wieloma unit of workami w jednym scope i scenariuszach, w których lifetime requestu jest zbyt długi.

### 3.3. Pooling

```csharp
builder.Services.AddDbContextPool<BloggingDbContext>(options =>
    options.UseNpgsql(connectionString));
```

Pooling ponownie używa instancji kontekstu. Nie przechowuj w nim stanu, który powinien zmieniać się między requestami, np. tenant ID ustawianego jako zwykłe pole. Jeśli używasz scoped zależności albo filtrów tenantowych, dokładnie sprawdź resetowanie stanu.

### 3.4. `OnConfiguring` kontra DI

```csharp
// Dobry minimalny przykład konsolowy.
protected override void OnConfiguring(DbContextOptionsBuilder options)
    => options.UseNpgsql(connectionString);
```

W aplikacji webowej preferuj konfigurację przez DI. `OnConfiguring` jest wygodny w małym przykładzie, ale łatwo doprowadzić w nim do connection stringów w kodzie i trudniejszego testowania.

### 3.5. Środowisko i sekrety

Zasada:

```text
lokalnie       → User Secrets / zmienna środowiskowa
CI             → secret store CI
produkcja      → secret manager / managed identity, jeśli dostępne
repozytorium   → tylko placeholder i dokumentacja nazwy zmiennej
```

Nie loguj connection stringów, haseł, tokenów ani wrażliwych wartości parametrów.

---

## 4. Projektowanie modelu domenowego i relacji

### 4.1. Konwencje, annotations, Fluent API

EF Core buduje model w przybliżeniu w tej kolejności:

1. konwencje;
2. data annotations;
3. Fluent API.

Fluent API ma najwyższy priorytet. Używaj go do reguł mapowania, które powinny być widoczne w warstwie persistence, a nie w klasie domenowej.

```csharp
modelBuilder.Entity<Post>()
    .Property(x => x.Title)
    .HasMaxLength(300)
    .IsRequired();
```

Data annotation jest krótkie:

```csharp
[MaxLength(300)]
public required string Title { get; set; }
```

Nie mieszaj wielu źródeł konfiguracji bez powodu. Gdy coś zachowuje się inaczej niż oczekujesz, najpierw sprawdź priorytet konfiguracji.

### 4.2. Klucze

```csharp
modelBuilder.Entity<Blog>()
    .HasKey(x => x.Id);
```

EF Core rozpoznaje typowe nazwy `Id` i `<TypeName>Id`. Jawnie konfiguruj:

- klucze złożone;
- klucze alternatywne;
- nietypowe klucze naturalne;
- wymagania dotyczące generowania wartości.

```csharp
modelBuilder.Entity<LocaleText>()
    .HasKey(x => new { x.ResourceId, x.Culture });
```

### 4.3. Relacja 1:N

```csharp
modelBuilder.Entity<Post>()
    .HasOne(x => x.Blog)
    .WithMany(x => x.Posts)
    .HasForeignKey(x => x.BlogId)
    .OnDelete(DeleteBehavior.Cascade);
```

Zdecyduj jawnie, czy usunięcie parenta ma:

- usunąć dzieci (`Cascade`);
- ustawić nullable FK na `null` (`SetNull`);
- zabronić usunięcia (`Restrict` / `NoAction`).

Cascade może być poprawny dla `Blog` → `Post`, ale niekoniecznie dla danych finansowych lub audytowych.

### 4.4. Relacja 1:1

```csharp
modelBuilder.Entity<User>()
    .HasOne(x => x.Profile)
    .WithOne(x => x.User)
    .HasForeignKey<UserProfile>(x => x.UserId);
```

### 4.5. Relacja N:N

Jeśli tabela pośrednia nie ma dodatkowych danych:

```csharp
public sealed class Post
{
    public int Id { get; set; }
    public List<Tag> Tags { get; } = [];
}

public sealed class Tag
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public List<Post> Posts { get; } = [];
}

modelBuilder.Entity<Post>()
    .HasMany(x => x.Tags)
    .WithMany(x => x.Posts);
```

Jeśli relacja ma `CreatedAt`, kolejność, rolę albo autora, utwórz jawną encję `PostTag`:

```csharp
public sealed class PostTag
{
    public int PostId { get; set; }
    public int TagId { get; set; }
    public DateTime AddedAtUtc { get; set; }

    public Post Post { get; set; } = null!;
    public Tag Tag { get; set; } = null!;
}

modelBuilder.Entity<PostTag>()
    .HasKey(x => new { x.PostId, x.TagId });
```

### 4.6. Owned types i complex types

Complex type służy do wartości bez własnej tożsamości encji:

```csharp
public sealed class Address
{
    public required string City { get; set; }
    public required string Street { get; set; }
}

public sealed class Customer
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public Address Address { get; set; } = new();
}

modelBuilder.Entity<Customer>()
    .ComplexProperty(x => x.Address);
```

Używaj complex type, gdy `Address` nie jest osobnym agregatem. Jeśli adres ma własny cykl życia, referencje i zapytania, może być pełną encją.

### 4.7. Indeksy

```csharp
modelBuilder.Entity<Post>()
    .HasIndex(x => new { x.BlogId, x.PublishedAtUtc });

modelBuilder.Entity<Blog>()
    .HasIndex(x => x.Name)
    .IsUnique();
```

Indeks twórz z powodu konkretnego zapytania. Sprawdź selektywność i koszt zapisu. Każdy indeks przyspiesza pewne odczyty, ale powiększa bazę i obciąża `INSERT`/`UPDATE`/`DELETE`.

### 4.8. Nullability

Nullable reference types powinny współgrać z opcjonalnością kolumn:

```csharp
public required string Title { get; set; } // wymagane
public string? Subtitle { get; set; }      // opcjonalne
```

Nie używaj `= null!` jako sposobu na ukrycie nieprzemyślanego modelu. Jest właściwe dla navigation properties inicjalizowanych przez EF, ale powinno być świadomą decyzją.

---

## 5. Fluent API i organizacja konfiguracji

### 5.1. `IEntityTypeConfiguration`

Rozdziel konfigurację encji na osobne pliki:

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

public sealed class BlogConfiguration : IEntityTypeConfiguration<Blog>
{
    public void Configure(EntityTypeBuilder<Blog> builder)
    {
        builder.ToTable("blogs");
        builder.HasKey(x => x.Id);
        builder.Property(x => x.Name)
            .HasMaxLength(200)
            .IsRequired();
    }
}
```

W kontekście:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfigurationsFromAssembly(
        typeof(BloggingDbContext).Assembly);
}
```

To ogranicza rozmiar `OnModelCreating` i pozwala testować mapowanie w sposób bardziej lokalny.

### 5.2. Pre-convention configuration

Jeśli reguła dotyczy wielu typów, rozważ konfigurację pre-convention:

```csharp
protected override void ConfigureConventions(
    ModelConfigurationBuilder configurationBuilder)
{
    configurationBuilder
        .Properties<decimal>()
        .HavePrecision(18, 2);

    configurationBuilder
        .Properties<string>()
        .HaveMaxLength(500);
}
```

Nie ustawiaj globalnego limitu, jeśli istnieją pola wymagające większej długości. Globalna konwencja jest wygodna, ale wpływa na cały model.

### 5.3. Debug view modelu

```csharp
Console.WriteLine(context.Model.ToDebugString());
```

Debug view pomaga sprawdzić:

- wykryte klucze;
- foreign keys;
- shadow properties;
- navigation properties;
- indeksy;
- wartości generowane przez bazę.

Gdy migracja albo relacja wygląda dziwnie, obejrzyj model zanim zaczniesz zmieniać kod losowo.

---

## 6. Zapytania LINQ i translacja do SQL

### 6.1. `IQueryable` i wykonanie odroczone

```csharp
IQueryable<Post> query = db.Posts;

if (!string.IsNullOrWhiteSpace(search))
{
    query = query.Where(x => x.Title.Contains(search));
}

var posts = await query
    .OrderBy(x => x.Title)
    .Take(50)
    .ToListAsync(cancellationToken);
```

Do momentu `ToListAsync` powstaje opis zapytania. Możesz go komponować. Nie materializuj za wcześnie.

### 6.2. Operatory materializujące

```csharp
await query.ToListAsync(cancellationToken);
await query.FirstAsync(cancellationToken);
await query.FirstOrDefaultAsync(cancellationToken);
await query.SingleAsync(cancellationToken);
await query.SingleOrDefaultAsync(cancellationToken);
await query.CountAsync(cancellationToken);
await query.AnyAsync(cancellationToken);
```

Wybór operatora wyraża regułę biznesową:

- `First` — interesuje Cię pierwszy rekord;
- `Single` — baza powinna zwrócić maksymalnie jeden rekord;
- `Any` — potrzebujesz odpowiedzi tak/nie, a nie listy;
- `Count` — potrzebujesz liczby.

### 6.3. Projekcja zamiast pełnych encji

```csharp
public sealed record PostSummary(
    int Id,
    string Title,
    string BlogName);

var summaries = await db.Posts
    .AsNoTracking()
    .Where(x => x.IsPublished)
    .OrderByDescending(x => x.PublishedAtUtc)
    .Select(x => new PostSummary(
        x.Id,
        x.Title,
        x.Blog.Name))
    .ToListAsync(cancellationToken);
```

Korzyści:

- mniejszy SELECT;
- mniejsza ilość danych w sieci;
- brak niepotrzebnego trackingu;
- jawny kontrakt odczytu;
- często prostsza kontrola bezpieczeństwa danych.

### 6.4. Filtrowanie i indeksy

```csharp
var recentPosts = await db.Posts
    .AsNoTracking()
    .Where(x => x.BlogId == blogId)
    .Where(x => x.PublishedAtUtc >= fromUtc)
    .OrderByDescending(x => x.PublishedAtUtc)
    .Take(100)
    .ToListAsync(cancellationToken);
```

Dla takiego zapytania kandydatem na indeks jest `(BlogId, PublishedAtUtc)`. Nie zakładaj jednak, że indeks zawsze pomoże — sprawdź plan PostgreSQL.

### 6.5. `Include` kontra projekcja

`Include` jest przydatne, gdy chcesz załadować encje do pracy z grafem:

```csharp
var blog = await db.Blogs
    .Include(x => x.Posts)
    .SingleAsync(x => x.Id == blogId, cancellationToken);
```

Projekcja jest lepsza dla endpointu odczytowego:

```csharp
var view = await db.Blogs
    .AsNoTracking()
    .Where(x => x.Id == blogId)
    .Select(x => new
    {
        x.Id,
        x.Name,
        Posts = x.Posts
            .Where(post => post.IsPublished)
            .OrderByDescending(post => post.PublishedAtUtc)
            .Select(post => new { post.Id, post.Title })
            .ToList()
    })
    .SingleOrDefaultAsync(cancellationToken);
```

Nie dodawaj `Include`, gdy finalnie projektujesz do DTO i nie potrzebujesz encji relacji.

### 6.6. Split query

Przy wielu kolekcjach pojedynczy JOIN może zwielokrotnić wiersze:

```csharp
var blogs = await db.Blogs
    .Include(x => x.Posts)
    .AsSplitQuery()
    .ToListAsync(cancellationToken);
```

`AsSplitQuery` ogranicza cartesian explosion, ale wykonuje kilka zapytań. Sprawdź trade-off na danych zbliżonych do produkcyjnych.

### 6.7. Paginacja

Offset:

```csharp
var page = await db.Posts
    .OrderBy(x => x.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync(cancellationToken);
```

Zawsze narzuć limit `pageSize` po walidacji. Nie pozwól klientowi żądać miliona rekordów.

Keyset:

```csharp
var nextPage = await db.Posts
    .Where(x => x.Id > lastSeenId)
    .OrderBy(x => x.Id)
    .Take(pageSize)
    .ToListAsync(cancellationToken);
```

Keyset zwykle lepiej działa przy głębokiej paginacji, ale wymaga stabilnego sortowania i kursora.

### 6.8. Tracking i read model

```csharp
var readModel = await db.Blogs
    .AsNoTracking()
    .Select(x => new { x.Id, x.Name })
    .ToListAsync(cancellationToken);
```

Jeśli odczyt nie prowadzi do modyfikacji przez ten sam kontekst, `AsNoTracking` jest dobrym domyślnym wyborem dla read modelu.

### 6.9. `GroupBy` i agregacje

```csharp
var stats = await db.Posts
    .Where(x => x.IsPublished)
    .GroupBy(x => x.BlogId)
    .Select(group => new
    {
        BlogId = group.Key,
        Posts = group.Count(),
        LastPublication = group.Max(x => x.PublishedAtUtc)
    })
    .ToListAsync(cancellationToken);
```

Sprawdzaj tłumaczenie operatorów na konkretnym providerze. LINQ, które działa w pamięci, nie musi działać po stronie PostgreSQL.

### 6.10. Ochrona przed client evaluation

Nie rób tego bez kontroli:

```csharp
// Pobiera wszystkie wiersze i filtruje w pamięci.
var posts = (await db.Posts.ToListAsync(cancellationToken))
    .Where(IsInteresting)
    .ToList();
```

Lepsze podejście:

```csharp
var posts = await db.Posts
    .Where(x => x.IsPublished && x.Title.Contains(search))
    .ToListAsync(cancellationToken);
```

Jeśli reguła nie daje się przetłumaczyć, zdecyduj jawnie, czy:

- zmienić regułę na translacyjną;
- pobrać mały, wcześniej ograniczony zbiór;
- użyć SQL/function mapping;
- zaakceptować operację w pamięci.

---

## 7. Tracking, detached entities i grafy

### 7.1. Stany encji

```text
Detached  → kontekst nie śledzi encji
Unchanged → śledzona, bez zmian
Added     → INSERT
Modified  → UPDATE
Deleted   → DELETE
```

```csharp
var entry = db.Entry(post);
Console.WriteLine(entry.State);
```

Encja z zapytania jest zwykle trackowana. Encja zwrócona z `AsNoTracking` nie jest automatycznie śledzona.

### 7.2. Naturalny update

Najbezpieczniejszy update wygląda tak:

```csharp
var post = await db.Posts
    .SingleAsync(x => x.Id == request.Id, cancellationToken);

post.Title = request.Title;
post.Content = request.Content;

await db.SaveChangesAsync(cancellationToken);
```

EF wykrywa zmianę względem snapshotu i generuje update. Walidacja, autoryzacja i decyzja, które pola można zmienić, pozostają odpowiedzialnością aplikacji.

### 7.3. Dlaczego `Update` bywa niebezpieczne

```csharp
// Ryzykowne dla DTO i grafów.
db.Update(dtoMappedEntity);
await db.SaveChangesAsync(cancellationToken);
```

`Update` może oznaczyć cały graf jako `Modified`. Możesz wtedy:

- nadpisać pola, których klient nie powinien zmieniać;
- wysłać większy UPDATE niż potrzebujesz;
- potraktować nowe i istniejące obiekty niewłaściwie;
- stracić kontrolę nad usuwaniem elementów grafu.

Preferuj odczyt istniejącego obiektu i jawne przypisanie dozwolonych pól.

### 7.4. Attach i ręczne stany

Gdy naprawdę potrzebujesz aktualizacji odłączonej encji:

```csharp
var stub = new Post { Id = request.Id };
db.Attach(stub);

stub.Title = request.Title;
db.Entry(stub).Property(x => x.Title).IsModified = true;

await db.SaveChangesAsync(cancellationToken);
```

Ten wzorzec jest wydajny, ale wymaga świadomej kontroli autoryzacji, istnienia rekordu i współbieżności.

### 7.5. `ChangeTracker.DebugView`

```csharp
Console.WriteLine(db.ChangeTracker.DebugView.LongView);
```

Użyj go, gdy:

- EF nie zapisuje zmiany;
- relacja ma nieoczekiwany stan;
- migracja wykrywa shadow FK;
- graf po `Attach` ma złe stany;
- chcesz zobaczyć wartości original/current.

---

## 8. Zapisywanie danych, transakcje i współbieżność

### 8.1. `SaveChangesAsync`

```csharp
db.Blogs.Add(new Blog
{
    Name = "EF Core",
    CreatedAtUtc = DateTime.UtcNow
});

await db.SaveChangesAsync(cancellationToken);
```

`SaveChangesAsync`:

- wykrywa zmiany śledzonych encji;
- ustala kolejność operacji wynikającą z relacji;
- zapisuje INSERT/UPDATE/DELETE;
- dla relacyjnych baz zwykle otacza zestaw operacji transakcją;
- może batchować polecenia;
- może zgłosić wyjątki constraintów i concurrency.

### 8.2. Bulk update i delete

```csharp
var archived = await db.Posts
    .Where(x => x.BlogId == blogId && !x.IsPublished)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(x => x.IsArchived, true), cancellationToken);

var deleted = await db.Posts
    .Where(x => x.IsArchived && x.CreatedAtUtc < cutoff)
    .ExecuteDeleteAsync(cancellationToken);
```

Zalety:

- brak materializacji rekordów;
- brak kosztu trackera;
- pojedyncza operacja SQL na dużym zbiorze;
- dobry wybór dla prostych, masowych zmian.

Ograniczenia:

- wykonują się natychmiast;
- nie aktualizują już załadowanych encji;
- omijają automatyczny change tracking;
- nie implementują za Ciebie concurrency;
- nie służą do dodawania nowych rekordów.

### 8.3. Jawna transakcja

```csharp
await using var transaction = await db.Database
    .BeginTransactionAsync(cancellationToken);

try
{
    var blog = new Blog
    {
        Name = "New blog",
        CreatedAtUtc = DateTime.UtcNow
    };

    db.Blogs.Add(blog);
    await db.SaveChangesAsync(cancellationToken);

    db.Posts.Add(new Post
    {
        BlogId = blog.Id,
        Title = "First post"
    });
    await db.SaveChangesAsync(cancellationToken);

    await transaction.CommitAsync(cancellationToken);
}
catch
{
    await transaction.RollbackAsync(cancellationToken);
    throw;
}
```

Jawna transakcja jest potrzebna, gdy musisz objąć atomowością kilka zapisów, odczyt i zapis albo kilka operacji wykonywanych w jednym kontekście.

### 8.4. Retry strategy i transakcja

Jeśli używasz `EnableRetryOnFailure`, wykonuj własną transakcję w execution strategy:

```csharp
var strategy = db.Database.CreateExecutionStrategy();

await strategy.ExecuteAsync(async () =>
{
    await using var transaction = await db.Database
        .BeginTransactionAsync(cancellationToken);

    // Cały delegat powinien być bezpieczny do ponowienia.
    await db.SaveChangesAsync(cancellationToken);

    await transaction.CommitAsync(cancellationToken);
});
```

Retry może powtórzyć delegat. Nie umieszczaj w nim nieidempotentnego wysyłania maila albo publikacji komunikatu bez odpowiedniego mechanizmu outbox/idempotencji.

### 8.5. Optimistic concurrency

Optimistic concurrency zakłada, że konflikt jest rzadki, ale trzeba go wykryć.

PostgreSQL przez Npgsql może użyć wewnętrznej kolumny `xmin` przez standardową konfigurację `uint` + `IsRowVersion`:

```csharp
public sealed class Post
{
    public int Id { get; set; }
    public required string Title { get; set; }
    public uint Version { get; private set; }
}

modelBuilder.Entity<Post>()
    .Property(x => x.Version)
    .IsRowVersion();
```

Obsłuż konflikt na granicy przypadku użycia:

```csharp
try
{
    await db.SaveChangesAsync(cancellationToken);
}
catch (DbUpdateConcurrencyException)
{
    // Warianty: pokaż konflikt, odczytaj świeżą wersję,
    // wykonaj kontrolowany merge albo odrzuć zapis.
    throw;
}
```

Nie używaj automatycznego „ostatni zapis wygrywa” bez decyzji biznesowej.

### 8.6. Wyjątki zapisu

```csharp
try
{
    await db.SaveChangesAsync(cancellationToken);
}
catch (DbUpdateConcurrencyException ex)
{
    // Konflikt wersji / usunięcie rekordu przez innego użytkownika.
    throw new ConflictException("Dane zostały zmienione.", ex);
}
catch (DbUpdateException ex)
{
    // Constraint, FK, unique index albo błąd providera.
    throw new PersistenceException("Nie udało się zapisać danych.", ex);
}
```

Nie zwracaj użytkownikowi surowego connection stringa ani pełnego SQL z parametrami.

---

## 9. Migracje i database-first

### 9.1. Kto jest źródłem prawdy?

| Źródło prawdy | Podejście |
|---|---|
| Model C# | code-first + migrations |
| Istniejący schemat PostgreSQL | database-first + reverse engineering |
| Prototyp/test | czasem `EnsureCreated`, bez historii migracji |

Nie utrzymuj ręcznie dwóch niezależnych źródeł prawdy bez procesu porównywania.

### 9.2. Code-first workflow

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update

# Zmiana modelu:
dotnet ef migrations add AddPublishingToPost
dotnet ef database update
```

Przed commitnięciem migracji sprawdź:

- czy zmiana nie usuwa przypadkiem danych;
- czy nowa kolumna wymagana ma wartość dla istniejących rekordów;
- czy indeks nie blokuje dużej tabeli przez zbyt długi czas;
- czy typ PostgreSQL jest właściwy;
- czy migracja działa zarówno na pustej, jak i aktualnej bazie.

### 9.3. Skrypty SQL

```bash
dotnet ef migrations script \
  --from PreviousMigration \
  --to AddPublishingToPost \
  -o artifacts/migrate.sql

dotnet ef migrations script --idempotent -o artifacts/migrate-idempotent.sql
```

Skrypt idempotentny może być uruchamiany na bazie z różnym poziomem migracji. Nadal wymaga review i procesu deploymentu.

### 9.4. Osobny projekt z migracjami

```bash
dotnet ef migrations add AddTags \
  --project BlogApi.Data \
  --startup-project BlogApi

dotnet ef database update \
  --project BlogApi.Data \
  --startup-project BlogApi
```

`--project` wskazuje projekt, w którym mają powstać migracje. `--startup-project` wskazuje aplikację, z której EF pobierze konfigurację i usługę.

### 9.5. Design-time `DbContext`

Jeśli narzędzia nie potrafią utworzyć kontekstu, rozważ `IDesignTimeDbContextFactory<TContext>`:

```csharp
public sealed class BloggingDbContextFactory
    : IDesignTimeDbContextFactory<BloggingDbContext>
{
    public BloggingDbContext CreateDbContext(string[] args)
    {
        var options = new DbContextOptionsBuilder<BloggingDbContext>()
            .UseNpgsql(
                "Host=localhost;Database=blogging;Username=app;Password=dev")
            .Options;

        return new BloggingDbContext(options);
    }
}
```

Nie wpisuj prawdziwych sekretów do fabryki design-time. Użyj konfiguracji developerskiej albo zmiennych środowiskowych.

### 9.6. Reverse engineering PostgreSQL

```bash
dotnet ef dbcontext scaffold \
  "Host=localhost;Database=blogging;Username=app;Password=dev-password" \
  Npgsql.EntityFrameworkCore.PostgreSQL \
  --context BloggingDbContext \
  --context-dir Data \
  --output-dir Data/Entities \
  --no-onconfiguring \
  --use-database-names
```

Scaffolding pomaga zacząć z istniejącą bazą, ale wygenerowany kod nie zastępuje decyzji o granicach domeny, agregatach, DTO i zasadach aktualizacji.

### 9.7. `EnsureCreated`

```csharp
await db.Database.EnsureCreatedAsync(cancellationToken);
```

Używaj przede wszystkim do testów i prototypów. `EnsureCreated` nie tworzy historii migracji i nie jest zamiennikiem migracji dla rozwijanego systemu.

---

## 10. Wydajność

### 10.1. Zacznij od pomiaru

Nie optymalizuj na podstawie intuicji. Zmierz:

- czas zapytania;
- czas po stronie bazy;
- liczbę roundtripów;
- liczbę zwróconych wierszy;
- rozmiar wyniku;
- czas materializacji;
- koszt trackingu;
- plan wykonania PostgreSQL.

### 10.2. Ogranicz ilość danych

```csharp
var items = await db.Posts
    .AsNoTracking()
    .Where(x => x.IsPublished)
    .OrderByDescending(x => x.PublishedAtUtc)
    .Select(x => new PostSummary(
        x.Id,
        x.Title,
        x.Blog.Name))
    .Take(100)
    .ToListAsync(cancellationToken);
```

Najczęściej skuteczniejsze jest wysłanie mniejszego SQL niż stosowanie zaawansowanych optymalizacji samego EF.

### 10.3. Unikaj N+1

Podejrzany wzorzec:

```csharp
var blogs = await db.Blogs.ToListAsync(cancellationToken);

foreach (var blog in blogs)
{
    // Przy lazy loading może wykonać osobny SELECT dla każdego bloga.
    Console.WriteLine(blog.Posts.Count);
}
```

Lepsza agregacja:

```csharp
var blogs = await db.Blogs
    .Select(x => new
    {
        x.Id,
        x.Name,
        PostCount = x.Posts.Count
    })
    .ToListAsync(cancellationToken);
```

Albo jawny `Include`, jeśli naprawdę potrzebujesz pełnych encji.

### 10.4. Cartesian explosion i split query

Kilka kolekcji w jednym zapytaniu może powielić dane parenta w wyniku JOIN. `AsSplitQuery()` dzieli operację na osobne zapytania:

```csharp
var blogs = await db.Blogs
    .Include(x => x.Posts)
    .AsSplitQuery()
    .ToListAsync(cancellationToken);
```

To nie jest zawsze szybsze. Przy każdej decyzji sprawdź liczbę zapytań, czas i rozmiar wyniku.

### 10.5. `AsNoTracking`

```csharp
var recent = await db.Posts
    .AsNoTracking()
    .Where(x => x.PublishedAtUtc >= fromUtc)
    .ToListAsync(cancellationToken);
```

Tracking jest potrzebny do wygodnego update’u, ale read-only endpoint nie musi płacić jego kosztu.

### 10.6. Bulk operations

```csharp
await db.Posts
    .Where(x => x.BlogId == blogId)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(x => x.IsArchived, true), cancellationToken);
```

Używaj, gdy modyfikacja jest jednorodna i nie potrzebujesz logiki na każdej encji. Jeśli każda encja wymaga reguł domenowych, tracking może być właściwszy.

### 10.7. Indeksy i SQL

```csharp
modelBuilder.Entity<Post>()
    .HasIndex(x => new { x.BlogId, x.PublishedAtUtc });
```

Indeks dobieraj do:

- warunków `WHERE`;
- kolejności `ORDER BY`;
- cardinality i selektywności;
- częstotliwości zapytania;
- kosztu zapisu.

Nawet najlepszy indeks nie pomoże, jeśli filtrujesz po funkcji, pobierasz wszystkie kolumny albo zwracasz cały zbiór bez limitu.

### 10.8. Compiled queries

Compiled queries są optymalizacją dla bardzo często wykonywanych i zmierzonych zapytań:

```csharp
private static readonly Func<BloggingDbContext, int, IAsyncEnumerable<Post>>
    PublishedPostsByBlog =
        EF.CompileAsyncQuery(
            (BloggingDbContext db, int blogId) => db.Posts
                .AsNoTracking()
                .Where(x => x.BlogId == blogId && x.IsPublished)
                .OrderByDescending(x => x.PublishedAtUtc));

await foreach (var post in PublishedPostsByBlog(db, blogId))
{
    // wykorzystaj post
}
```

Nie zaczynaj od compiled queries. Najpierw sprawdź SQL, indeksy, roundtripy i ilość danych — zwykle mają większy wpływ.

### 10.9. DbContext pooling

Pooling zmniejsza narzut tworzenia kontekstów, ale nie naprawia wolnego SQL. Używaj go po pomiarze i zweryfikuj, że kontekst nie przechowuje request-specific state.

### 10.10. Cache

Najtańsze zapytanie to zapytanie, którego nie trzeba wykonać. Cache dodaje jednak problemy:

- unieważniania;
- spójności;
- limitu pamięci;
- wersjonowania;
- współbieżnego odświeżania.

Dodaj cache po pomiarze bottlenecku, a nie jako pierwszy odruch.

---

## 11. Diagnostyka, logowanie i interceptory

### 11.1. Proste logowanie

```csharp
builder.Services.AddDbContext<BloggingDbContext>(options =>
    options
        .UseNpgsql(connectionString)
        .LogTo(Console.WriteLine, LogLevel.Information)
        .EnableDetailedErrors());
```

W aplikacji ASP.NET Core częściej używa się standardowego `ILogger` i filtrów kategorii EF:

```json
{
  "Logging": {
    "LogLevel": {
      "Microsoft.EntityFrameworkCore.Database.Command": "Information",
      "Microsoft.EntityFrameworkCore.ChangeTracking": "Warning"
    }
  }
}
```

### 11.2. Sensitive data logging

```csharp
if (builder.Environment.IsDevelopment())
{
    options.EnableSensitiveDataLogging();
}
```

Ta opcja może ujawnić wartości parametrów. Nie włączaj jej rutynowo w produkcji.

### 11.3. `TagWith` i `ToQueryString`

```csharp
var query = db.Posts
    .TagWith("Posts list endpoint")
    .Where(x => x.IsPublished)
    .OrderByDescending(x => x.PublishedAtUtc);

Console.WriteLine(query.ToQueryString());
```

`TagWith` pomaga odnaleźć zapytanie w logach i profilerze. `ToQueryString` pomaga zobaczyć SQL, ale nie zastępuje wykonania z planem i realnymi parametrami.

### 11.4. Interceptor komend

Interceptors są punktami rozszerzeń dla komend, połączeń, transakcji i zapisu. Używaj ich do:

- pomiaru;
- audytu technicznego;
- tagowania;
- kontrolowanego blokowania lub modyfikowania komend.

```csharp
using System.Data.Common;
using Microsoft.EntityFrameworkCore.Diagnostics;

public sealed class SqlTraceInterceptor : DbCommandInterceptor
{
    public override DbDataReader ReaderExecuted(
        DbCommand command,
        CommandExecutedEventData eventData,
        DbDataReader result)
    {
        Console.WriteLine($"Executed: {command.CommandText}");
        return base.ReaderExecuted(command, eventData, result);
    }
}
```

Nie implementuj w interceptorze ukrytego cache’a ani zmiany semantyki danych bez pełnego zrozumienia skutków. Interceptor może utrudnić debugowanie i testowanie.

### 11.5. Diagnostyka modelu i trackera

```csharp
Console.WriteLine(db.Model.ToDebugString());
Console.WriteLine(db.ChangeTracker.DebugView.LongView);
```

To pierwsze miejsce, do którego warto zajrzeć przy problemach z mapowaniem, shadow FK, stanem encji albo nieoczekiwaną migracją.

---

## 12. Testowanie

### 12.1. Testuj właściwą warstwę

Nie każdy test musi uruchamiać EF Core:

| Rodzaj testu | Co sprawdza | Baza? |
|---|---|---|
| Unit test domeny | reguły biznesowe | nie |
| Test serwisu z mockowanym kontraktem | przepływ aplikacji | zwykle nie |
| Test integracyjny repozytorium | mapowanie i SQL | tak |
| Test API | endpoint + persistence | tak |
| Test migracji | zgodność schematu | tak |

Jeśli test ma udowodnić, że zapytanie działa w PostgreSQL, musi używać PostgreSQL albo środowiska wystarczająco wiernego temu providerowi.

### 12.2. Dlaczego InMemory nie jest PostgreSQL

Provider InMemory:

- nie wykonuje SQL;
- nie odtwarza relacyjnych constraints;
- nie obsługuje transakcji jak relacyjna baza;
- może inaczej traktować porównania i nullability;
- nie obsługuje raw SQL;
- nie odtwarza funkcji PostgreSQL.

Testy InMemory mogą być szybkie dla pewnych testów aplikacyjnych, ale nie powinny udawać testów integracyjnych warstwy danych.

### 12.3. SQLite jako zamiennik

SQLite jest relacyjny, ale nadal różni się od PostgreSQL:

- dialektem SQL;
- typami danych;
- collation i case sensitivity;
- obsługą funkcji providera;
- zachowaniem migracji i transakcji.

Jeśli wybierzesz SQLite dla szybkości, testy provider-specific i tak wykonuj na PostgreSQL.

### 12.4. Testy integracyjne

Przetestuj co najmniej:

- `Where` i projekcje ważnych endpointów;
- wymagane i unikalne pola;
- relacje i cascade behavior;
- filtr soft delete i `IgnoreQueryFilters`;
- paginację na dużej liczbie rekordów;
- `ExecuteUpdate`/`ExecuteDelete`;
- transakcję i rollback;
- konflikt `DbUpdateConcurrencyException`;
- raw SQL i parametry;
- uruchomienie migracji na pustej bazie.

### 12.5. Stabilność testów

- Czyść bazę między testami albo izoluj schemat.
- Nie polegaj na kolejności testów.
- Seeduj tylko dane potrzebne do scenariusza.
- Używaj cancellation tokenów i timeoutów.
- Jeśli testujesz SQL, nie porównuj go jako literalnego stringa bez potrzeby — format może się zmienić.

---

## 13. Zaawansowane funkcje PostgreSQL/Npgsql

### 13.1. `UseNpgsql` jako punkt konfiguracji

W Npgsql 9+ konfiguracja providera i części ADO.NET jest skupiona wokół `UseNpgsql`:

```csharp
options.UseNpgsql(
    connectionString,
    npgsql => npgsql
        .SetPostgresVersion(13, 0)
        .EnableRetryOnFailure());
```

`SetPostgresVersion` pozwala providerowi unikać generowania funkcji nieobsługiwanych przez starszy serwer. Ustaw wersję zgodną z najstarszym wspieranym środowiskiem.

### 13.2. JSON i complex types

Npgsql 10 obsługuje complex types EF10 mapowane do `jsonb`:

```csharp
public sealed class ShippingAddress
{
    public required string City { get; set; }
    public required string Street { get; set; }
}

public sealed class Customer
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public ShippingAddress ShippingAddress { get; set; } = new();
}

modelBuilder.Entity<Customer>()
    .ComplexProperty(x => x.ShippingAddress, address => address.ToJson());
```

JSON jest przydatny dla stabilnych, zagnieżdżonych struktur. Jeśli po polach JSON często filtrujesz, sortujesz lub wymuszasz constraints, rozważ zwykłe kolumny i indeksy.

### 13.3. Enumy PostgreSQL

```csharp
public enum BlogStatus
{
    Draft,
    Published,
    Archived
}

builder.Services.AddDbContext<BloggingDbContext>(options =>
    options.UseNpgsql(connectionString, npgsql =>
        npgsql.MapEnum<BlogStatus>("blog_status")));
```

Zmiana enumu PostgreSQL wymaga planu migracji. Najpierw utwórz wartość w schemacie, a dopiero potem wdrażaj kod, który jej używa, jeśli kolejność ma znaczenie dla kompatybilności.

### 13.4. Retry strategy

```csharp
options.UseNpgsql(
    connectionString,
    npgsql => npgsql.EnableRetryOnFailure());
```

Retry jest dla błędów przejściowych, nie dla błędów walidacji, constraintów ani błędów logiki. Operacja podlegająca retry musi być zaprojektowana pod kątem powtórzenia.

### 13.5. PostgreSQL row version

W Npgsql 7+ preferuj standardowe EF Core:

```csharp
public uint Version { get; private set; }

builder.Property(x => x.Version).IsRowVersion();
```

Nie korzystaj z historycznego `UseXminAsConcurrencyToken`, jeśli aktualny provider oferuje standardowy wariant `IsRowVersion`.

### 13.6. Snake case

Jeśli standard projektu wymaga nazw PostgreSQL w `snake_case`, możesz użyć dodatkowego pluginu:

```csharp
options
    .UseNpgsql(connectionString)
    .UseSnakeCaseNamingConvention();
```

To nie jest część podstawowego providera Npgsql. Ustal zgodność pluginu z EF Core 10 i przejrzyj migracje po włączeniu, ponieważ nazewnictwo może wygenerować dużą zmianę schematu.

### 13.7. Raw SQL i funkcje PostgreSQL

Gdy LINQ nie wystarcza, możesz użyć parametryzowanego SQL albo mapowania funkcji. Zanim zejdziesz do SQL:

1. sprawdź wygenerowany SQL z LINQ;
2. sprawdź, czy brakująca funkcja jest dostępna w providerze;
3. rozważ mapowanie funkcji dla zachowania typowania;
4. napisz test integracyjny na PostgreSQL;
5. zabezpiecz parametry i migrację obiektów bazodanowych.

---

## 14. Checklista produkcyjna

### Model

- [ ] Klucze, FK i cascade delete są jawnie zrozumiane.
- [ ] Required/optional odpowiadają domenie i nullability C#.
- [ ] Limity długości i precision są zdefiniowane.
- [ ] Indeksy odpowiadają rzeczywistym zapytaniom.
- [ ] Typy PostgreSQL są zamierzone, a nie przypadkowe.
- [ ] Complex types/JSON mają uzasadnienie i testy zapytań.

### `DbContext`

- [ ] Kontekst ma krótki lifetime.
- [ ] Nie jest współdzielony między równoległymi taskami.
- [ ] Singleton nie przechowuje `DbContext`.
- [ ] Pooling nie resetuje przypadkowo stanu tenantowego.
- [ ] Connection string nie jest w kodzie ani w repozytorium.

### Zapytania

- [ ] Endpointy używają projekcji tam, gdzie nie potrzebują encji.
- [ ] Listy mają filtr, sortowanie i limit.
- [ ] Paginacja nie pozwala na nieograniczony rozmiar.
- [ ] Nie ma przypadkowego `ToList` przed filtrowaniem.
- [ ] Nie ma N+1 w logach.
- [ ] `Include` jest uzasadnione.
- [ ] `AsSplitQuery` jest zmierzone, nie dodane mechanicznie.

### Zapisy

- [ ] DTO nie jest bezrefleksyjnie przekazywane do `Update`.
- [ ] Masowe zmiany korzystają z `ExecuteUpdate/Delete`, gdy to właściwe.
- [ ] Konflikty współbieżności są obsługiwane.
- [ ] Jawne transakcje są kompatybilne z retry strategy.
- [ ] Operacje wykonywane ponownie są idempotentne lub chronione.

### Schemat i wdrożenie

- [ ] Migracje są przejrzane i przetestowane na kopii danych.
- [ ] Zmiany destrukcyjne mają plan migracji danych.
- [ ] Skrypt migracji jest częścią deploymentu.
- [ ] `EnsureCreated` nie jest używane dla rozwijanego schematu.
- [ ] Startup aplikacji nie konkuruje o migrację z wieloma instancjami.

### Diagnostyka i testy

- [ ] SQL i czas zapytań można znaleźć w logach.
- [ ] Sensitive data logging jest wyłączone poza kontrolowaną diagnostyką.
- [ ] Ważne zapytania mają testy na prawdziwym PostgreSQL.
- [ ] Testy sprawdzają migracje, concurrency i transakcje.
- [ ] Po aktualizacji EF/Npgsql przejrzano breaking changes.

---

## 15. Dalsza nauka i źródła

Czytaj w tej kolejności:

1. [Getting started with EF Core](https://learn.microsoft.com/en-us/ef/core/get-started/overview/first-app)
2. [DbContext lifetime, configuration, and initialization](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)
3. [Creating and configuring a model](https://learn.microsoft.com/en-us/ef/core/modeling/)
4. [Querying data](https://learn.microsoft.com/en-us/ef/core/querying/)
5. [Change tracking](https://learn.microsoft.com/en-us/ef/core/change-tracking/)
6. [Saving data](https://learn.microsoft.com/en-us/ef/core/saving/)
7. [Managing database schemas](https://learn.microsoft.com/en-us/ef/core/managing-schemas/)
8. [Performance](https://learn.microsoft.com/en-us/ef/core/performance/)
9. [Advanced performance topics](https://learn.microsoft.com/en-us/ef/core/performance/advanced-performance-topics)
10. [Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy)
11. [Simple logging](https://learn.microsoft.com/en-us/ef/core/logging-events-diagnostics/simple-logging)
12. [Interceptors](https://learn.microsoft.com/en-us/ef/core/logging-events-diagnostics/interceptors)
13. [EF Core CLI tools](https://learn.microsoft.com/en-us/ef/core/cli/)
14. [EF Core 10 — what's new](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-10.0/whatsnew)
15. [Npgsql EF Core provider](https://www.npgsql.org/efcore/)
16. [Npgsql 10 release notes](https://www.npgsql.org/efcore/release-notes/10.0.html)

### Najkrótsza ścieżka do biegłości

```text
DbContext i CRUD
    → modelowanie relacji
    → LINQ i projekcje
    → tracking i SaveChanges
    → migracje
    → transakcje i concurrency
    → SQL, logi i testy integracyjne
    → wydajność mierzona na PostgreSQL
    → Npgsql-specific features
```

Jeśli potrafisz przejść tę ścieżkę i dla każdego zapytania przewidzieć SQL, liczbę roundtripów, zachowanie trackera oraz reakcję na konflikt, używasz EF Core świadomie, a nie tylko korzystasz z CRUD-owego skrótu.
