If you see this error, open `C:\Program Files\Microsoft Visual Studio\2022\Professional\Common7\IDE\Extensions\Microsoft\Entity Framework Tools\Templates\Includes\EF6.Utility.CS.ttinclude`

Update the following code (approx line 1920) of `DynamicTextTransformation` and change:

```cs
_generationEnvironment = type.GetProperty("GenerationEnvironment", BindingFlags.Instance | BindingFlags.NonPublic);
```

to

```cs
_generationEnvironment = type.GetProperty("GenerationEnvironment");
```

Failing that, open `c:\Windows\Microsoft.NET\Framework64\v4.0.30319\Config\machine.config`. It should contain an entry for "system.data.sqlclient".
Open the Visual Studio Installer and try a repair.