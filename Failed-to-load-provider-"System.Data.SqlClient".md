### Upgrading to Visual Studio 17.6 breaks the generator for `FileManagerType.VisualStudio`

#### Quick fix
If you are generating the files into a single .cs file (`Settings.GenerateSeparateFiles = false`) or your project .csproj is an SDK style, you can set `Settings.FileManagerType = FileManagerType.EfCore;` This bypasses the `EF6.Utility.CS.ttinclude` file management.

#### Permanent fix
Start Notepad in administrator mode, and open the file (substituting **Community** for **Professional** or **Enterprise** depending on your version):
`C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\Extensions\Microsoft\Entity Framework Tools\Templates\Includes\EF6.Utility.CS.ttinclude`

Update the following code in `DynamicTextTransformation` (approx line 1920) and change:

```cs
_generationEnvironment = type.GetProperty("GenerationEnvironment", BindingFlags.Instance | BindingFlags.NonPublic);
```

to

```cs
_generationEnvironment = type.GetProperty("GenerationEnvironment", BindingFlags.Instance | BindingFlags.NonPublic | BindingFlags.Public);
```

Save the `EF6.Utility.CS.ttinclude` file.