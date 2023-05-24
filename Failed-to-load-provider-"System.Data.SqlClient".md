### Upgrading to Visual Studio 17.6 breaks the generator for `FileManagerType.VisualStudio` (.NET 4.x framework projects)

If you are experiencing this issue, please upvote this [Microsoft ticket](https://developercommunity.visualstudio.com/t/TextTransformationGenerationEnvironment/10369514)

#### Quick fix
If you are generating the files into a single .cs file (`Settings.GenerateSeparateFiles = false`) or your project .csproj is the newer SDK style, you can set `Settings.FileManagerType = FileManagerType.EfCore;` This bypasses the `EF6.Utility.CS.ttinclude` file management.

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

### Details of the issue
The `Microsoft.VisualStudio.TextTemplating.dll` build supplied with Visual Studio 17.6.0 (in <Program Files>\Microsoft Visual Studio\2022\Community\Common7\IDE\PublicAssemblies) changes the visibility of the `TextTransformation.GenerationEnvironment `property from “protected” to “public”. This breaks the DynamicTextTransformation class in both EF6.Utility.CS.ttinclude and EF6.Utility.VB.ttinclude (both in <Program Files>\Microsoft Visual Studio\2022\Community\Common7\IDE\Extensions\Microsoft\Entity Framework Tools\Templates\Includes).

The DynamicTextTransformation class attempts to access `TextTransformation.GenerationEnvironment` using reflection with the “Instance” and “NonPublic” binding flags. This fails now that TextTransformation.GenerationEnvironment is public, and DynamicTextTransformation throws a NullReferenceException error.