Chooses what goes inside the generated `DbContext.OnConfiguring()` - an embedded connection string, an injected `IConfiguration`, or nothing at all.

|  |  |
|--|--|
| **Type** | `OnConfiguration` enum: `ConnectionString`, `Configuration`, `Omit` |
| **Default** | `OnConfiguration.ConnectionString` |
| **Applies to** | **EF Core only.** It has no effect on EF 6, which has no `OnConfiguring` |
| **Databases** | All |
| **In `Database.tt`?** | Yes |

## What it does

EF Core needs to be told two things before it can talk to a database: which provider to use, and what
connection string to use. `OnConfiguring` is the hook where a `DbContext` can answer that itself, rather than
being handed a configured `DbContextOptions` from outside.

The three values are three answers to "where does the connection string come from?".

| Value | Where the connection string comes from | Ends up in source control? |
|-------|----------------------------------------|----------------------------|
| `ConnectionString` | Hard-coded in the generated file, copied from `Settings.ConnectionString` | Yes |
| `Configuration` | An `IConfiguration` injected into the constructor, read at run time | No |
| `Omit` | Nowhere - you configure the context when you register it | No |

Note the guard in all generated versions: `if (!optionsBuilder.IsConfigured)`. If something already configured
the context - dependency injection, a test fixture - `OnConfiguring` stands aside. So even
`ConnectionString` mode does not stop you overriding it in production.

## Example

### `OnConfiguration.ConnectionString` (default)

The connection string from `Settings.ConnectionString` is written straight into the file.

<!-- docsample: OnConfiguration/ConnectionString -->
```csharp
        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            if (!optionsBuilder.IsConfigured)
            {
                optionsBuilder.UseSqlServer(@"Data Source=(local);Initial Catalog=DocSamples;Integrated Security=True");
            }
        }
```

### `OnConfiguration.Configuration`

Switching to `Configuration` changes three things: a `using`, a field and constructor, and the body of
`OnConfiguring`. Here is everything that differs from the default:

<!-- docsample: OnConfiguration/Configuration-diff -->
```csharp
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Microsoft.Extensions.Configuration;
using System;
    // ...
    {
        private readonly IConfiguration? _configuration;

        public MyDbContext()
    // ...

        public MyDbContext(IConfiguration configuration)
        {
            _configuration = configuration;
        }

        public DbSet<Category> Categories { get; set; } // Category
    // ...
        {
            if (!optionsBuilder.IsConfigured && _configuration != null)
            {
                optionsBuilder.UseSqlServer(_configuration.GetConnectionString(@"MyDbContext"));
            }
```

The key passed to `GetConnectionString` is `Settings.ConnectionStringName`, so this needs a matching entry in
`appsettings.json`:

```json
{
  "ConnectionStrings": {
    "MyDbContext": "Data Source=(local);Initial Catalog=MyDatabase;Integrated Security=True;Encrypt=false;TrustServerCertificate=true"
  }
}
```

The `_configuration != null` check matters: the parameterless constructor leaves the field null, so a context
created with `new MyDbContext()` gets no connection string rather than a `NullReferenceException`.

### `OnConfiguration.Omit`

No `OnConfiguring` method is generated at all. Compared with the default, exactly this disappears:

<!-- docsample: OnConfiguration/Omit-removes -->
```csharp
        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            if (!optionsBuilder.IsConfigured)
            {
                optionsBuilder.UseSqlServer(@"Data Source=(local);Initial Catalog=DocSamples;Integrated Security=True");
            }
        }
```

Nothing replaces it. The context is now entirely dependent on being handed configured options:

```csharp
builder.Services.AddDbContext<MyDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("MyDbContext")));

builder.Services.AddScoped<IMyDbContext, MyDbContext>();
```

### `Omit` with the connection string in an environment variable

`Omit` is not only for DI. A console app, a test harness or a migration tool can build the options itself, and
that is the shape to reach for when the connection string contains a password: it then stays out of both
`Database.tt` and the generated `.cs`.

Point the template at the environment variable at design time, so the generator can still read the schema:

```cs
Settings.ConnectionString = Environment.GetEnvironmentVariable("MyConnectionString", EnvironmentVariableTarget.User);
Settings.OnConfiguration  = OnConfiguration.Omit;
```

Then read the same variable at run time and hand the context its options. The
`MyDbContext(DbContextOptions<MyDbContext>)` constructor is generated whatever `OnConfiguration` is set to:

```csharp
var connectionString = Environment.GetEnvironmentVariable("MyConnectionString", EnvironmentVariableTarget.User);
if (string.IsNullOrWhiteSpace(connectionString))
    throw new InvalidOperationException("User environment variable 'MyConnectionString' is not set.");

var optionsBuilder = new DbContextOptionsBuilder<MyDbContext>()
    .UseSqlServer(connectionString);

using var db = new MyDbContext(optionsBuilder.Options);
```

Two things to watch:

* **`EnvironmentVariableTarget.User` is Windows-only.** On Linux and macOS the `User` and `Machine` targets
  return `null` rather than throwing, so a cross-platform application wants the single-argument
  `Environment.GetEnvironmentVariable("MyConnectionString")`, which reads the process environment.
* **Whatever the generated `OnConfiguring` used to do, you now do here.** `Settings.ConnectionStringActions`
  is not emitted under `Omit`, and nor is lazy loading, so `.UseLazyLoadingProxies()` and
  `.EnableRetryOnFailure(...)` move on to the `DbContextOptionsBuilder` above.

See [Connection strings](ConnectionString#keeping-the-connection-string-out-of-source-control) for the other
ways of feeding `Settings.ConnectionString` without committing it.

## When to use it

**`Omit` for anything you deploy.** Register the context in `Program.cs` and configure it there. The
connection string lives in configuration, the provider is chosen in one obvious place, and the generated code
has no opinion about either. This is the standard ASP.NET Core shape.

**`Omit` is required for MySQL.** Pomelo's `UseMySql()` takes a mandatory `ServerVersion` argument that the
generator does not emit, so `ConnectionString` and `Configuration` both produce code that does not compile.
See [MySQL](MySQL).

**`ConnectionString` for a spike, a sample, or a console app** where a working `new MyDbContext()` matters
more than where the string lives. It is the default because it is the one that works with no further setup.

**`Configuration` when you want `new MyDbContext(configuration)` to work** without a DI container - a
migration tool, a background job, an integration test harness.

## Gotchas

**`ConnectionString` mode commits your connection string.** `Database.tt` already contains it, so it is
already in source control, but this copies it into the generated `.cs` as well - and that file is the one
people paste into issues. If it contains a password, use `Omit` or `Configuration`. See
[Connection strings](ConnectionString) for keeping it out of the repository altogether.

**This is EF Core only.** On EF 6 the setting is read and ignored. EF 6 uses
`Settings.AddParameterlessConstructorToDbContext` and the connection string *name* instead.

**`Settings.ConnectionStringActions` applies to all three modes** except `Omit`, where there is no call to
append to. Use it for `.EnableRetryOnFailure(...)` and similar.

**`Omit` plus `Settings.AddIDbContextFactory` still generates a factory**, and that factory calls the
parameterless constructor. With `Omit` the resulting context has no configuration, so design-time tooling that
uses the factory - `dotnet ef migrations` - will fail until you configure it yourself.

## Download example

A small [EF Core console application](https://reversepocostorage.blob.core.windows.net/public-file-share/ConnectionStringDemo.zip)
using `Settings.OnConfiguration = OnConfiguration.Configuration;`, loading its connection string from
`appsettings.{environment}.json` at run time.

## See also

* [Connection strings](ConnectionString) - the two connection string settings, and how to keep secrets out of the repo
* [Settings.ConnectionStringName](Settings.ConnectionStringName) - the key `Configuration` mode looks up
* [Settings.ConnectionStringActions](Settings.ConnectionStringName#settingsconnectionstringactions)
* [MySQL](MySQL) - why `Omit` is not optional there
* [Settings Reference](Settings-Reference)
