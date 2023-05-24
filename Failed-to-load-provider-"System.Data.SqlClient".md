### Upgrading to Visual Studio 17.6 breaks the generator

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