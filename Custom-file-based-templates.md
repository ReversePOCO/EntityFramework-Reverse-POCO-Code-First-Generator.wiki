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