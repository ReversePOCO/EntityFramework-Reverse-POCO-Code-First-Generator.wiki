This is activated if
```c#
Settings.TemplateType = TemplateType.FileBased;
```

You can provide a default template folder for your context by setting:
```c#
Settings.TemplateFolder = "C:\\path_to_templates";
```

If the path is relative to your project, you can use:
```c#
Settings.TemplateFolder = Path.Combine(Settings.Root, "Templates");
```

Settings.Root is set to the full path where your `<database.tt>` file exists.

### Multi-context
If you are using multi-context generation `Settings.GenerateSingleDbContext = false;`, then please
[read this.](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/wiki/Generating-multiple-database-contexts-in-a-single-go#custom-file-based-templates)
It gives information on being able to override your default `Settings.TemplateFolder` path for certain contexts.