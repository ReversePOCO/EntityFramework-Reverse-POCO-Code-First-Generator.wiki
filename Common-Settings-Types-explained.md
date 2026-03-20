# Common Settings Types Explained

For help on the various Types used in `Database.tt`, this page explains the available enumerations.

## Settings.DatabaseType

Specifies which database provider to use for reverse engineering.

```csharp
public enum DatabaseType
{
    SqlServer,   // Microsoft SQL Server (fully supported)
    SqlCe,       // SQL Server Compact Edition (fully supported)
    SQLite,      // SQLite (fully supported)
    Plugin,      // Custom plugin — see Settings.DatabaseReaderPlugin
    PostgreSQL,  // PostgreSQL (fully supported)
    MySql,       // Not yet fully implemented
    Oracle       // Not yet fully implemented
}
```

**Example:**
```csharp
Settings.DatabaseType = DatabaseType.SqlServer;
```

For `Plugin`, specify the DLL path:
```csharp
Settings.DatabaseType       = DatabaseType.Plugin;
Settings.DatabaseReaderPlugin = "c:\\Path\\YourDatabaseReader.dll,Full.Name.Of.Class.Including.Namespace";
```

---

## Settings.TemplateType

Specifies which code generation template to use. Choose based on your target EF version.

```csharp
public enum TemplateType
{
    Ef6,              // Entity Framework 6 (.NET Framework)
    EfCore8,          // EF Core 8
    EfCore9,          // EF Core 9
    EfCore10,         // EF Core 10 (latest)
    FileBasedEf6,     // File-based (Mustache) template for EF 6
    FileBasedCore8,   // File-based (Mustache) template for EF Core 8
    FileBasedCore9,   // File-based (Mustache) template for EF Core 9
    FileBasedCore10   // File-based (Mustache) template for EF Core 10
}
```

**Example:**
```csharp
Settings.TemplateType = TemplateType.EfCore10;
```

For custom/persistent file-based templates:
```csharp
Settings.TemplateType   = TemplateType.FileBasedCore10;
Settings.TemplateFolder = @"c:\path_to_your_templates";
// Or relative to the .tt file:
Settings.TemplateFolder = Path.Combine(Settings.Root, "Templates");
```

See [Custom file-based templates](Custom-file-based-templates) for details.

---

## Settings.GeneratorType

Specifies which generator implementation to use.

```csharp
public enum GeneratorType
{
    Ef6,    // Use with TemplateType.Ef6 or TemplateType.FileBasedEf6
    EfCore, // Use with TemplateType.EfCore8/9/10 or TemplateType.FileBasedCore8/9/10
    Custom  // Edit GeneratorCustom class to provide your own implementation
}
```

**Pairing rules:**

| TemplateType          | GeneratorType |
|-----------------------|---------------|
| `Ef6`                 | `Ef6`         |
| `EfCore8/9/10`        | `EfCore`      |
| `FileBasedEf6`        | `Ef6`         |
| `FileBasedCore8/9/10` | `EfCore`      |

**Example:**
```csharp
Settings.TemplateType  = TemplateType.EfCore10;
Settings.GeneratorType = GeneratorType.EfCore;
```

---

## Settings.FileManagerType

Controls how generated files are written to disk and integrated with Visual Studio.

```csharp
public enum FileManagerType
{
    VisualStudio, // .NET 4.x projects: uses EF6.Utility.CS.ttinclude to add/remove files from the VS project
    EfCore,       // .NET Core projects: writes files directly; VS auto-detects them
    Custom,       // [Obsolete] Use EfCore instead
    Null          // For testing only — no files are written
}
```

**How to choose:**

Open your `.csproj` file in a text editor:
- If it **does NOT** list individual `.cs` files with `<Compile Include="..." />` → use `FileManagerType.EfCore`
- If it **does** list individual files → use `FileManagerType.VisualStudio`

All modern SDK-style projects (ASP.NET Core, .NET 5+) use `FileManagerType.EfCore`.

**Example:**
```csharp
Settings.FileManagerType = FileManagerType.EfCore; // .NET Core / .NET 5+
Settings.FileManagerType = FileManagerType.VisualStudio; // .NET Framework 4.x
```

---

## Settings.OnConfiguration

**EF Core only — has no effect on EF 6.**

Controls what code is generated inside `DbContext.OnConfiguring()`.

```csharp
public enum OnConfiguration
{
    Configuration,    // IConfiguration is injected via constructor; connection string is read from appsettings.json
    ConnectionString, // Connection string is embedded directly in OnConfiguring
    Omit              // OnConfiguring method is completely removed (use DI registration instead)
}
```

See [Settings.OnConfiguration](Settings.OnConfiguration) for full details and examples.

---

## Elements (Settings.ElementsToGenerate)

A flags enum controlling which code elements are generated.

```csharp
[Flags]
public enum Elements
{
    None              = 0,
    Poco              = 1,   // POCO entity classes
    Context           = 2,   // DbContext class (and FakeDbContext if AddUnitTestingDbContext = true)
    Interface         = 4,   // IDbContext interface
    PocoConfiguration = 8,   // Fluent API configuration mapping classes
    Enum              = 16   // Enumeration classes
}
```

**Example — generate everything:**
```csharp
Settings.ElementsToGenerate = Elements.Poco | Elements.Context | Elements.Interface | Elements.PocoConfiguration | Elements.Enum;
```

**Example — generate only POCO classes (e.g., in a dedicated Entities project):**
```csharp
Settings.ElementsToGenerate = Elements.Poco;
```

**Example — generate only context and interface (e.g., in a dedicated Data project):**
```csharp
Settings.ElementsToGenerate = Elements.Context | Elements.Interface;
```

---

## CommentsStyle (Settings.IncludeComments / Settings.IncludeExtendedPropertyComments)

```csharp
[Flags]
public enum CommentsStyle
{
    None,           // No comments generated
    InSummaryBlock, // Comments placed in /// <summary> XML doc blocks
    AtEndOfField    // Comments placed at end of the property line
}
```

**Example:**
```csharp
Settings.IncludeComments                = CommentsStyle.AtEndOfField;
Settings.IncludeExtendedPropertyComments = CommentsStyle.InSummaryBlock;
```

---

## OrderProperties (Settings.OrderProperties)

Controls the order properties appear within generated POCO classes.

```csharp
public enum OrderProperties
{
    Ordinal,      // Properties appear in database column ordinal order (default)
    Alphabetical  // Properties appear in alphabetical order
}
```

**Example:**
```csharp
Settings.OrderProperties = OrderProperties.Ordinal;
```

---

## GenerationLanguage (Settings.GenerationLanguage)

The language to generate code in. Currently only C# is fully supported.

```csharp
public enum GenerationLanguage
{
    CSharp
}
```

**Example:**
```csharp
Settings.GenerationLanguage = GenerationLanguage.CSharp;
Settings.FileExtension      = ".cs";
```
