# Settings Reference

Every setting in `Database.tt`, A to Z, with a one-line summary and a link to its page.

**Each page shows the generated code before and after**, produced by running the generator rather than typed
from memory, and re-checked by a test so it cannot quietly stop being true.

Settings that are always set together, or that only make sense read together, share a page - the two
collection settings, the five class modifier settings, the three connection string settings. The link takes
you to the right place either way.

## Where to start

New to the generator, or working out why something is not happening:

* [Settings.DatabaseType, TemplateType and GeneratorType](Settings.DatabaseType) - the three you must get right first
* [Settings.ConnectionString and friends](Settings.ConnectionStringName) - and why there are three of them
* [Settings.ElementsToGenerate](Settings.ElementsToGenerate) - which classes get generated at all
* [Settings.GenerateSeparateFiles](Settings.GenerateSeparateFiles) - one file or many
* [Settings.UpdateColumn](Settings.UpdateColumn) - the main hook for reshaping the model
* [Filtering](Filtering) - which tables and columns are read in the first place

Related pages that cover a whole topic rather than one setting:
[Settings Callbacks](Settings-Callbacks) |
[Common Settings Types Explained](Common-Settings-Types-Explained) |
[Full Control Over the Generated Code](Full-Control-Over-the-Generated-Code) |
[Settings runtime values and helpers](Settings.Runtime-Values)

## A to Z

| Setting | What it does |
|---------|--------------|
| [`Settings.AddEnum`](Settings.Enumerations) | Decide which tables become enums, by rule |
| [`Settings.AddEnumDefinitions`](Settings.Enumerations) | Replace a column's type with an enum |
| [`Settings.AddExtraForeignKeys`](Settings.AddExtraForeignKeys) | Relationships the database does not declare |
| [`Settings.AddIDbContextFactory`](Settings.AddIDbContextFactory) | Generates the factory `dotnet ef` looks for |
| [`Settings.AdditionalContextInterfaceItems`](Settings.AdditionalNamespaces) | Extra members on the context interface |
| [`Settings.AdditionalFileFooterText`](Settings.AdditionalFileHeaderText) | Your own lines at the bottom |
| [`Settings.AdditionalFileHeaderText`](Settings.AdditionalFileHeaderText) | Your own lines at the top of each file |
| [`Settings.AdditionalForeignKeysDataAnnotations`](Settings.AdditionalNamespaces) | Attributes on every foreign key property |
| [`Settings.AdditionalNamespaces`](Settings.AdditionalNamespaces) | Extra `using` lines |
| [`Settings.AdditionalReverseNavigationsDataAnnotations`](Settings.AdditionalNamespaces) | Attributes on every reverse navigation |
| [`Settings.AddJsonColumnMappings`](Settings.AddJsonColumnMappings) | Map a JSON column to a real class |
| [`Settings.AddOwnedEntityMappings`](Settings.AddOwnedEntityMappings) | Group prefixed columns into an owned entity |
| [`Settings.AddParameterlessConstructorToDbContext`](Settings.AddParameterlessConstructorToDbContext) | **EF 6.** Whether a parameterless constructor is generated |
| [`Settings.AddUnitTestingDbContext`](Settings.AddUnitTestingDbContext) | Generates FakeDbContext and FakeDbSet |
| [`Settings.AllowNullStrings`](Settings.AllowNullStrings) | `string?` and `#nullable enable` |
| [`Settings.CollectionInterfaceType`](Settings.CollectionType) | The declared collection type: ICollection, IList |
| [`Settings.CollectionType`](Settings.CollectionType) | The concrete collection type: List, ObservableCollection, HashSet |
| [`Settings.ColumnIdentity`](Settings.ColumnIdentity) | The fluent call after ValueGeneratedOnAdd() |
| [`Settings.CommandTimeout`](Settings.CommandTimeout) | How long each schema query may take, in seconds |
| [`Settings.ConfigurationClassesModifiers`](Settings.EntityClassesModifiers) | Modifiers on configuration classes |
| [`Settings.ConfigurationClassName`](Settings.ConfigurationClassName) | Suffix for configuration classes: Configuration, Map, Mapping |
| [`Settings.ConnectionString`](Settings.ConnectionStringName) | The connection string the **generator** uses at design time |
| [`Settings.ConnectionStringActions`](Settings.ConnectionStringName) | Extra fluent calls appended to the provider setup |
| [`Settings.ConnectionStringName`](Settings.ConnectionStringName) | A key your **application** looks up at run time |
| [`Settings.ContextFolder`](Settings.PocoFolder) | Sub-folder for the DbContext |
| [`Settings.ContextNamespace`](Settings.Namespace) | A `using` for where the DbContext lives |
| [`Settings.DatabaseType`](Settings.DatabaseType) | Which database to read: SqlServer, PostgreSQL, MySql, Oracle, SQLite |
| [`Settings.DbContextBaseClass`](Settings.DbContextBaseClass) | What the context inherits from, e.g. IdentityDbContext |
| [`Settings.DbContextClassModifiers`](Settings.EntityClassesModifiers) | Modifiers on the context. `partial` enables OnModelCreatingPartial |
| [`Settings.DbContextInterfaceBaseClasses`](Settings.DbContextBaseClass) | What the interface extends |
| [`Settings.DbContextInterfaceModifiers`](Settings.EntityClassesModifiers) | Modifiers on the interface |
| [`Settings.DbContextInterfaceName`](Settings.DbContextName) | The interface name; empty string means no interface |
| [`Settings.DbContextName`](Settings.DbContextName) | The generated context class name |
| [`Settings.DefaultConstructorArgument`](Settings.Runtime-Values) | **EF 6.** What the parameterless constructor passes to base |
| [`Settings.DefaultSchema`](Settings.Runtime-Values) | The schema that is never prepended. Set by the reader |
| [`Settings.DisableGeographyTypes`](Settings.DisableGeographyTypes) | Skips spatial columns. **On by default** |
| [`Settings.ElementsToGenerate`](Settings.ElementsToGenerate) | Which kinds of class to generate at all |
| [`Settings.EntityClassesModifiers`](Settings.EntityClassesModifiers) | Modifiers on entity classes - usually `public partial` |
| [`Settings.Enumerations`](Settings.Enumerations) | Turn a lookup table's rows into a C# enum |
| [`Settings.FakeDbContextInDebugOnlyMode`](Settings.AddUnitTestingDbContext) | Wraps the fakes in `#if DEBUG` |
| [`Settings.FileExtension`](Settings.TemplateFolder) | The extension on generated files |
| [`Settings.FilterCount`](Settings.Runtime-Values) | How many contexts the run produced. Read-only |
| [`Settings.ForeignKeyAnnotationsProcessing`](Settings.ForeignKeyAnnotationsProcessing) | Attributes on navigation properties |
| [`Settings.ForeignKeyFilterFunc`](Settings.ForeignKeyFilterFunc) | Drop a relationship, or just its reverse navigation |
| [`Settings.ForeignKeyName`](Settings.ForeignKeyName) | Name the navigation properties |
| [`Settings.GenerateHasDefaultValueSql`](Settings.GenerateHasDefaultValueSql) | **EF Core.** Defaults in the EF model, not just the POCO |
| [`Settings.GenerateSeparateFiles`](Settings.GenerateSeparateFiles) | One file per class instead of one big Database.cs |
| [`Settings.GenerateSingleDbContext`](Settings.GenerateSingleDbContext) | One context, or many driven by database settings tables |
| [`Settings.GenerationLanguage`](Settings.TemplateFolder) | C# or the experimental Javascript type map |
| [`Settings.GeneratorType`](Settings.DatabaseType) | Which generation engine runs. Must be paired with TemplateType |
| [`Settings.HiLoSequences`](Settings.ColumnIdentity) | Client-side id blocks from a database sequence |
| [`Settings.IncludeCodeGeneratedAttribute`](Settings.IncludeCodeGeneratedAttribute) | `[GeneratedCode]` on each class |
| [`Settings.IncludeColumnsWithDefaults`](Settings.IncludeColumnsWithDefaults) | Copies database defaults into the POCO |
| [`Settings.IncludeComments`](Settings.IncludeComments) | Column names, keys and lengths as comments |
| [`Settings.IncludeConnectionSettingComments`](Settings.ShowLicenseInfo) | Database edition and version at generation time |
| [`Settings.IncludeExtendedPropertyComments`](Settings.IncludeComments) | Your database's own column descriptions |
| [`Settings.IncludeFieldNameConstants`](Settings.IncludeFieldNameConstants) | A `const string` per property holding its own name |
| [`Settings.IncludeGeneratorVersionInCode`](Settings.ShowLicenseInfo) | The generator version. Needs ShowLicenseInfo too |
| [`Settings.IncludeQueryTraceOn9481Flag`](Settings.CommandTimeout) | Works around the SQL Server 2014 cardinality estimator |
| [`Settings.InterfaceFolder`](Settings.PocoFolder) | Sub-folder for the interface |
| [`Settings.InterfaceNamespace`](Settings.Namespace) | A `using` for where the interface lives |
| [`Settings.MappingTableRename`](Settings.MappingTableRename) | Name collections from a many-to-many table |
| [`Settings.MergeMultipleStoredProcModelsIfAllSame`](Settings.StoredProcedureReturnTypes) | Collapses identical result sets into one |
| [`Settings.MultiContextAllFieldsColumnProcessing`](Settings.MultiContextAllFieldsProcessing) | Read your own columns from the settings tables |
| [`Settings.MultiContextAllFieldsFunctionProcessing`](Settings.MultiContextAllFieldsProcessing) | The same, per function |
| [`Settings.MultiContextAllFieldsStoredProcedureProcessing`](Settings.MultiContextAllFieldsProcessing) | The same, per stored procedure |
| [`Settings.MultiContextAllFieldsTableProcessing`](Settings.MultiContextAllFieldsProcessing) | The same, per table |
| [`Settings.MultiContextAttributeDelimiter`](Settings.GenerateSingleDbContext) | Separator for several attributes in one settings column |
| [`Settings.MultiContextSettingsConnectionString`](Settings.GenerateSingleDbContext) | Where the MultiContext.* tables live |
| [`Settings.MultiContextSettingsPlugin`](Settings.GenerateSingleDbContext) | Your own multi-context settings reader |
| [`Settings.Namespace`](Settings.Namespace) | The namespace all generated code goes into |
| [`Settings.NullableReverseNavigationProperties`](Settings.NullableShortHand) | Nullable reverse navigation on one-to-one |
| [`Settings.NullableShortHand`](Settings.NullableShortHand) | `int?` rather than `Nullable<int>` |
| [`Settings.OnConfiguration`](Settings.OnConfiguration) | **EF Core.** Connection string, IConfiguration, or nothing |
| [`Settings.OrderProperties`](Settings.OrderProperties) | Column order or alphabetical |
| [`Settings.OwnedEntityFolder`](Settings.PocoFolder) | Sub-folder for owned entity classes |
| [`Settings.PocoConfigurationFolder`](Settings.PocoFolder) | Sub-folder for the configuration classes |
| [`Settings.PocoConfigurationNamespace`](Settings.Namespace) | A `using` for where the configurations live |
| [`Settings.PocoFolder`](Settings.PocoFolder) | Sub-folder for the entity classes |
| [`Settings.PocoNamespace`](Settings.Namespace) | A `using` for where the entities live |
| [`Settings.PrependSchemaName`](Settings.PrependSchemaName) | `sales.Order` becomes `sales_Order` |
| [`Settings.PrependSchemaNameForStoredProcedure`](Settings.PrependSchemaNameForStoredProcedure) | Per-procedure control of the above |
| [`Settings.PrependSchemaNameForTable`](Settings.PrependSchemaNameForTable) | Per-table control of the above |
| [`Settings.ReadStoredProcReturnObjectCompleted`](Settings.StoredProcedureReturnTypes) | Adjust a discovered result shape |
| [`Settings.ReadStoredProcReturnObjectException`](Settings.StoredProcedureReturnTypes) | Handle a failed result-shape discovery |
| [`Settings.ResultClassModifiers`](Settings.EntityClassesModifiers) | Modifiers on stored procedure return models |
| [`Settings.Root`](Settings.Runtime-Values) | The folder holding your .tt file. Read-only |
| [`Settings.ShowLicenseInfo`](Settings.ShowLicenseInfo) | Licence details in the file header |
| [`Settings.StoredProcedureRename`](Settings.StoredProcedureRename) | Rename the generated method |
| [`Settings.StoredProcedureReturnModelRename`](Settings.StoredProcedureReturnModelRename) | Rename the generated result class |
| [`Settings.StoredProcedureReturnTypes`](Settings.StoredProcedureReturnTypes) | Return an entity you already have |
| [`Settings.TableRename`](Settings.TableRename) | Rename a table before anything else happens to it |
| [`Settings.TableSuffix`](Settings.TableSuffix) | Appends a suffix to every entity class name |
| [`Settings.TemplateFile`](Settings.Runtime-Values) | The .tt file name. Read-only |
| [`Settings.TemplateFolder`](Settings.TemplateFolder) | Where the Mustache templates are, for FileBased templates |
| [`Settings.TemplateType`](Settings.DatabaseType) | Which code templates to use. Match your EF version, not your .NET version |
| [`Settings.TrimCharFields`](Settings.DisableGeographyTypes) | **EF Core.** TrimEnd() on `char` columns |
| [`Settings.UpdateColumn`](Settings.UpdateColumn) | Rename, retype, hide or annotate a column |
| [`Settings.UpdateEnum`](Settings.Enumerations) | Attributes on the generated enum |
| [`Settings.UpdateEnumMember`](Settings.Enumerations) | Attributes on each enum member |
| [`Settings.UpdateTable`](Settings.UpdateTable) | Base classes, attributes, or drop the table |
| [`Settings.UseDataAnnotations`](Settings.UseDataAnnotations) | Adds [Key], [Required], [MaxLength] and friends |
| [`Settings.UseFileScopedNamespaces`](Settings.Namespace) | `namespace X;` instead of `namespace X { }` |
| [`Settings.UseFolderNameInNamespace`](Settings.PocoFolder) | Makes the namespace follow the output folder |
| [`Settings.UseInheritedBaseInterfaceFunctions`](Settings.AddParameterlessConstructorToDbContext) | Take the interface members from a base interface instead |
| [`Settings.UseLazyLoading`](Settings.UseLazyLoading) | Marks navigation properties `virtual` |
| [`Settings.UseMappingTables`](Settings.UseMappingTables) | **EF 6.** Map many-to-many implicitly |
| [`Settings.UseNamespace`](Settings.Namespace) | Suppresses the namespace declaration entirely |
| [`Settings.UsePascalCase`](Settings.UsePascalCase) | `order_line_item` becomes `OrderLineItem` |
| [`Settings.UsePascalCaseForEnumMembers`](Settings.Enumerations) | The same, for enum member names |
| [`Settings.UsePragma`](Settings.UsePragma) | `#pragma warning disable 1591` |
| [`Settings.UsePrivateSetterForComputedColumns`](Settings.UsePrivateSetterForComputedColumns) | `private set;` on computed columns |
| [`Settings.UsePropertiesForStoredProcResultSets`](Settings.UsePropertiesForStoredProcResultSets) | Properties rather than fields on multi-result-set models |
| [`Settings.UsePropertyInitialisers`](Settings.UsePropertyInitialisers) | Property initialisers instead of a constructor |
| [`Settings.UseRegions`](Settings.UseRegions) | `#region` blocks in single-file output |
| [`Settings.UseResharper`](Settings.UseResharper) | `// ReSharper disable All`. **On by default** |
| [`Settings.ViewProcessing`](Settings.ViewProcessing) | Declare which columns identify a row in a view |
| [`Settings.WriteInsideClassBody`](Settings.WriteInsideClassBody) | Inject C# into every entity class |
