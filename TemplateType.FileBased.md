## Setup
Using `Settings.TemplateType = TemplateType.FileBased` means that you want to use your own custom templates for file generation. Therefore you need to specify the folder where those templates exist. 

If you are using the single context generation (`Settings.GenerateSingleDbContext = true`), you can do that via:
```c#
Settings.TemplateFolder = "c:\\path_to_your_templates"; // Specify your path here
```

If you are using the multi-context generation (`Settings.GenerateSingleDbContext = false`), you can do that via the multi-context settings in the database:
```sql
-- todo
```

