# EF Core 10 — Cheat sheet

> Szybka ściąga do codziennej pracy z .NET 10, EF Core 10 i PostgreSQL przez Npgsql 10.
>
> **Ostatnia weryfikacja:** 2026-08-14  
> **Założenie:** ASP.NET Core + Dependency Injection + PostgreSQL.  
> **Pełniejsze wyjaśnienia:** [EF-Core-Advanced-Guide.md](./EF-Core-Advanced-Guide.md)

## Spis treści

- [1. Instalacja](#1-instalacja)
- [2. Minimalna konfiguracja](#2-minimalna-konfiguracja)
- [3. Model i relacje](#3-model-i-relacje)
- [4. Zapytania LINQ](#4-zapytania-linq)
- [5. Tracking i stany encji](#5-tracking-i-stany-encji)
- [6. CRUD i zapisywanie](#6-crud-i-zapisywanie)
- [7. Migracje i database-first](#7-migracje-i-database-first)
- [8. Transakcje i współbieżność](#8-transakcje-i-współbieżność)
- [9. Raw SQL i bezpieczeństwo](#9-raw-sql-i-bezpieczeństwo)
- [10. Funkcje modelu zaawansowanego](#10-funkcje-modelu-zaawansowanego)
- [11. Diagnostyka i wydajność](#11-diagnostyka-i-wydajność)
- [12. Testowanie](#12-testowanie)
- [13. Najczęstsze błędy](#13-najczęstsze-błędy)
- [14. Reguły produkcyjne](#14-reguły-produkcyjne)
- [15. Oficjalne źródła](#15-oficjalne-źródła)

---

## 1. Instalacja

### Utworzenie aplikacji i pakietów

```bash
dotnet new webapi -n BlogApi --framework net10.0
cd BlogApi

dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL

dotnet tool install --global dotnet-ef
# Przy istniejącej instalacji:
dotnet tool update --global dotnet-ef
```

Wszystkie pakiety `Microsoft.EntityFrameworkCore.*`, narzędzie `dotnet-ef` i provider Npgsql powinny mieć zgodną główną wersję (`10.x`). W pliku projektu warto później przypiąć konkretną wersję zaakceptowaną przez zespół, zamiast ślepo aktualizować pakiety.

### PostgreSQL — connection string

Nie przechowuj haseł w kodzie ani w repozytorium.

```json
{
  "ConnectionStrings": {
    "Blogging": "Host=localhost;Port=5432;Database=blogging;Username=app;Password=dev-only-password"
  }
}
```

W produkcji użyj sekretu, menedżera konfiguracji lub zmiennej środowiskowej. `appsettings.Development.json` nie powinien zawierać produkcyjnych danych dostępowych.

---

## 2. Minimalna konfiguracja

### `DbContext`

```csharp
using Microsoft.EntityFrameworkCore;

public sealed class BloggingDbContext(
    DbContextOptions<BloggingDbContext> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}
```

### Rejestracja w `Program.cs`

```csharp
using Microsoft.EntityFrameworkCore;

var connectionString = builder.Configuration
    .GetConnectionString("Blogging")
    ?? throw new InvalidOperationException(
        "Brak connection stringa 'Blogging'.");

builder.Services.AddDbContext<BloggingDbContext>(options =>
    options.UseNpgsql(
        connectionString,
        npgsql => npgsql.EnableRetryOnFailure()));
```

Domyślny lifetime `AddDbContext` to `Scoped`. W aplikacji webowej zwykle oznacza jeden `DbContext` na request, czyli jeden unit of work.

### Kiedy użyć factory albo poolingu

```csharp
builder.Services.AddPooledDbContextFactory<BloggingDbContext>(options =>
    options.UseNpgsql(connectionString));
```

- `AddDbContext` — normalny wybór dla kontrolerów i serwisów request-scoped.
- `AddDbContextPool` — ogranicza koszt tworzenia kontekstów; upewnij się, że nie przechowujesz w kontekście stanu zależnego od requestu.
- `AddDbContextFactory` — gdy potrzebujesz wielu krótkich unit of worków albo kontekst nie pasuje lifetime’em do scope’a.
- `IDbContextFactory<TContext>` — pobierz factory przez DI i twórz kontekst per operacja.

### Zasady lifetime

- `DbContext` jest **krótkotrwałym unit of work**.
- Nie używaj jednego kontekstu w wielu równoległych taskach.
- Zawsze `await`uj operację EF przed użyciem tego samego kontekstu.
- Po `InvalidOperationException` kontekst może być niezdolny do dalszej pracy — nie próbuj go „naprawiać”.
- Nie wstrzykuj `DbContext` do singletona.

---

## 3. Model i relacje

### Proste encje

```csharp
public sealed class Blog
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public string? Description { get; set; }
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
    public DateTime CreatedAtUtc { get; set; }
    public DateTime? PublishedAtUtc { get; set; }

    public int BlogId { get; set; }
    public Blog Blog { get; set; } = null!;
}
```

### Fluent API

Fluent API ma wyższy priorytet niż data annotations, a data annotations mają wyższy priorytet niż konwencje.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Blog>(blog =>
    {
        blog.ToTable("blogs");
        blog.HasKey(x => x.Id);

        blog.Property(x => x.Name)
            .HasMaxLength(200)
            .IsRequired();

        blog.Property(x => x.CreatedAtUtc)
            .HasDefaultValueSql("now()")
            .ValueGeneratedOnAdd();

        blog.HasIndex(x => x.Name);

        blog.HasMany(x => x.Posts)
            .WithOne(x => x.Blog)
            .HasForeignKey(x => x.BlogId)
            .OnDelete(DeleteBehavior.Cascade);
    });

    modelBuilder.Entity<Post>(post =>
    {
        post.ToTable("posts");
        post.Property(x => x.Title)
            .HasMaxLength(300)
            .IsRequired();
    });
}
```

### Osobne klasy konfiguracji

```csharp
public sealed class BlogConfiguration : IEntityTypeConfiguration<Blog>
{
    public void Configure(EntityTypeBuilder<Blog> builder)
    {
        builder.ToTable("blogs");
        builder.HasKey(x => x.Id);
        builder.Property(x => x.Name).HasMaxLength(200).IsRequired();
    }
}

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfigurationsFromAssembly(
        typeof(BloggingDbContext).Assembly);
}
```

### Typowe relacje

```csharp
// 1:N
blog.HasMany(x => x.Posts)
    .WithOne(x => x.Blog)
    .HasForeignKey(x => x.BlogId);

// 1:1
user.HasOne(x => x.Profile)
    .WithOne(x => x.User)
    .HasForeignKey<UserProfile>(x => x.UserId);

// N:N bez jawnej encji pośredniej
post.HasMany(x => x.Tags)
    .WithMany(x => x.Posts);

// N:N z dodatkowymi danymi — utwórz jawną encję PostTag
```

### Konwencje nazw dla PostgreSQL

Npgsql domyślnie mapuje nazwy .NET zgodnie z ich zapisem. Jeśli projekt przyjmuje `snake_case`, możesz użyć pakietu `EFCore.NamingConventions` i:

```csharp
options.UseNpgsql(connectionString)
       .UseSnakeCaseNamingConvention();
```

To dodatkowy plugin — ustal jego zgodność z wersją EF Core przed użyciem w produkcji.

---

## 4. Zapytania LINQ

### Podstawowe zapytania

```csharp
var allBlogs = await db.Blogs
    .OrderBy(x => x.Name)
    .ToListAsync(cancellationToken);

var blog = await db.Blogs
    .SingleOrDefaultAsync(x => x.Id == id, cancellationToken);

var blogs = await db.Blogs
    .Where(x => x.Name.Contains(search))
    .ToListAsync(cancellationToken);
```

`IQueryable<T>` opisuje zapytanie. Zapytanie trafia do bazy dopiero przy operatorze materializującym, np. `ToListAsync`, `FirstAsync`, `SingleAsync`, `CountAsync` lub `ExecuteUpdateAsync`.

### Wybieraj tylko potrzebne kolumny

```csharp
public sealed record BlogListItem(int Id, string Name, int PostCount);

var result = await db.Blogs
    .AsNoTracking()
    .OrderBy(x => x.Name)
    .Select(x => new BlogListItem(
        x.Id,
        x.Name,
        x.Posts.Count))
    .ToListAsync(cancellationToken);
```

Projekcja do DTO często jest lepsza niż ładowanie pełnych encji. Po projekcji `Include` zazwyczaj nie jest potrzebne.

### `Include` i ładowanie relacji

```csharp
var blogs = await db.Blogs
    .Include(x => x.Posts)
    .AsSplitQuery()
    .ToListAsync(cancellationToken);
```

- `Include` — eager loading; używaj, gdy naprawdę potrzebujesz encji i relacji.
- `AsSplitQuery` — może ograniczyć cartesian explosion przy wielu kolekcjach, ale wykonuje więcej zapytań.
- lazy loading — łatwo powoduje N+1; domyślnie go nie włączaj bez świadomej decyzji.
- explicit loading — używaj `Entry(...).Collection(...).LoadAsync()` tylko wtedy, gdy chcesz doładować relację w konkretnym miejscu.

### `AsNoTracking`

```csharp
var readOnlyBlogs = await db.Blogs
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

Używaj dla odczytów, które nie będą modyfikowane i zapisywane przez ten sam kontekst. Jeśli potrzebujesz spójności referencji między obiektami bez pełnego trackingu:

```csharp
var blogs = await db.Blogs
    .AsNoTrackingWithIdentityResolution()
    .Include(x => x.Posts)
    .ToListAsync(cancellationToken);
```

### Paginacja

Offset pagination jest prosta, ale może zwalniać przy dużych offsetach:

```csharp
var page = await db.Posts
    .OrderBy(x => x.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync(cancellationToken);
```

Keyset pagination zwykle skaluje się lepiej:

```csharp
var nextPage = await db.Posts
    .Where(x => x.Id > lastSeenId)
    .OrderBy(x => x.Id)
    .Take(pageSize)
    .ToListAsync(cancellationToken);
```

### Agregacje i `GroupBy`

```csharp
var statistics = await db.Posts
    .GroupBy(x => x.BlogId)
    .Select(group => new
    {
        BlogId = group.Key,
        Count = group.Count(),
        LastPublishedAt = group.Max(x => x.PublishedAtUtc)
    })
    .ToListAsync(cancellationToken);
```

Jeśli fragment LINQ nie może być przetłumaczony do SQL, nie wymuszaj pobrania całej tabeli przez `AsEnumerable()` bez sprawdzenia rozmiaru danych.

---

## 5. Tracking i stany encji

### Stany

| Stan | Znaczenie | Typowy skutek `SaveChanges` |
|---|---|---|
| `Detached` | Kontekst nie śledzi encji | brak operacji |
| `Unchanged` | Encja jest śledzona i bez zmian | brak operacji |
| `Added` | Nowa encja | `INSERT` |
| `Modified` | Zmieniona śledzona encja | `UPDATE` zmienionych pól |
| `Deleted` | Encja oznaczona do usunięcia | `DELETE` |

```csharp
var post = await db.Posts.SingleAsync(x => x.Id == id, cancellationToken);
post.Title = newTitle;

var state = db.Entry(post).State; // Modified po wykryciu zmiany
await db.SaveChangesAsync(cancellationToken);
```

### Aktualizacja encji odłączonej

Jeśli otrzymujesz DTO z API, nie używaj bezrefleksyjnie `Update`, bo oznaczy cały graf jako zmodyfikowany:

```csharp
var post = await db.Posts
    .SingleAsync(x => x.Id == request.Id, cancellationToken);

post.Title = request.Title;
post.Content = request.Content;

await db.SaveChangesAsync(cancellationToken);
```

Gdy znasz dokładnie pola i chcesz wykonać pojedynczy update bez pobierania encji, rozważ `ExecuteUpdateAsync`.

### Debugowanie trackera

```csharp
Console.WriteLine(db.ChangeTracker.DebugView.LongView);

foreach (var entry in db.ChangeTracker.Entries())
{
    Console.WriteLine($"{entry.Entity.GetType().Name}: {entry.State}");
}
```

---

## 6. CRUD i zapisywanie

### Create

```csharp
var blog = new Blog
{
    Name = "EF Core Blog",
    CreatedAtUtc = DateTime.UtcNow
};

db.Blogs.Add(blog);
await db.SaveChangesAsync(cancellationToken);

var generatedId = blog.Id;
```

### Read

```csharp
var post = await db.Posts
    .AsNoTracking()
    .SingleOrDefaultAsync(x => x.Id == id, cancellationToken);
```

Różnica między operatorami:

- `FirstOrDefaultAsync` — pierwszy wynik albo `null`; nie wymaga unikalności.
- `SingleOrDefaultAsync` — zero albo dokładnie jeden; rzuca wyjątek dla wielu wyników.
- `FindAsync` — najpierw sprawdza lokalny tracker, potem bazę; dobre dla klucza głównego.

### Update przez tracking

```csharp
var blog = await db.Blogs.SingleAsync(x => x.Id == id, cancellationToken);
blog.Name = "Nowa nazwa";
await db.SaveChangesAsync(cancellationToken);
```

### Delete

```csharp
var blog = await db.Blogs.SingleAsync(x => x.Id == id, cancellationToken);
db.Blogs.Remove(blog);
await db.SaveChangesAsync(cancellationToken);
```

### Bulk update/delete bez materializacji

```csharp
var updated = await db.Posts
    .Where(x => x.BlogId == blogId && !x.IsPublished)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(x => x.IsArchived, true), cancellationToken);

var deleted = await db.Posts
    .Where(x => x.IsArchived && x.CreatedAtUtc < cutoff)
    .ExecuteDeleteAsync(cancellationToken);
```

`ExecuteUpdate` i `ExecuteDelete` wykonują operację natychmiast, omijają change tracker i nie aktualizują już załadowanych obiektów. Nie zapewniają automatycznie kontroli współbieżności — dodaj własny warunek `Where`, jeśli jest potrzebny.

### Kiedy `SaveChanges`, a kiedy `Execute...`

| Sytuacja | Wybór |
|---|---|
| Modyfikujesz jeden załadowany obiekt | tracking + `SaveChangesAsync` |
| Modyfikujesz graf powiązanych obiektów | tracking + `SaveChangesAsync` |
| Zmieniasz tysiące rekordów według warunku | `ExecuteUpdateAsync` / `ExecuteDeleteAsync` |
| Znasz dokładnie filtr i pola do zmiany | często `ExecuteUpdateAsync` |

---

## 7. Migracje i database-first

### Code-first — podstawowy workflow

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update

# Po zmianie modelu:
dotnet ef migrations add AddPostPublishing
dotnet ef database update
```

### Przydatne polecenia

```bash
dotnet ef migrations list
dotnet ef migrations remove
dotnet ef migrations script
dotnet ef migrations script --idempotent
dotnet ef database update PreviousMigration
dotnet ef database drop --force
dotnet ef dbcontext info
dotnet ef dbcontext list
```

`database drop` i `EnsureDeleted` są narzędziami do developmentu/testów. Nie używaj ich w produkcji.

### Osobny projekt danych i startup project

```bash
dotnet ef migrations add AddTags \
  --project BlogApi.Data \
  --startup-project BlogApi

dotnet ef database update \
  --project BlogApi.Data \
  --startup-project BlogApi
```

### Database-first / reverse engineering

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

Nie commituj connection stringa z hasłem. Scaffolding jest dobrym punktem startowym, ale wygenerowany model powinien zostać świadomie przejrzany.

### Migracje w produkcji

Preferuj wygenerowany i przejrzany skrypt SQL albo kontrolowany etap migracji w deployment pipeline:

```bash
dotnet ef migrations script --idempotent -o artifacts/migrate.sql
```

Nie traktuj automatycznego `Database.MigrateAsync()` przy starcie każdej instancji aplikacji jako uniwersalnego mechanizmu wdrażania zmian.

### `EnsureCreated` kontra migracje

- `EnsureCreated` — prototypy, testy, krótkotrwałe bazy; omija historię migracji.
- migracje — rozwijany schemat i środowiska współdzielone.
- Nie mieszaj `EnsureCreated` i migracji dla tej samej bazy.

---

## 8. Transakcje i współbieżność

### Transakcja wokół kilku operacji

```csharp
await using var transaction = await db.Database
    .BeginTransactionAsync(cancellationToken);

try
{
    db.Blogs.Add(blog);
    await db.SaveChangesAsync(cancellationToken);

    db.Posts.AddRange(posts);
    await db.SaveChangesAsync(cancellationToken);

    await transaction.CommitAsync(cancellationToken);
}
catch
{
    await transaction.RollbackAsync(cancellationToken);
    throw;
}
```

Jedno `SaveChanges` w relacyjnej bazie jest zwykle atomowe. Jawna transakcja jest potrzebna, gdy operacja obejmuje kilka wywołań, zapytania i zapis albo kilka kontekstów.

### Retry strategy + jawna transakcja

Jeśli włączasz retry strategy, jawny blok transakcji wykonuj przez execution strategy:

```csharp
var strategy = db.Database.CreateExecutionStrategy();

await strategy.ExecuteAsync(async () =>
{
    await using var transaction = await db.Database
        .BeginTransactionAsync(cancellationToken);

    // Wszystkie operacje tej transakcji.
    await db.SaveChangesAsync(cancellationToken);

    await transaction.CommitAsync(cancellationToken);
});
```

Uważaj na operacje, które mają skutki uboczne poza bazą — retry może wykonać delegat ponownie.

### Optimistic concurrency w PostgreSQL

Npgsql od wersji 7 wspiera standardową konfigurację właściwości `uint` jako row version mapowanej do PostgreSQL `xmin`:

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

Obsługa konfliktu:

```csharp
try
{
    await db.SaveChangesAsync(cancellationToken);
}
catch (DbUpdateConcurrencyException)
{
    // Poinformuj użytkownika, odczytaj aktualną wersję
    // albo zastosuj świadomą strategię merge/retry.
    throw;
}
```

Nie nadpisuj po cichu zmian innego użytkownika przez bezwarunkowe `Update`.

---

## 9. Raw SQL i bezpieczeństwo

### Bezpieczne parametry

```csharp
var title = "EF Core";

var posts = await db.Posts
    .FromSql($"SELECT * FROM posts WHERE title = {title}")
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

Interpolacja wewnątrz `FromSql` tworzy parametry. Nie myl jej z ręcznym składaniem stringa.

```csharp
// ŹLE — SQL injection i problemy z quotingiem.
var sql = $"SELECT * FROM posts WHERE title = '{title}'";
var unsafePosts = await db.Posts.FromSqlRaw(sql).ToListAsync();
```

Jeżeli musisz użyć `FromSqlRaw`, przekaż osobne parametry `DbParameter` albo placeholdery, nie wartości z wejścia użytkownika.

### SQL dla komendy modyfikującej

```csharp
var rows = await db.Database.ExecuteSqlInterpolatedAsync(
    $"UPDATE posts SET is_archived = TRUE WHERE blog_id = {blogId}",
    cancellationToken);
```

### Sprawdzanie wygenerowanego SQL

```csharp
var query = db.Posts
    .Where(x => x.BlogId == blogId)
    .OrderBy(x => x.Title);

Console.WriteLine(query.ToQueryString());
```

`ToQueryString` służy do diagnostyki. Nie używaj zwróconego tekstu jako kontraktu, bo szczegóły SQL mogą zmieniać się między providerami i wersjami.

---

## 10. Funkcje modelu zaawansowanego

### Global query filter

```csharp
modelBuilder.Entity<Blog>()
    .HasQueryFilter(x => !x.IsDeleted);
```

```csharp
var includingDeleted = await db.Blogs
    .IgnoreQueryFilters()
    .ToListAsync(cancellationToken);
```

Filtr tenantowy powinien używać bezpiecznie kontrolowanego kontekstu tenant ID. W EF10 można również definiować nazwane filtry, gdy filtr miękkiego usuwania i filtr tenanta muszą być niezależnie wyłączane.

### Shadow property

```csharp
modelBuilder.Entity<Blog>()
    .Property<DateTime>("LastModifiedAtUtc");

var modifiedAt = db.Entry(blog)
    .Property<DateTime>("LastModifiedAtUtc");
```

Shadow properties są przydatne dla technicznych pól, ale nie ukrywaj w nich danych wymaganych przez logikę domenową.

### Value converter

```csharp
modelBuilder.Entity<Blog>()
    .Property(x => x.Visibility)
    .HasConversion<string>();
```

Do bardziej złożonych typów dopisz testy konwersji i migracji.

### Complex type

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

Npgsql 10 obsługuje również mapowanie complex types do `jsonb`:

```csharp
modelBuilder.Entity<Customer>()
    .ComplexProperty(x => x.Address, address => address.ToJson());
```

Zdecyduj, czy struktura ma być relacyjnymi kolumnami, czy dokumentem JSON. Nie wybieraj JSON tylko dlatego, że model C# jest zagnieżdżony.

### Enum PostgreSQL

```csharp
public enum BlogStatus
{
    Draft,
    Published
}

builder.Services.AddDbContext<BloggingDbContext>(options =>
    options.UseNpgsql(connectionString, npgsql =>
        npgsql.MapEnum<BlogStatus>("blog_status")));
```

W produkcji zaplanuj zmianę enumu jako część migracji i sprawdź kolejność wdrożenia aplikacji oraz schematu.

---

## 11. Diagnostyka i wydajność

### Logowanie SQL w development

```csharp
options
    .UseNpgsql(connectionString)
    .LogTo(Console.WriteLine, LogLevel.Information)
    .EnableDetailedErrors();
```

`EnableSensitiveDataLogging()` włączaj tylko lokalnie albo w kontrolowanym środowisku diagnostycznym — może ujawniać wartości parametrów.

### Interceptor

Interceptors są dobre do audytu, pomiarów i technicznych hooków, ale nie powinny skrycie zmieniać znaczenia zapytań biznesowych.

```csharp
public sealed class TimingCommandInterceptor : DbCommandInterceptor
{
    public override async ValueTask<DbDataReader> ReaderExecutedAsync(
        DbCommand command,
        CommandExecutedEventData eventData,
        DbDataReader result,
        CancellationToken cancellationToken = default)
    {
        Console.WriteLine($"EF SQL: {command.CommandText}");
        return await base.ReaderExecutedAsync(
            command, eventData, result, cancellationToken);
    }
}
```

### Najważniejsze zasady wydajności

1. Mierz SQL i czas, zanim zaczniesz optymalizować.
2. Projektuj do DTO zamiast ładować całe encje.
3. Dodawaj indeksy zgodnie z rzeczywistymi filtrami i sortowaniem.
4. Unikaj N+1 — sprawdź liczbę roundtripów w logach.
5. Nie wywołuj `ToList()` przed zakończeniem filtrowania.
6. Ograniczaj liczbę i rozmiar wierszy (`Where`, `Select`, `Take`).
7. Rozważ `AsNoTracking` dla read-only queries.
8. Rozważ `AsSplitQuery` przy wielu kolekcjach, ale mierz liczbę zapytań.
9. Używaj `ExecuteUpdate/Delete` dla dużych, prostych zmian.
10. `EF.CompileQuery` stosuj dopiero po pomiarze i tylko dla realnego bottlenecku.
11. DbContext pooling i compiled queries zmniejszają narzut EF, ale zwykle ważniejsze są SQL, indeksy i roundtripy.
12. Cache’uj dane na właściwej warstwie, gdy profilowanie potwierdzi koszt odczytów.

### Szybka diagnoza N+1

```csharp
// Podejrzane: lazy loading może wykonać osobne zapytanie dla każdego bloga.
foreach (var blog in blogs)
{
    Console.WriteLine(blog.Posts.Count);
}

// Lepsze, gdy liczba postów jest jedyną potrzebną informacją:
var counts = await db.Blogs
    .Select(x => new { x.Id, PostCount = x.Posts.Count })
    .ToListAsync(cancellationToken);
```

### Indeksy

```csharp
modelBuilder.Entity<Post>()
    .HasIndex(x => new { x.BlogId, x.PublishedAtUtc });
```

Indeks powinien odpowiadać zapytaniom i selektywności danych. Sam indeks nie naprawi zapytania, które pobiera zbyt dużo kolumn albo wykonuje wiele roundtripów.

---

## 12. Testowanie

### Preferowana hierarchia

1. Testy logiki domenowej bez bazy.
2. Testy integracyjne z rzeczywistym PostgreSQL.
3. Testy API z bazą uruchamianą izolowanie, np. przez Testcontainers, jeśli projekt może używać Dockera.
4. SQLite tylko wtedy, gdy świadomie akceptujesz różnice providera.
5. EF Core InMemory nie jest zamiennikiem relacyjnego PostgreSQL.

### Dlaczego InMemory bywa mylące

InMemory nie odwzorowuje SQL, indeksów, transakcji, wielu reguł relacyjnych ani zachowania PostgreSQL. Test przechodzący na InMemory może nie przejść na produkcji.

### Co testować integracyjnie

- translację ważnych zapytań LINQ;
- zachowanie `Include`, filtrów i projekcji;
- migracje i constraints;
- transakcje i rollback;
- konflikty współbieżności;
- raw SQL i funkcje PostgreSQL;
- zachowanie przy `null`, pustych kolekcjach i braku relacji.

---

## 13. Najczęstsze błędy

| Błąd | Skutek | Poprawa |
|---|---|---|
| Jeden `DbContext` na całą aplikację | wycieki trackingu, blokady, problemy z concurrency | krótki unit of work |
| Dzielenie kontekstu między taskami | `DbContext` nie jest thread-safe | osobny kontekst na równoległą operację |
| `ToList()` przed `Where()` | filtrowanie w pamięci | buduj `IQueryable` do końca |
| Bezrefleksyjne `Include` wszystkiego | duże grafy, duplikaty i cartesian explosion | projekcja lub przemyślany Include |
| Lazy loading bez kontroli | N+1 | jawne `Include` albo projekcja |
| `Update(dto)` dla całego grafu | nadpisywanie niezmienionych pól | pobierz encję i zmień dozwolone pola |
| Brak `AsNoTracking` dla read-only | niepotrzebny koszt trackera | `AsNoTracking` |
| `FromSqlRaw` ze string concatenation | SQL injection | interpolowane/parametryzowane SQL |
| `EnsureCreated` w bazie z migracjami | brak kontroli schematu | migracje |
| `EnableSensitiveDataLogging` w produkcji | wyciek danych | tylko development/diagnostyka |
| Testy wyłącznie na InMemory | fałszywe poczucie poprawności | testy na prawdziwym PostgreSQL |
| Optymalizacja bez logów i pomiaru | leczenie niewłaściwego problemu | `LogTo`, profilowanie, plan SQL |

---

## 14. Reguły produkcyjne

- Trzymaj `DbContext` w granicy jednego unit of work.
- Wstrzykuj `DbContext` do warstwy, która faktycznie wykonuje operacje danych.
- Nie udostępniaj `IQueryable` przez granice warstw bez świadomego kontraktu.
- DTO projektuj w zapytaniu, gdy endpoint nie potrzebuje encji.
- Waliduj i ograniczaj rozmiar paginacji.
- Parametryzuj każdy SQL zależny od danych użytkownika.
- Loguj czas i kategorię zapytań, ale nie sekrety ani dane wrażliwe.
- W migration review sprawdzaj blokady, przebudowę tabel, indeksy i operacje destrukcyjne.
- Wdróż migracje jako kontrolowany krok deploymentu.
- Obsłuż `DbUpdateConcurrencyException` w miejscach współdzielonej edycji.
- Mierz N+1, roundtripy i ilość przesyłanych danych.
- Trzymaj wszystkie pakiety EF Core na zgodnej wersji głównej.
- Po aktualizacji EF/Npgsql uruchom testy integracyjne i przejrzyj breaking changes.

---

## 15. Oficjalne źródła

- [Entity Framework documentation hub](https://learn.microsoft.com/en-us/ef/)
- [What's new in EF Core 10](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-10.0/whatsnew)
- [DbContext lifetime, configuration, and initialization](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)
- [Creating and configuring a model](https://learn.microsoft.com/en-us/ef/core/modeling/)
- [Querying data](https://learn.microsoft.com/en-us/ef/core/querying/)
- [Change tracking](https://learn.microsoft.com/en-us/ef/core/change-tracking/)
- [Saving data](https://learn.microsoft.com/en-us/ef/core/saving/)
- [Managing database schemas](https://learn.microsoft.com/en-us/ef/core/managing-schemas/)
- [EF Core CLI tools](https://learn.microsoft.com/en-us/ef/core/cli/)
- [Performance](https://learn.microsoft.com/en-us/ef/core/performance/)
- [Testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy)
- [Interceptors](https://learn.microsoft.com/en-us/ef/core/logging-events-diagnostics/interceptors)
- [Npgsql EF Core provider](https://www.npgsql.org/efcore/)
- [Npgsql 10 release notes](https://www.npgsql.org/efcore/release-notes/10.0.html)
