# Upgrading from v2 to v3

## File Changes

| Version | Files |
|---------|-------|
| v2 | `<Database>.tt`, `EF.Reverse.POCO.ttinclude`, `EF.Reverse.POCO.Core.ttinclude` |
| v3 | `<Database>.tt`, `EF.Reverse.POCO.v3.ttinclude` |

The `v3` suffix in the filename means v2 and v3 files coexist safely in the same project during migration.

## Migration Steps

1. **Delete** the old v2 files: `EF.Reverse.POCO.ttinclude` and `EF.Reverse.POCO.Core.ttinclude`.

2. **Add** a new v3 generator in the same folder (right-click → Add New Item → search "reverse poco"). Give it a temporary name, e.g., `Hello1.tt`.

3. **Compare** your customized v2 `Hello.tt` against the [vanilla v2 template](https://reversepocostorage.blob.core.windows.net/public-file-share/VanillaV2.tt) using a file diff tool to identify your changes.

4. **Apply** your changes to the v3 file:

   | v2 Setting | v3 Equivalent |
   |---|---|
   | `Settings.ConnectionStringName = "Hello"` | Same — `Settings.ConnectionStringName = "Hello"` |
   | `Settings.ConnectionString` was optional | **Mandatory in v3** — must be explicitly set |
   | `Settings.TableFilterInclude = new Regex(".*[Bb]illing.*")` | `FilterSettings.TableFilters.Add(new RegexIncludeFilter(".*[Bb]illing.*"))` |
   | `Settings.TableFilterExclude = new Regex(".*[Bb]illing.*")` | `FilterSettings.TableFilters.Add(new RegexExcludeFilter(".*[Bb]illing.*"))` |
   | `Settings.SchemaFilterInclude = new Regex("^dbo$")` | `FilterSettings.SchemaFilters.Add(new RegexIncludeFilter("^dbo$"))` |

5. **Delete** `Hello1.tt` (the temporary file).

6. **Save** your updated `Database.tt` to trigger generation.

## Key v3 Changes

- **`Settings.ConnectionString` is mandatory.** In v2 it was optional (defaulted to the EF connection string). In v3, you must set it explicitly.

- **Filtering has changed.** The old single-regex approach (`Settings.TableFilterInclude`) is replaced by a chainable filter list. You can add as many filters as you want, and mix include and exclude filters. See [Filtering](Filtering).

- **`TemplateType` and `GeneratorType`** are new settings that control which EF version is targeted. Set them explicitly.

- **`FileManagerType`** is a new setting. Use `FileManagerType.EfCore` for .NET Core projects and `FileManagerType.VisualStudio` for .NET Framework projects.
