# Settings.GenerationLanguage and Settings.FileExtension

Two settings about the text the generator writes, and what the files are called.

| Setting | Type | Default |
|---------|------|---------|
| `Settings.GenerationLanguage` | `GenerationLanguage` enum | `GenerationLanguage.CSharp` |
| `Settings.FileExtension` | `string` | `".cs"` |

## Settings.GenerationLanguage

```csharp
public enum GenerationLanguage
{
    CSharp,
    Javascript
}
```

**C# is the only language that is fully supported.** `Javascript` swaps in a JavaScript type map and is **SQL
Server only** - every other database silently falls back to C#. It changes the property *types* only; the
templates still emit C# structure around them, so treat it as experimental.

## Settings.FileExtension

The extension on generated files. `".cs"` unless you have changed `GenerationLanguage`, in which case set it
to match.
