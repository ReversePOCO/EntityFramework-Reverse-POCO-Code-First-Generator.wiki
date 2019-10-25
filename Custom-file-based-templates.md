This is activated if
```c#
Settings.TemplateType = TemplateType.FileBased;
```

Using `Settings.TemplateType = TemplateType.FileBased` means that you want to use your own custom templates for file generation. Therefore you need to specify the folder where those templates exist.

## Single context generation
If you are using the single context generation (`Settings.GenerateSingleDbContext = true`), you can do that via:
```c#
Settings.TemplateFolder = "c:\\path_to_your_templates"; // Specify your path here
```

If the path is relative to your project, you can use:
```c#
Settings.TemplateFolder = Path.Combine(Settings.Root, "Templates");
```

Settings.Root is set to the full path where your `<database.tt>` file exists.

## EF6 templates
EF6 template files can be [downloaded here](https://reversepocostorage.blob.core.windows.net/public-file-share/Efrpg_Ef6_Templates.zip).

## Multi-context generation
If you are using the multi-context generation (`Settings.GenerateSingleDbContext = false`), then please
[read this.](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/wiki/Generating-multiple-database-contexts-in-a-single-go#custom-file-based-templates)

# Required template files
The templates use a mixture of plain text files for a list of Usings to place at the top of the generated code, and a mustache template file. The {{Mustache}} template documentation is available at [github.com/jehugaleahsa/mustache-sharp](https://github.com/jehugaleahsa/mustache-sharp)
For examples of usage, take a look at the `TemplateEf6` and `TemplateEfCore` classes.

Each template is passed in a data model to convert into code. This model is created by the `CodeGenerator` class which is then passed, along with the template text, to the mustache compiler to be transformed.

Thanks to the awesome work by Travis Parks and Keith Williams for the Mustache# for .NET Core library which is available at [github.com/SunBrandingSolutions/mustache-sharp](https://github.com/SunBrandingSolutions/mustache-sharp)

### DatabaseContextInterfaceUsings.txt
This contains the usings required for the database context interface. Place each using namespace on a separate line, no `using` or `;`. For example:
```
System
System.Collections.Generic
System.Data.Entity
System.Data.Entity.Infrastructure
System.Data.Entity.Validation
System.Linq
System.Threading
System.Threading.Tasks
```

### DatabaseContextInterface.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class InterfaceModel
{
    public string interfaceModifier                                      { get; set; }
    public string DbContextInterfaceName                                 { get; set; }
    public string DbContextInterfaceBaseClasses                          { get; set; }
    public string DbContextName                                          { get; set; }
    public List<TableTemplateData> tables                                { get; set; }
    public List<string> AdditionalContextInterfaceItems                  { get; set; }
    public bool addSaveChanges                                           { get; set; }
    public List<StoredProcTemplateData> storedProcs                      { get; set; }
    public bool hasStoredProcs                                           { get; set; }
    public List<TableValuedFunctionsTemplateData> tableValuedFunctions   { get; set; }
    public List<ScalarValuedFunctionsTemplateData> scalarValuedFunctions { get; set; }
    public bool hasTableValuedFunctions                                  { get; set; }
    public bool hasScalarValuedFunctions                                 { get; set; }
}
```

### DatabaseContextUsings.txt
This contains the usings required for the database context. Place each using namespace on a separate line, no `using` or `;`. For example:
```
System
System.Collections.Generic
System.ComponentModel.DataAnnotations.Schema
System.Data
System.Data.Common
System.Data.Entity
System.Data.Entity.Core.Objects
System.Data.Entity.Infrastructure
System.Data.Entity.Infrastructure.Annotations
System.Data.SqlClient
System.Data.SqlTypes
System.Linq
System.Threading.Tasks
```

### DatabaseContext.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class ContextModel
{
    public string DbContextClassModifiers                                { get; set; }
    public string DbContextName                                          { get; set; }
    public string DbContextBaseClass                                     { get; set; }
    public bool AddParameterlessConstructorToDbContext                   { get; set; }
    public bool HasDefaultConstructorArgument                            { get; set; }
    public string DefaultConstructorArgument                             { get; set; }
    public string ConfigurationClassName                                 { get; set; }
    public string contextInterface                                       { get; set; }
    public string setInitializer                                         { get; set; }
    public bool DbContextClassIsPartial                                  { get; set; }
    public bool SqlCe                                                    { get; set; }
    public List<TableTemplateData> tables                                { get; set; }
    public bool hasTables                                                { get; set; }
    public List<string> indexes                                          { get; set; }
    public bool hasIndexes                                               { get; set; }
    public List<StoredProcTemplateData> storedProcs                      { get; set; }
    public bool hasStoredProcs                                           { get; set; }
    public List<string> tableValuedFunctionComplexTypes                  { get; set; }
    public bool hasTableValuedFunctionComplexTypes                       { get; set; }
    public List<string> AdditionalContextInterfaceItems                  { get; set; }
    public bool addSaveChanges                                           { get; set; }
    public List<TableValuedFunctionsTemplateData> tableValuedFunctions   { get; set; }
    public List<ScalarValuedFunctionsTemplateData> scalarValuedFunctions { get; set; }
    public bool hasTableValuedFunctions                                  { get; set; }
    public bool hasScalarValuedFunctions                                 { get; set; }
    public string ConnectionString                                       { get; set; }
    public bool IncludeObjectContextConstructor                          { get; set; }
    public string QueryString                                            { get; set; }
    public string FromSql                                                { get; set; }
    public string ExecuteSqlCommand                                      { get; set; }
    public string StoredProcModelBuilderCommand                          { get; set; }
    public string StoredProcModelBuilderPostCommand                      { get; set; }
}
```

### DatabaseContextFactoryUsings.txt
This contains the usings required for the database context factory. Place each using namespace on a separate line, no `using` or `;`. For example:
```
System;
System.Data.Entity.Infrastructure;
```

### DatabaseContextFactory.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class FactoryModel
{
    public string classModifier { get; set; }
    public string contextName   { get; set; }
}
```

### FakeDatabaseContextUsings.txt
This contains the usings required for the fake database context. Place each using namespace on a separate line, no `using` or `;`. For example:
```
System
System.Collections.Generic
System.Data.Entity
System.Data.Entity.Infrastructure
System.Data.Entity.Validation
System.Linq
System.Threading
System.Threading.Tasks
```

### FakeDatabaseContext.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class FakeContextModel
{
    public string DbContextClassModifiers                                { get; set; }
    public string DbContextName                                          { get; set; }
    public string DbContextBaseClass                                     { get; set; }
    public string contextInterface                                       { get; set; }
    public bool DbContextClassIsPartial                                  { get; set; }
    public List<TableTemplateData> tables                                { get; set; }
    public List<StoredProcTemplateData> storedProcs                      { get; set; }
    public bool hasStoredProcs                                           { get; set; }
    public List<TableValuedFunctionsTemplateData> tableValuedFunctions   { get; set; }
    public List<ScalarValuedFunctionsTemplateData> scalarValuedFunctions { get; set; }
    public bool hasTableValuedFunctions                                  { get; set; }
    public bool hasScalarValuedFunctions                                 { get; set; }
}
```

### FakeDbSetUsings.txt
This contains the usings required for the fake DbSet. Place each using namespace on a separate line, no `using` or `;`. For example:
```
System
System.Collections
System.Collections.Generic
System.Collections.ObjectModel
System.Data.Entity
System.Data.Entity.Infrastructure
System.Linq
System.Linq.Expressions
System.Reflection
System.Threading
System.Threading.Tasks
```

### FakeDbSet.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class FakeDbSetModel
{
    public string DbContextClassModifiers { get; set; }
    public bool DbContextClassIsPartial   { get; set; }
    public bool IsEfCore2                 { get; set; }
    public bool IsEfCore3                 { get; set; }
}
```

### PocoUsings.txt
This contains the usings required for the plain old class objects (POCO's). Place each using namespace on a separate line, no `using` or `;`. For example:
```
System
System.Collections.Generic
System.Data.Entity.Infrastructure
System.Threading
System.Threading.Tasks
```

### Poco.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class PocoModel
{
    public bool HasNoPrimaryKey                                               { get; set; }
    public string Name                                                        { get; set; }
    public string NameHumanCaseWithSuffix                                     { get; set; }
    public string ClassModifier                                               { get; set; }
    public string ClassComment                                                { get; set; }
    public string ExtendedComments                                            { get; set; }
    public string ClassAttributes                                             { get; set; }
    public string BaseClasses                                                 { get; set; }
    public string InsideClassBody                                             { get; set; }
    public List<PocoColumnModel> Columns                                      { get; set; }
    public bool HasReverseNavigation                                          { get; set; }
    public List<PocoReverseNavigationPropertyModel> ReverseNavigationProperty { get; set; }
    public bool HasForeignKey                                                 { get; set; }
    public string ForeignKeyTitleComment                                      { get; set; }
    public List<PocoForeignKeyModel> ForeignKeys                              { get; set; }
    public bool CreateConstructor                                             { get; set; }
    public List<PocoColumnsWithDefaultsModel> ColumnsWithDefaults             { get; set; }
    public List<string> ReverseNavigationCtor                                 { get; set; }
    public bool EntityClassesArePartial                                       { get; set; }
}

public class PocoColumnModel
{
    public bool AddNewLineBefore                  { get; set; }
    public bool HasSummaryComments                { get; set; }
    public string SummaryComments                 { get; set; }
    public List<string> Attributes                { get; set; }
    public bool OverrideModifier                  { get; set; }
    public string WrapIfNullable                  { get; set; }
    public string NameHumanCase                   { get; set; }
    public string PrivateSetterForComputedColumns { get; set; }
    public string PropertyInitialisers            { get; set; }
    public string InlineComments                  { get; set; }
}

public class PocoReverseNavigationPropertyModel
{
    public bool ReverseNavHasComment                            { get; set; }
    public string ReverseNavComment                             { get; set; }
    public string[] AdditionalReverseNavigationsDataAnnotations { get; set; }
    public string Definition                                    { get; set; }
}

public class PocoForeignKeyModel
{
    public bool HasFkComment                             { get; set; }
    public string FkComment                              { get; set; }
    public string[] AdditionalForeignKeysDataAnnotations { get; set; }
    public string[] AdditionalDataAnnotations            { get; set; }
    public string Definition                             { get; set; }
}

public class PocoColumnsWithDefaultsModel
{
    public string NameHumanCase { get; set; }
    public string Default       { get; set; }
}
```

### PocoConfigurationUsings.txt
This contains the usings required for the Poco configuration. Place each using namespace on a separate line, no `using` or `;`. For example:
```
System
System.Collections.Generic
System.Data.Entity.Infrastructure
System.Threading
System.Threading.Tasks
```

### PocoConfiguration.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class PocoConfigurationModel
{
    public string Name                                                        { get; set; }
    public string ConfigurationClassName                                      { get; set; }
    public string NameHumanCaseWithSuffix                                     { get; set; }
    public string Schema                                                      { get; set; }
    public string PrimaryKeyNameHumanCase                                     { get; set; }
    public bool HasSchema                                                     { get; set; }
    public string ClassModifier                                               { get; set; }
    public string ClassComment                                                { get; set; }
    public List<string> Columns                                               { get; set; }
    public bool HasReverseNavigation                                          { get; set; }
    public List<PocoReverseNavigationPropertyModel> ReverseNavigationProperty { get; set; }
    public bool HasForeignKey                                                 { get; set; }
    public List<string> ForeignKeys                                           { get; set; }
    public List<string> MappingConfiguration                                  { get; set; }
    public List<string> Indexes                                               { get; set; }
    public bool HasIndexes                                                    { get; set; }
    public bool ConfigurationClassesArePartial                                { get; set; }
}
```

### StoredProcReturnModelUsings.txt
This contains the usings required for the stored procedure return models. Place each using namespace on a separate line, no `using` or `;`. For example:
```
System
System.Collections.Generic
```

### StoredProcReturnModels.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class StoredProcReturnModel
{
    public string ResultClassModifiers                                 { get; set; }
    public string WriteStoredProcReturnModelName                       { get; set; }
    public bool SingleModel                                            { get; set; }
    public List<string> SingleModelReturnColumns                       { get; set; }
    public List<MultipleModelReturnColumns> MultipleModelReturnColumns { get; set; }
}
```

### Usings.mustache
This contains a mustache text used to convert the `List<string> usings` into code. There is no model class.

### Enums.mustache
This contains a mustache text used to convert the model into code. The model is as follows:
```c#
public class Enumeration
{
    public readonly string EnumName;
    public readonly List<KeyValuePair<string, string>> Items;
}
```

# Examples
Not all of the examples are listed here, just a few of the smallest ones to give you an idea of what they look like.

### Enums.mustache
```
public enum {{EnumName}}{{#newline}}
{{{#newline}}
{{#each Items}}
    {{Key}} = {{Value}},{{#newline}}
{{/each}}
}{{#newline}}
```

### StoredProcReturnModels.mustache
```
{{ResultClassModifiers}} class {{WriteStoredProcReturnModelName}}{{#newline}}
{{{#newline}}
{{#if SingleModel}}
{{#each SingleModelReturnColumns}}
    {{this}}{{#newline}}
{{/each}}
{{#else}}
{{#each MultipleModelReturnColumns}}
    public class ResultSetModel{{Model}}{{#newline}}
    {{{#newline}}
{{#each ReturnColumns}}
        {{this}}{{#newline}}
{{/each}}
    }{{#newline}}
    public List<ResultSetModel{{Model}}> ResultSet{{Model}};{{#newline}}
{{/each}}
{{/if}}
}{{#newline}}
```

### Usings.mustache
```
{{#each this}}
using {{this}};{{#newline}}
{{/each}}
```

## Mustache tips
* Don't forget to use `{{#newline}}` at the end of lines.
* Put `{{#if}}`, `{{/if}}`, etc at the start of a line, otherwise you end up with extra spaces in the generated code.