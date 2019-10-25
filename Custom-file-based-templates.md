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
    public string interfaceModifier;
    public string DbContextInterfaceName;
    public string DbContextInterfaceBaseClasses;
    public string DbContextName;
    public List<TableTemplateData> tables;
    public List<string> AdditionalContextInterfaceItems;
    public bool addSaveChanges;
    public List<StoredProcTemplateData> storedProcs;
    public bool hasStoredProcs;
    public List<TableValuedFunctionsTemplateData> tableValuedFunctions;
    public bool hasTableValuedFunctions;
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
    public string DbContextClassModifiers;
    public string DbContextName;
    public string DbContextBaseClass;
    public bool AddParameterlessConstructorToDbContext;
    public bool HasDefaultConstructorArgument;
    public string DefaultConstructorArgument;
    public bool IncludeTableValuedFunctions;
    public string ConfigurationClassName;
    public string contextInterface;
    public string setInitializer;
    public bool DbContextClassIsPartial;
    public bool SqlCe;
    public List<TableTemplateData> tables;
    public bool hasTables;
    public List<string> indexes;
    public bool hasIndexes;
    public List<StoredProcTemplateData> storedProcs;
    public bool hasStoredProcs;
    public List<string> tableValuedFunctionComplexTypes;
    public bool hasTableValuedFunctionComplexTypes;
    public List<string> AdditionalContextInterfaceItems;
    public bool addSaveChanges;
    public List<TableValuedFunctionsTemplateData> tableValuedFunctions;
    public bool hasTableValuedFunctions;
    public string ConnectionString;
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
    public string classModifier;
    public string contextName;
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
    public string DbContextClassModifiers;
    public string DbContextName;
    public string DbContextBaseClass;
    public string contextInterface;
    public bool DbContextClassIsPartial;
    public List<TableTemplateData> tables;
    public List<StoredProcTemplateData> storedProcs;
    public bool hasStoredProcs;
    public List<TableValuedFunctionsTemplateData> tableValuedFunctions;
    public bool hasTableValuedFunctions;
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
    public string DbContextClassModifiers;
    public bool DbContextClassIsPartial;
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
    public bool HasNoPrimaryKey;
    public string Name;
    public string NameHumanCaseWithSuffix;
    public string ClassModifier;
    public string ClassComment;
    public string ExtendedComments;
    public string ClassAttributes;
    public string BaseClasses;
    public string InsideClassBody;
    public List<string> Columns;
    public bool HasReverseNavigation;
    public List<PocoReverseNavigationPropertyModel> ReverseNavigationProperty;
    public bool HasForeignKey;
    public string ForeignKeyTitleComment;
    public List<PocoForeignKeyModel> ForeignKeys;
    public bool CreateConstructor;
    public List<PocoColumnsWithDefaultsModel> ColumnsWithDefaults;
    public List<string> ReverseNavigationCtor;
    public bool EntityClassesArePartial;
}

public class PocoReverseNavigationPropertyModel
{
    public bool ReverseNavHasComment;
    public string ReverseNavComment;
    public string[] AdditionalForeignKeysDataAnnotations;
    public string Definition;
}

public class PocoForeignKeyModel
{
    public bool HasFkComment;
    public string FkComment;
    public string[] AdditionalForeignKeysDataAnnotations;
    public string[] AdditionalDataAnnotations;
    public string Definition;
}

public class PocoColumnsWithDefaultsModel
{
    public string NameHumanCase;
    public string Default;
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
    public string Name;
    public string ConfigurationClassName;
    public string NameHumanCaseWithSuffix;
    public string Schema;
    public string PrimaryKeyNameHumanCase;
    public bool HasSchema;
    public string ClassModifier;
    public string ClassComment;
    public List<string> Columns;
    public bool HasReverseNavigation;
    public List<PocoReverseNavigationPropertyModel> ReverseNavigationProperty;
    public bool HasForeignKey;
    public List<string> ForeignKeys;
    public List<string> MappingConfiguration;
    public List<string> Indexes;
    public bool HasIndexes;
    public bool ConfigurationClassesArePartial;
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
    public string ResultClassModifiers;
    public string WriteStoredProcReturnModelName;
    public bool SingleModel;
    public List<string> SingleModelReturnColumns;
    public List<MultipleModelReturnColumns> MultipleModelReturnColumns;
}
```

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

## Mustache tips
* Don't forget to use `{{#newline}}` at the end of lines.
* Put `{{#if}}`, `{{/if}}`, etc at the start of a line, otherwise you end up with extra spaces in the generated code.