Filtering has changed from the old single Regex you got in version 2.
In Version 3, you have much more control, and this makes it simpler to use.

## Single database context generation
You now supply your filters via the `FilterSettings` static class. Your settings will then be passed to the `SingleDbContextFilter` to do the actual filtering.

You can override any of the boolean flags in your <database>.tt file with any of the following. Below are the defaults:
```c#
FilterSettings.IncludeViews                = true;
FilterSettings.IncludeSynonyms             = false;
FilterSettings.IncludeStoredProcedures     = true;
FilterSettings.IncludeTableValuedFunctions = false; // If true, for EF6 install the EntityFramework.CodeFirstStoreFunctions NuGet Package.
```

### Table filtering
To include all the customer tables, but not the customer billing tables
```c#
// This excludes all tables with 'billing' anywhere in the name
FilterSettings.TableFilters.Add(new RegexExcludeFilter(".*[Bb]illing.*"));

// This includes any remaining tables with names beginning with 'customer'
FilterSettings.TableFilters.Add(new RegexIncludeFilter("^[Cc]ustomer.*"));
```

Table/column renaming and other useful functions is done by editing the functions within the SingleDbContextFilter class.
