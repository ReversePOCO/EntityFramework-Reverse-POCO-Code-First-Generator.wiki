## Recommended settings for .Net Core 3
```c#
Settings.DatabaseType     = DatabaseType.SqlServer;
Settings.TemplateType     = TemplateType.EfCore3;
Settings.GeneratorType    = GeneratorType.EfCore;
Settings.UseMappingTables = false; // EFCore3 does not yet support mapping tables
Settings.FileManagerType  = FileManagerType.Custom;
```

## Recommended settings for .Net Core 2
```c#
Settings.DatabaseType     = DatabaseType.SqlServer;
Settings.TemplateType     = TemplateType.EfCore2;
Settings.GeneratorType    = GeneratorType.EfCore;
Settings.UseMappingTables = false; // EFCore2 will never support mapping tables
Settings.FileManagerType  = FileManagerType.Custom;
```

## Recommended settings for .Net Framework
```c#
Settings.DatabaseType     = DatabaseType.SqlServer;
Settings.TemplateType     = TemplateType.Ef6;
Settings.GeneratorType    = GeneratorType.Ef6;
Settings.UseMappingTables = true;
Settings.FileManagerType  = FileManagerType.VisualStudio;
```

## Settings.DatabaseType
You can specify the database type here, which can be one of:
```c#
public enum DatabaseType
{
    SqlServer,
    SqlCe,
    Plugin,     // See Settings.DatabaseReaderPlugin
    MySql,      // Not yet implemented
    PostgreSQL, // Not yet implemented
    Oracle      // Not yet implemented
}
```
It drives which database reader is created, and therefore what SQL is used to read the database schema information.

## Settings.TemplateType
You can specify the mustache template type to use here, which can be one of:
```c#
public enum TemplateType
{
    Ef6,
    EfCore2,
    EfCore3,
    FileBased
}
```
It drives which mustache template class is created, and therefore what mustache templates text is used to generate the code with. The `TemplateFactory.Create()` method is used to create the template.
```c#
public static class TemplateFactory
{
    public static Template Create()
    {
        switch (Settings.TemplateType)
        {
            case TemplateType.Ef6:
                return new TemplateEf6();

            case TemplateType.EfCore2:
            case TemplateType.EfCore3:
                return new TemplateEfCore();

            case TemplateType.FileBased:
                return new TemplateFileBased();

            default:
                throw new ArgumentOutOfRangeException();
        }
    }
}
```
You could modify the mustache strings in `TemplateEf6`, or `TemplateEfCore`, however these would be lost if you were to update the generator with a new version. You may be better off keeping your own mustache files in a folder within your project somewhere. In which case you can specify:
```c#
Settings.TemplateType = TemplateType.FileBased;
Settings.TemplateFolder = "c:\\path_to_your_templates";
```
Please read [Custom file based templates](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/wiki/Custom-file-based-templates) for more info.

## Settings.GeneratorType
You can specify the generator type here, which can be one of:
```c#
public enum GeneratorType
{
    Ef6,
    EfCore,
    Custom
}
```
It drives which generator class is created and goes hand in hand with which template is used as it is responsible for creating the data the template will use to generate the output code.
* If TemplateType = Ef6, please use `GeneratorType.Ef6`
* If TemplateType = EfCore2 or EfCore3, please use `GeneratorType.EfCore`
* If TemplateType = FileBased, match whatever your template is trying to create: `GeneratorType.Ef6`, `GeneratorType.EfCore`, or `GeneratorType.Custom`. For `GeneratorType.Custom`, you will have to edit the `GeneratorCustom` class and fill in your own code for setting up the columns entity and configuration. Take a look at `GeneratorEf6` and `GeneratorEfCore` to see what's been done for those.

## Settings.FileManagerType
You can specify the file manager type here, which can be one of:
```c#
public enum FileManagerType
{
    VisualStudio,
    Custom,
    Null
}
```
It drives which file manager is used to create the files.
* `FileManagerType.VisualStudio`. Use this for .NET 4.x projects. It will make use of the `EF6.Utility.CS.ttinclude` to add/remove files from the Visual Studio project.
* `FileManagerType.Custom`. Use this for .NET Core projects. It will write the files directly. Visual Studio will automatically detect new files and include them in the project.

    **Warning:** Files are not deleted if you alter the filter to remove files. You will have to delete the superfluous files manually.

    **Tip:** Before you alter the filters to exclude files, it is simpler to delete all the generated files before you save the `database.tt` file. That way you won't miss anything.
* `FileManagerType.Null`. This is used for testing, and won't generate any output.