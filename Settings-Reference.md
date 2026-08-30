# Settings Reference

This page documents all settings available in `Database.tt`. Settings are applied before the generator runs; save the file to trigger regeneration.

All settings are members of the static `Settings` class. Unless noted otherwise, they apply to both EF 6 and EF Core.

> **Some settings now have a page of their own**, with worked before-and-after examples of the generated code.
> Where one exists it is linked from the entry here, and it is the fuller answer. So far:
> [ElementsToGenerate](Settings.ElementsToGenerate) |
> [OnConfiguration](Settings.OnConfiguration) |
> [PrependSchemaNameForTable](Settings.PrependSchemaNameForTable) |
> [UpdateColumn](Settings.UpdateColumn) |
> [UsePrivateSetterForComputedColumns](Settings.UsePrivateSetterForComputedColumns)

**"Default" below means the value the shipped `Database.tt` assigns**, which is what you actually get in a new
file. A few of those differ from the `Settings` class field initialiser; the `.tt` line is the one that runs
last, so it is the one that counts.

<!-- Start Document Outline -->

* [Core / Required Settings](#core--required-settings)
   * [Settings.DatabaseType](#settingsdatabasetype)
   * [Settings.TemplateType](#settingstemplatetype)
   * [Settings.GeneratorType](#settingsgeneratortype)
   * [Settings.ConnectionString](#settingsconnectionstring)
   * [Settings.ConnectionStringName](#settingsconnectionstringname)
   * [Settings.ConnectionStringActions](#settingsconnectionstringactions)
   * [Settings.DbContextName](#settingsdbcontextname)
   * [Settings.DbContextInterfaceName](#settingsdbcontextinterfacename)
   * [Settings.Namespace](#settingsnamespace)
   * [Settings.UseFileScopedNamespaces](#settingsusefilescopednamespaces)
   * [Settings.TemplateFolder](#settingstemplatefolder)
   * [Settings.GenerateSeparateFiles](#settingsgenerateseparatefiles)
* [Output File Organization](#output-file-organization)
   * [Settings.ContextFolder](#settingscontextfolder)
   * [Settings.InterfaceFolder](#settingsinterfacefolder)
   * [Settings.PocoFolder](#settingspocofolder)
   * [Settings.PocoConfigurationFolder](#settingspococonfigurationfolder)
   * [Settings.OwnedEntityFolder](#settingsownedentityfolder)
   * [Settings.UseFolderNameInNamespace](#settingsusefoldernameinnamespace)
* [Elements to Generate](#elements-to-generate)
   * [Settings.ElementsToGenerate](#settingselementstogenerate)
* [Cross-Namespace References](#cross-namespace-references)
   * [Settings.ContextNamespace](#settingscontextnamespace)
   * [Settings.InterfaceNamespace](#settingsinterfacenamespace)
   * [Settings.PocoNamespace](#settingspoconamespace)
   * [Settings.PocoConfigurationNamespace](#settingspococonfigurationnamespace)
* [DbContext Settings](#dbcontext-settings)
   * [Settings.DbContextBaseClass](#settingsdbcontextbaseclass)
   * [Settings.DbContextInterfaceBaseClasses](#settingsdbcontextinterfacebaseclasses)
   * [Settings.OnConfiguration](#settingsonconfiguration)
   * [Settings.AddParameterlessConstructorToDbContext](#settingsaddparameterlessconstructortodbcontext)
   * [Settings.AddIDbContextFactory](#settingsaddidbcontextfactory)
   * [Settings.AddUnitTestingDbContext](#settingsaddunittestingdbcontext)
   * [Settings.FakeDbContextInDebugOnlyMode](#settingsfakedbcontextindebugonlymode)
   * [Settings.UseInheritedBaseInterfaceFunctions](#settingsuseinheritedbaseinterfacefunctions)
   * [Settings.AdditionalContextInterfaceItems](#settingsadditionalcontextinterfaceitems)
   * [Settings.DbContextClassModifiers](#settingsdbcontextclassmodifiers)
   * [Settings.DbContextInterfaceModifiers](#settingsdbcontextinterfacemodifiers)
   * [Settings.EntityClassesModifiers](#settingsentityclassesmodifiers)
   * [Settings.ConfigurationClassesModifiers](#settingsconfigurationclassesmodifiers)
   * [Settings.ResultClassModifiers](#settingsresultclassmodifiers)
* [POCO Class Settings](#poco-class-settings)
   * [Settings.UsePascalCase](#settingsusepascalcase)
   * [Settings.UsePascalCaseForEnumMembers](#settingsusepascalcaseforenummembers)
   * [Settings.UseDataAnnotations](#settingsusedataannotations)
   * [Settings.UsePropertyInitialisers](#settingsusepropertyinitialisers)
   * [Settings.UseLazyLoading](#settingsuselazyloading)
   * [Settings.IncludeComments](#settingsincludecomments)
   * [Settings.IncludeExtendedPropertyComments](#settingsincludeextendedpropertycomments)
   * [Settings.CollectionInterfaceType](#settingscollectioninterfacetype)
   * [Settings.CollectionType](#settingscollectiontype)
   * [Settings.NullableShortHand](#settingsnullableshorthand)
   * [Settings.UsePrivateSetterForComputedColumns](#settingsuseprivatesetterforcomputedcolumns)
   * [Settings.IncludeFieldNameConstants](#settingsincludefieldnameconstants)
   * [Settings.IncludeColumnsWithDefaults](#settingsincludecolumnswithdefaults)
   * [Settings.AllowNullStrings](#settingsallownullstrings)
   * [Settings.NullableReverseNavigationProperties](#settingsnullablereversenavigationproperties)
   * [Settings.OrderProperties](#settingsorderproperties)
   * [Settings.TableSuffix](#settingstablesuffix)
   * [Settings.TrimCharFields](#settingstrimcharfields)
* [Schema Settings](#schema-settings)
   * [Settings.PrependSchemaName](#settingsprependschemaname)
   * [Settings.PrependSchemaNameForTable](#settingsprependschemanamefortable)
   * [Settings.DefaultSchema](#settingsdefaultschema)
* [Configuration Class Settings](#configuration-class-settings)
   * [Settings.ConfigurationClassName](#settingsconfigurationclassname)
* [Stored Procedure Settings](#stored-procedure-settings)
   * [Settings.UsePropertiesForStoredProcResultSets](#settingsusepropertiesforstoredprocresultsets)
   * [Settings.MergeMultipleStoredProcModelsIfAllSame](#settingsmergemultiplestoredprocmodelsifallsame)
   * [Settings.StoredProcedureReturnTypes](#settingsstoredprocedurereturntypes)
* [Code Formatting / Suppression](#code-formatting--suppression)
   * [Settings.UseRegions](#settingsuseregions)
   * [Settings.UseNamespace](#settingsusenamespace)
   * [Settings.UsePragma](#settingsusepragma)
   * [Settings.UseResharper](#settingsuseresharper)
   * [Settings.ShowLicenseInfo](#settingsshowlicenseinfo)
   * [Settings.IncludeConnectionSettingComments](#settingsincludeconnectionsettingcomments)
   * [Settings.IncludeCodeGeneratedAttribute](#settingsincludecodegeneratedattribute)
   * [Settings.IncludeGeneratorVersionInCode](#settingsincludegeneratorversionincode)
   * [Settings.GenerateHasDefaultValueSql](#settingsgeneratehasdefaultvaluesql)
* [Additional Content](#additional-content)
   * [Settings.AdditionalNamespaces](#settingsadditionalnamespaces)
   * [Settings.AdditionalFileHeaderText](#settingsadditionalfileheadertext)
   * [Settings.AdditionalFileFooterText](#settingsadditionalfilefootertext)
   * [Settings.AdditionalReverseNavigationsDataAnnotations](#settingsadditionalreversenavigationsdataannotations)
   * [Settings.AdditionalForeignKeysDataAnnotations](#settingsadditionalforeignkeysdataannotations)
   * [Settings.GenerationLanguage / Settings.FileExtension](#settingsgenerationlanguage--settingsfileextension)
* [Performance](#performance)
   * [Settings.CommandTimeout](#settingscommandtimeout)
* [Geography / Spatial Types](#geography--spatial-types)
   * [Settings.DisableGeographyTypes](#settingsdisablegeographytypes)
* [SQL Server-Specific](#sql-server-specific)
   * [Settings.IncludeQueryTraceOn9481Flag](#settingsincludequerytraceon9481flag)
* [Removed in v4](#removed-in-v4)
   * [Settings.DatabaseReaderPlugin](#settingsdatabasereaderplugin)
   * [Settings.FileManagerType](#settingsfilemanagertype)
* [Multi-Context Generation](#multi-context-generation)
   * [Settings.GenerateSingleDbContext](#settingsgeneratesingledbcontext)
   * [Settings.MultiContextSettingsConnectionString](#settingsmulticontextsettingsconnectionstring)
   * [Settings.MultiContextAttributeDelimiter](#settingsmulticontextattributedelimiter)
   * [Settings.MultiContextSettingsPlugin](#settingsmulticontextsettingsplugin)
* [HiLo Sequences](#hilo-sequences)
   * [Settings.HiLoSequences](#settingshilosequences)
* [Enumerations](#enumerations)
   * [Settings.Enumerations](#settingsenumerations)
* [Mapping Tables (EF 6 only)](#mapping-tables-ef-6-only)
   * [Settings.UseMappingTables](#settingsusemappingtables)

<!-- End Document Outline -->

---

## Core / Required Settings

### Settings.DatabaseType
**Type:** `DatabaseType` enum
**Default:** `DatabaseType.SqlServer`

Specifies the database provider used to read the schema. See [Common Settings Types Explained](Common-Settings-Types-Explained) for all values.

```csharp
Settings.DatabaseType = DatabaseType.SqlServer;   // SQL Server
Settings.DatabaseType = DatabaseType.PostgreSQL;  // PostgreSQL
Settings.DatabaseType = DatabaseType.SQLite;      // SQLite
Settings.DatabaseType = DatabaseType.MySql;       // MySQL and MariaDB
Settings.DatabaseType = DatabaseType.Oracle;      // Oracle
```

---

### Settings.TemplateType
**Type:** `TemplateType` enum
**Default:** `TemplateType.EfCore10`

Selects the code generation template. Must match the EF version you are targeting.

```csharp
Settings.TemplateType = TemplateType.EfCore10;       // EF Core 10 (latest)
Settings.TemplateType = TemplateType.EfCore9;        // EF Core 9
Settings.TemplateType = TemplateType.EfCore8;        // EF Core 8
Settings.TemplateType = TemplateType.Ef6;            // Entity Framework 6
Settings.TemplateType = TemplateType.FileBasedCore10; // Custom Mustache templates, EF Core 10
```

---

### Settings.GeneratorType
**Type:** `GeneratorType` enum
**Default:** `GeneratorType.EfCore`

Selects the generator implementation. Must be paired correctly with `TemplateType`.

```csharp
Settings.GeneratorType = GeneratorType.EfCore; // Use with EfCore8/9/10 templates
Settings.GeneratorType = GeneratorType.Ef6;    // Use with Ef6 template
Settings.GeneratorType = GeneratorType.Custom; // Edit GeneratorCustom class
```

---

### Settings.ConnectionString
**Type:** `string`
**Default:** `""`
**Required:** Yes

The connection string used by the generator to read your database schema. This is also placed into the generated `DbContext` constructor when `OnConfiguration = ConnectionString`.

```csharp
Settings.ConnectionString = "Data Source=(local);Initial Catalog=MyDatabase;Integrated Security=True;Encrypt=false;TrustServerCertificate=true";
```

**Using an environment variable** (keeps credentials out of source control):
```csharp
Settings.ConnectionString = Environment.GetEnvironmentVariable("MY_DB_CONN", EnvironmentVariableTarget.User);
```

---

### Settings.ConnectionStringName
**Type:** `string`
**Default:** `"MyDbContext"`

The connection string key as it appears in `appsettings.json` / `app.config`. Used in the generated constructor. Not used by the generator itself.

```csharp
Settings.ConnectionStringName = "MyDbContext";
```

---

### Settings.ConnectionStringActions
**Type:** `string`
**Default:** `""`
**EF Core only**

Additional method chain appended to the database provider setup in `OnConfiguring`. Use this to add retry logic, timeouts, etc.

```csharp
Settings.ConnectionStringActions = ".EnableRetryOnFailure(maxRetryCount: 10, maxRetryDelay: TimeSpan.FromSeconds(30), errorNumbersToAdd: null)";
```

---

### Settings.DbContextName
**Type:** `string`
**Default:** `"MyDbContext"`

The class name for the generated `DbContext`.

```csharp
Settings.DbContextName = "NorthwindDbContext";
```

---

### Settings.DbContextInterfaceName
**Type:** `string`
**Default:** `"I" + DbContextName`

The name of the generated context interface. Commented out in `Database.tt`; uncomment to override. Set it to
an empty string to generate a `DbContext` that implements no interface.

```csharp
Settings.DbContextInterfaceName = "INorthwind";
Settings.DbContextInterfaceName = "";  // No interface
```

---

### Settings.Namespace
**Type:** `string`
**Default:** `DefaultNamespace`

The namespace for all generated files. `DefaultNamespace` is supplied by the T4 host and resolves to your
project's root namespace. Use double quotes to override it.

```csharp
Settings.Namespace = "MyCompany.MyProject.Data";
```

---

### Settings.UseFileScopedNamespaces
**Type:** `bool`
**Default:** `false`

When `true`, emits C# 10 file-scoped namespaces (`namespace X;`) instead of block-scoped (`namespace X { }`).
Has no effect when `Settings.UseNamespace = false`. See [File-Scoped Namespaces](File‐Scoped-Namespaces).

---

### Settings.TemplateFolder
**Type:** `string`
**Default:** `Path.Combine(Settings.Root, "Templates")`

Only used when `Settings.TemplateType` is one of the `FileBased*` values. The folder must contain the
`.mustache` and `*Usings.txt` files directly. `Settings.Root` is the folder holding your `.tt` file. See
[Custom File-Based Templates](Custom-File‐Based-Templates).

---

### Settings.GenerateSeparateFiles
**Type:** `bool`
**Default:** `false`

When `true`, each POCO class, configuration mapping, etc. is generated in its own file. When `false`, all output is in a single `Database.cs` file.

```csharp
Settings.GenerateSeparateFiles = true;  // Separate files (recommended for larger projects)
Settings.GenerateSeparateFiles = false; // Single file
```

---

## Output File Organization

`Database.tt` assigns the four folder settings **inside `if (Settings.GenerateSeparateFiles)`**, so they only
take effect when separate files are being generated. With a single output file there is nothing to put in a
sub-folder and the values are never read.

```csharp
if (Settings.GenerateSeparateFiles)
{
    Settings.ContextFolder            = @"";
    Settings.InterfaceFolder          = @"Interface";
    Settings.PocoFolder               = @"Entities";
    Settings.PocoConfigurationFolder  = @"Configuration";
    Settings.UseFolderNameInNamespace = false;
}
```

### Settings.ContextFolder
**Type:** `string`
**Default:** `@""` (alongside the `.tt` file)

Sub-folder for the generated `DbContext` file.

```csharp
Settings.ContextFolder = @"Data";
```

---

### Settings.InterfaceFolder
**Type:** `string`
**Default:** `@"Interface"`

Sub-folder for the generated interface file.

```csharp
Settings.InterfaceFolder = @"Data\Interface";
```

---

### Settings.PocoFolder
**Type:** `string`
**Default:** `@"Entities"`

Sub-folder for the generated POCO entity classes.

```csharp
Settings.PocoFolder = @"Data\Entities";
```

---

### Settings.PocoConfigurationFolder
**Type:** `string`
**Default:** `@"Configuration"`

Sub-folder for the generated Fluent API configuration mapping classes.

```csharp
Settings.PocoConfigurationFolder = @"Data\Configuration";
```

---

### Settings.OwnedEntityFolder
**Type:** `string`
**Default:** `""`

Sub-folder for auto-generated owned entity classes. Falls back to `Settings.PocoFolder` when empty. See
[Owned Entities](Owned-Entities).

```csharp
Settings.OwnedEntityFolder = @"Data\Owned";
```

---

### Settings.UseFolderNameInNamespace
**Type:** `bool`
**Default:** `false`

When `true`, the sub-folder name is appended to the namespace of each generated file.

```csharp
Settings.UseFolderNameInNamespace = true;
// PocoFolder = "Entities" => namespace MyProject.Entities
// PocoConfigurationFolder = "Configuration" => namespace MyProject.Configuration
```

---

## Elements to Generate

### Settings.ElementsToGenerate
**Full page:** [Settings.ElementsToGenerate](Settings.ElementsToGenerate)
**Type:** `Elements` flags enum
**Default:** `Elements.Poco | Elements.Context | Elements.Interface | Elements.PocoConfiguration | Elements.Enum`

Controls which code artifacts are generated. Can be combined with `|`.

```csharp
// Generate everything (default)
Settings.ElementsToGenerate = Elements.Poco | Elements.Context | Elements.Interface | Elements.PocoConfiguration | Elements.Enum;

// Generate only entity classes (for a dedicated Entities project)
Settings.ElementsToGenerate = Elements.Poco;

// Generate only context and interface (for a dedicated Data project)
Settings.ElementsToGenerate = Elements.Context | Elements.Interface;

// Generate only configuration mappings
Settings.ElementsToGenerate = Elements.PocoConfiguration;
```

---

## Cross-Namespace References

Use these when splitting generated elements across multiple assemblies or projects. They add `using` statements; they do not move the files.

### Settings.ContextNamespace
### Settings.InterfaceNamespace
### Settings.PocoNamespace
### Settings.PocoConfigurationNamespace

```csharp
Settings.ContextNamespace           = "MyProject.Data";
Settings.InterfaceNamespace         = "MyProject.Data";
Settings.PocoNamespace              = "MyProject.Data.Entities";
Settings.PocoConfigurationNamespace = "MyProject.Data.Configuration";
```

---

## DbContext Settings

### Settings.DbContextBaseClass
**Type:** `string`
**Default:** `"DbContext"`

The base class for the generated `DbContext`.

```csharp
Settings.DbContextBaseClass = "DbContext";

// ASP.NET Core Identity
Settings.DbContextBaseClass = "IdentityDbContext<ApplicationUser>";

// Custom base class
Settings.DbContextBaseClass = "MyBaseDbContext";
```

---

### Settings.DbContextInterfaceBaseClasses
**Type:** `string`
**Default:** `"IDisposable"`

Base interfaces for the generated `IDbContext` interface.

```csharp
Settings.DbContextInterfaceBaseClasses = "IDisposable";
Settings.DbContextInterfaceBaseClasses = "IDisposable, IMyBaseInterface";
```

---

### Settings.OnConfiguration
**Full page:** [Settings.OnConfiguration](Settings.OnConfiguration)
**Type:** `OnConfiguration` enum
**Default:** `OnConfiguration.ConnectionString`
**EF Core only**

Controls the code generated inside `DbContext.OnConfiguring()`. See [Settings.OnConfiguration](Settings.OnConfiguration) for full details.

```csharp
Settings.OnConfiguration = OnConfiguration.ConnectionString; // Embed connection string
Settings.OnConfiguration = OnConfiguration.Configuration;    // Use IConfiguration DI
Settings.OnConfiguration = OnConfiguration.Omit;             // Remove OnConfiguring entirely
```

---

### Settings.AddParameterlessConstructorToDbContext
**Type:** `bool`
**Default:** `true`
**EF 6 only**

When `true`, adds a parameterless constructor to the `DbContext` that passes the connection string name.

---

### Settings.AddIDbContextFactory
**Type:** `bool`
**Default:** `true`

Adds a default `IDbContextFactory<DbContextName>` implementation for easy dependency injection.

---

### Settings.AddUnitTestingDbContext
**Type:** `bool`
**Default:** `true`

Adds a `FakeDbContext` and `FakeDbSet` for unit testing. See [FakeDbContext](FakeDbContext).

```csharp
Settings.AddUnitTestingDbContext = true;
```

---

### Settings.FakeDbContextInDebugOnlyMode
**Type:** `bool`
**Default:** `false`

When `true`, the generated `Fake*` classes are wrapped in `#if DEBUG` / `#endif` so they are excluded from
Release builds. Only meaningful when `Settings.AddUnitTestingDbContext = true`.

---

### Settings.UseInheritedBaseInterfaceFunctions
**Type:** `bool`
**Default:** `false`

When `true`, the `IDbContext` interface functions come from `DbContextInterfaceBaseClasses` (not generated). When `false`, they are generated explicitly.

---

### Settings.AdditionalContextInterfaceItems
**Type:** `List<string>`
**Default:** empty

Extra method signatures to add to the generated `IDbContext` interface.

```csharp
Settings.AdditionalContextInterfaceItems = new List<string>
{
    "void SetAutoDetectChangesEnabled(bool flag);",
    "int ExecuteSqlCommand(string sql, params object[] parameters);"
};
```

---

### Settings.DbContextClassModifiers
### Settings.DbContextInterfaceModifiers
### Settings.EntityClassesModifiers
### Settings.ConfigurationClassesModifiers
### Settings.ResultClassModifiers
**Type:** `string`
**Default:** `"public"`

Access modifiers for generated classes. Set to `"public partial"` to enable partial classes.

```csharp
Settings.DbContextClassModifiers    = "public partial"; // Enables OnModelCreatingPartial
Settings.EntityClassesModifiers     = "public partial";
Settings.ConfigurationClassesModifiers = "public partial";
```

---

## POCO Class Settings

### Settings.UsePascalCase
**Type:** `bool`
**Default:** `true`

Renames generated C# class and property names to PascalCase. When `false`, names are used as-is from the database.

```csharp
Settings.UsePascalCase = true;  // "order_details" → "OrderDetails"
Settings.UsePascalCase = false; // Names left unchanged
```

---

### Settings.UsePascalCaseForEnumMembers
**Type:** `bool`
**Default:** `true`

Renames generated enum member names to PascalCase.

---

### Settings.UseDataAnnotations
**Type:** `bool`
**Default:** `false`

Adds Data Annotation attributes (`[Key]`, `[Required]`, `[MaxLength]`, `[StringLength]`, `[Display]`, etc.) to generated POCO classes.

```csharp
Settings.UseDataAnnotations = true;
```

Automatically adds:
- `[Key, Column(Order = n)]` for primary key columns
- `[Required]` or `[Required(AllowEmptyStrings = true)]` for non-nullable columns
- `[MaxLength(n)]` and `[StringLength(n)]` for string columns with a max length
- `[MaxLength]` for max-length string columns
- `[Timestamp, ConcurrencyCheck]` for row version columns
- `[Display(Name = "...")]` for all columns
- `[Column(TypeName = "vector(n)")]` for SQL Server 2025 vector columns

---

### Settings.UsePropertyInitialisers
**Type:** `bool`
**Default:** `false`

When `true`, removes the POCO constructor and uses C# 6 property initialisers to set default values instead.

```csharp
Settings.UsePropertyInitialisers = false; // Use constructor to set defaults
Settings.UsePropertyInitialisers = true;  // Use property initialisers: public string Name { get; set; } = "default";
```

---

### Settings.UseLazyLoading
**Type:** `bool`
**Default:** `false`

Marks all navigation properties as `virtual` to support EF lazy loading. See [Lazy Loading](Lazy-Loading) for full setup instructions.

```csharp
Settings.UseLazyLoading = false; // Recommended for web APIs
Settings.UseLazyLoading = true;  // Enable lazy loading (requires additional setup for EF Core)
```

---

### Settings.IncludeComments
**Type:** `CommentsStyle` enum
**Default:** `CommentsStyle.AtEndOfField`

Controls whether non-PascalCase names, PK/FK info, and lengths are added as comments.

```csharp
Settings.IncludeComments = CommentsStyle.None;           // No comments
Settings.IncludeComments = CommentsStyle.AtEndOfField;   // // comment at end of line
Settings.IncludeComments = CommentsStyle.InSummaryBlock; // /// <summary> blocks
```

---

### Settings.IncludeExtendedPropertyComments
**Type:** `CommentsStyle` enum
**Default:** `CommentsStyle.InSummaryBlock`

Controls whether SQL Server extended property values are added as comments to POCO properties.

```csharp
Settings.IncludeExtendedPropertyComments = CommentsStyle.InSummaryBlock;
```

---

### Settings.CollectionInterfaceType
**Type:** `string`
**Default:** `"ICollection"`

The interface type used to declare navigation collection properties.

```csharp
Settings.CollectionInterfaceType = "ICollection";
Settings.CollectionInterfaceType = "IList";
Settings.CollectionInterfaceType = "System.Collections.Generic.List";
```

---

### Settings.CollectionType
**Type:** `string`
**Default:** `"List"`

The concrete type used to instantiate navigation collections.

```csharp
Settings.CollectionType = "List";
Settings.CollectionType = "ObservableCollection"; // Add "System.Collections.ObjectModel" to AdditionalNamespaces
Settings.CollectionType = "HashSet";
```

---

### Settings.NullableShortHand
**Type:** `bool`
**Default:** `true`

Controls nullable type syntax.

```csharp
Settings.NullableShortHand = true;  // int?     (shorthand)
Settings.NullableShortHand = false; // Nullable<int> (longhand)
```

---

### Settings.UsePrivateSetterForComputedColumns
**Full page:** [Settings.UsePrivateSetterForComputedColumns](Settings.UsePrivateSetterForComputedColumns)
**Type:** `bool`
**Default:** `true`

When `true`, computed columns use `private set;` instead of `set;`.

```csharp
Settings.UsePrivateSetterForComputedColumns = true;
// Generates: public string FullName { get; private set; }
```

---

### Settings.IncludeFieldNameConstants
**Type:** `bool`
**Default:** `false`

Adds `public const string {Name}Field = "{Name}";` constants to each POCO class, avoiding magic strings.

```csharp
Settings.IncludeFieldNameConstants = true;
// Generates: public const string FirstNameField = "FirstName";
```

---

### Settings.IncludeColumnsWithDefaults
**Type:** `bool`
**Default:** `true`

When `true`, sets property default values in the constructor to match database column defaults.

---

### Settings.AllowNullStrings
**Type:** `bool`
**Default:** `false`

When `true`, string properties can be nullable (`string?`) and `#nullable enable` is added to the top of each file.

```csharp
Settings.AllowNullStrings = true;  // string? nullable strings
Settings.AllowNullStrings = false; // string non-nullable strings (default)
```

---

### Settings.NullableReverseNavigationProperties
**Type:** `bool`
**Default:** `false`

When `true`, reverse navigation properties for one-to-one relationships are nullable (`MyEntity?`), reflecting that the child may not exist.

```csharp
Settings.NullableReverseNavigationProperties = true;
// Generates: public virtual ChildEntity? Child { get; set; }
```

---

### Settings.OrderProperties
**Type:** `OrderProperties` enum
**Default:** `OrderProperties.Ordinal`

Controls the order properties appear within generated POCO classes.

```csharp
Settings.OrderProperties = OrderProperties.Ordinal;      // Database column order
Settings.OrderProperties = OrderProperties.Alphabetical; // A-Z order
```

---

### Settings.TableSuffix
**Type:** `string`
**Default:** `null`

Appends a suffix to all generated entity class names.

```csharp
Settings.TableSuffix = "Dto";    // Order → OrderDto
Settings.TableSuffix = "Entity"; // Order → OrderEntity
Settings.TableSuffix = null;     // No suffix (default)
```

---

### Settings.TrimCharFields
**Type:** `bool`
**Default:** `false`
**EF Core only**

When `true`, adds `.TrimEnd()` to `char` fields when they are read from the database.

```csharp
Settings.TrimCharFields = true;
```

---

## Schema Settings

### Settings.PrependSchemaName
**Type:** `bool`
**Default:** `true`

Controls whether the schema name is prepended to generated class names for non-default schemas. The schema is
prepended **exactly as the database spells it** - it is not PascalCased - while the table name is singularised
and PascalCased as usual.

```csharp
Settings.PrependSchemaName = true;
// dbo.Orders      → Order
// billing.Orders  → billing_Order

Settings.PrependSchemaName = false;
// dbo.Orders      → Order
// billing.Orders  → Order (potential name conflict!)
```

---

### Settings.PrependSchemaNameForTable
**Full page:** [Settings.PrependSchemaNameForTable](Settings.PrependSchemaNameForTable)
**Type:** `Func<Table, bool>`
**Default:** returns `true` for every table
**Not in `Database.tt`** - you have to add it yourself

Decides per table whether the schema is prepended, instead of `PrependSchemaName`'s all-or-nothing. Only
consulted for tables outside the default schema.

```csharp
Settings.PrependSchemaNameForTable = table =>
    !table.Schema.DbName.Equals("sales", StringComparison.OrdinalIgnoreCase);
```

`Settings.PrependSchemaNameForStoredProcedure` is the same thing for stored procedures.

---

### Settings.DefaultSchema
**Type:** `string`
**Default:** `null`

The schema that is treated as the default and therefore never prepended. It is set for you by the database
reader, so you rarely assign it yourself:

| Database | Default schema |
|----------|----------------|
| SQL Server | `SCHEMA_NAME()`, the connected login's default schema. Falls back to `dbo` |
| PostgreSQL | `public` |
| MySQL / MariaDB | `DATABASE()`, i.e. whatever `Database=` names |
| Oracle | `SYS_CONTEXT('USERENV','CURRENT_SCHEMA')`, i.e. the connected user |
| SQLite | `main` |

Note the SQL Server row: if your login's default schema is not `dbo`, then `dbo` **is** prepended and your
`dbo` tables generate as `dbo_Order`. It is useful to *read* `Settings.DefaultSchema` inside callbacks, which
is why `Database.tt` uses it throughout its `EnumDefinition` and `AddRelationship` examples.

---

## Configuration Class Settings

### Settings.ConfigurationClassName
**Type:** `string`
**Default:** `"Configuration"`

The suffix appended to each POCO class name to create the Fluent API configuration class name.

```csharp
Settings.ConfigurationClassName = "Configuration"; // OrderConfiguration
Settings.ConfigurationClassName = "Mapping";       // OrderMapping
Settings.ConfigurationClassName = "Map";           // OrderMap
```

---

## Stored Procedure Settings

### Settings.UsePropertiesForStoredProcResultSets
**Type:** `bool`
**Default:** `false`

Controls whether stored procedure result set collections are generated as fields or properties.

```csharp
Settings.UsePropertiesForStoredProcResultSets = false; // public List<ResultSet1> ResultSet1;
Settings.UsePropertiesForStoredProcResultSets = true;  // public List<ResultSet1> ResultSet1 { get; set; }
```

---

### Settings.MergeMultipleStoredProcModelsIfAllSame
**Type:** `bool`
**Default:** `true`

Some stored procedures are reported as having multiple result sets when they actually return one. When `true`, identical result sets are merged into one.

---

### Settings.StoredProcedureReturnTypes
**Type:** `Dictionary<string, string>`

Override the generated return type for stored procedures that return entities.

```csharp
// "SalesByYear" stored proc → return SummaryOfSalesByYear entity instead of a generated model
Settings.StoredProcedureReturnTypes.Add("SalesByYear", "SummaryOfSalesByYear");
```

---

## Code Formatting / Suppression

### Settings.UseRegions
**Type:** `bool`
**Default:** `true`

When `false`, suppresses `#region` / `#endregion` blocks.

---

### Settings.UseNamespace
**Type:** `bool`
**Default:** `true`

When `false`, suppresses the `namespace` declaration.

---

### Settings.UsePragma
**Type:** `bool`
**Default:** `false`

When `true`, adds `#pragma warning disable 1591` (ignore "Missing XML Comment") to the top of each generated
file.

---

### Settings.UseResharper
**Type:** `bool`
**Default:** `true`

When `true`, adds ReSharper `// ReSharper disable` comments to suppress inspection warnings.

---

### Settings.ShowLicenseInfo
**Type:** `bool`
**Default:** `false`

When `true`, adds the generator licence info as a comment at the top of each file.

---

### Settings.IncludeConnectionSettingComments
**Type:** `bool`
**Default:** `false`

When `true`, adds a comment describing the connection settings used to generate the file.

---

### Settings.IncludeCodeGeneratedAttribute
**Type:** `bool`
**Default:** `false`

When `true`, adds `[GeneratedCode("EF.Reverse.POCO.Generator", "<version>")]` to generated classes.

---

### Settings.IncludeGeneratorVersionInCode
**Type:** `bool`
**Default:** `false`

When `true`, includes the generator version number in the generated code. Requires `ShowLicenseInfo = true`.

---

### Settings.GenerateHasDefaultValueSql
**Type:** `bool`
**Default:** `false`
**EF Core only**

When `true`, emits `.HasDefaultValueSql("...")` in the entity configuration for columns with a SQL default value. This makes defaults queryable via EF model reflection.

```csharp
Settings.GenerateHasDefaultValueSql = true;
// Generates: builder.Property(x => x.CreatedAt).HasDefaultValueSql("getutcdate()");
```

---

## Additional Content

### Settings.AdditionalNamespaces
**Type:** `List<string>`

Extra `using` namespaces added to all generated files.

```csharp
Settings.AdditionalNamespaces = new List<string>
{
    "Microsoft.AspNetCore.Identity.EntityFrameworkCore",
    "System.ComponentModel.DataAnnotations"
};
```

---

### Settings.AdditionalFileHeaderText
**Type:** `List<string>`

Lines added verbatim near the top of each generated file, below the auto-generated comment.

```csharp
Settings.AdditionalFileHeaderText = new List<string>
{
    "#nullable enable",
    "// Generated by MyTeam generator"
};
```

---

### Settings.AdditionalFileFooterText
**Type:** `List<string>`

Lines added verbatim at the bottom of each generated file, above the closing `// </auto-generated>` comment.

---

### Settings.GenerationLanguage / Settings.FileExtension
**Type:** `GenerationLanguage` enum / `string`
**Default:** `GenerationLanguage.CSharp` / `".cs"`

`GenerationLanguage.Javascript` swaps in a JavaScript type map and is **SQL Server only**; every other database
falls back to C#. It changes the property types only - the templates themselves are unchanged - so treat it as
experimental. Set `FileExtension` to match if you change it.

---

### Settings.AdditionalReverseNavigationsDataAnnotations
**Type:** `string[]`

Data annotation attribute names (without brackets) applied to all reverse navigation properties. Useful for JSON serialization exclusion.

```csharp
Settings.AdditionalReverseNavigationsDataAnnotations = new string[]
{
    "JsonIgnore"  // Also add "Newtonsoft.Json" to AdditionalNamespaces
};
```

---

### Settings.AdditionalForeignKeysDataAnnotations
**Type:** `string[]`

Data annotation attribute names applied to all foreign key properties.

```csharp
Settings.AdditionalForeignKeysDataAnnotations = new string[]
{
    "JsonIgnore"
};
```

---

## Performance

### Settings.CommandTimeout
**Type:** `int`
**Default:** `600`

SQL command timeout in seconds. Set to `0` to wait indefinitely. Some databases can be slow when retrieving schema information.

```csharp
Settings.CommandTimeout = 600;  // 10 minutes (default)
Settings.CommandTimeout = 0;    // No timeout
```

---

## Geography / Spatial Types

### Settings.DisableGeographyTypes
**Type:** `bool`
**Default:** `true`

Disables generation of spatial types (`geography`, `geometry`). **The shipped `Database.tt` sets this to
`true`, so spatial types are off until you turn them on.** Leaving it `true` is also what OData needs, since
OData does not support entities with geometry/geography types.

```csharp
Settings.DisableGeographyTypes = true;  // Disable - the shipped default
Settings.DisableGeographyTypes = false; // Enable spatial types
```

When `true`, a stored procedure with a spatial parameter or a spatial column in its return model is not
generated at all.

See [Spatial Types](Spatial-Types) for setup.

---

## SQL Server-Specific

### Settings.IncludeQueryTraceOn9481Flag
**Type:** `bool`
**Default:** `false`

When `true`, adds `OPTION (QUERYTRACEON 9481)` to schema queries. Use this if SQL Server 2014 appears to freeze or take a very long time when the `.tt` file is saved. Requires elevated database privileges.

---

## Removed in v4

### Settings.DatabaseReaderPlugin

**Removed.** `Settings.DatabaseReaderPlugin` and `DatabaseType.Plugin` let you supply your own schema reader as
a .NET Framework assembly loaded into the T4 host. Database reading now happens in the separate `efrpg` tool,
so there is nothing to load it into.

If you were using one, please open an issue describing what your plugin did. If it read a database EFRPG does
not support, that is a case for adding the dialect to the tool.

### Settings.FileManagerType

**Removed.** See above.

---


## Multi-Context Generation

### Settings.GenerateSingleDbContext
**Type:** `bool`
**Default:** `true`

When `false`, enables multi-context generation mode. See [Generating multiple database contexts in a single go](Generating-Multiple-Database-Contexts-in-a-Single-Go).

---

### Settings.MultiContextSettingsConnectionString
**Type:** `string`
**Default:** `""`

Connection string to the database containing the multi-context settings tables. Leave empty to use the same database as `ConnectionString`.

---

### Settings.MultiContextAttributeDelimiter
**Type:** `char`
**Default:** `'~'`

The character used to split multiple attribute values stored in one `MultiContext.*` settings column, for
example `'[Foo]~[Bar]'`.

---

### Settings.MultiContextSettingsPlugin
**Type:** `string`
**Default:** `""`

`"c:\\Path\\YourMultiDbSettingsReader.dll,Full.Name.Of.Class.Including.Namespace"`. Supplies your own reader
for the multi-context settings instead of the built-in `MultiContext.*` tables. Setting it also stops the
`efrpg` tool being asked to read those tables.

---

## HiLo Sequences

### Settings.HiLoSequences
**Type:** `List<HiLoSequence>`

Configures HiLo sequence-based identity generation for specific tables/columns instead of the default identity column.

```csharp
Settings.HiLoSequences = new List<HiLoSequence>
{
    new HiLoSequence
    {
        Schema         = "dbo",
        Table          = "Employees",      // Use * to match all tables in the schema
        SequenceName   = "EmployeeSequence",
        SequenceSchema = "dbo"
    }
};
```

---

## Enumerations

### Settings.Enumerations
**Type:** `List<EnumerationSettings>`

Defines database tables that should be read and converted into C# enumerations. See [Enum Generation from Table Data](Enum-Generation-from-Table-Data) for full details.

---

## Mapping Tables (EF 6 only)

### Settings.UseMappingTables
**Type:** `bool`
**Default:** `false`

**EF 6 only.** When `true`, many-to-many mapping tables are not generated as POCOs; instead, EF generates them implicitly via `HasMany(...).WithMany(...)`. Must be `false` for EF Core.

```csharp
Settings.UseMappingTables = true;  // EF 6 only
Settings.UseMappingTables = false; // Required for EF Core
```
