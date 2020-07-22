This page applies to v3 only.
Filtering has changed from the old single Regex you got in version 2.
In Version 3, you have much more control, and this makes it simpler to use.

## Multi context generation
This does not use FilterSettings at all. Instead filters are read from a set of database tables which are [documented here](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/wiki/Generating-multiple-database-contexts-in-a-single-go). 

For multi-context filtering (Settings.GenerateSingleDbContext = false), please stop reading this page and go here instead: [Generating multiple database contexts in a single go](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/wiki/Generating-multiple-database-contexts-in-a-single-go)

## Single context generation
Gone are the days of a single do-it-all regex, you can now split them up into many smaller Regex's.
You can have as many as you like, and mix and match them.

You now supply your filters via the `FilterSettings` static class. Your settings will then be passed to the `SingleDbContextFilter` to do the actual filtering.

You can override any of the boolean flags in your <database>.tt file with any of the following. Below are the defaults:
```c#
FilterSettings.IncludeViews                = true;
FilterSettings.IncludeSynonyms             = false;
FilterSettings.IncludeStoredProcedures     = true;
FilterSettings.IncludeTableValuedFunctions = false; // If true, for EF6 install the EntityFramework.CodeFirstStoreFunctions NuGet Package.
```

### Schema filtering
To include only the schemas 'dbo' and 'events'
```c#
FilterSettings.SchemaFilters.Add(new RegexIncludeFilter("^dbo$|^events$"));
```
You can also edit the `SchemaFilter.IsExcluded()` and `HasNameFilter.IsExcluded()` functions to filter using a function instead of a regex.

### Table filtering
To include all the customer tables, but not the customer billing tables
```c#
// This excludes all tables with 'billing' anywhere in the name
FilterSettings.TableFilters.Add(new RegexExcludeFilter(".*[Bb]illing.*"));

// This includes any remaining tables with names beginning with 'customer'
FilterSettings.TableFilters.Add(new RegexIncludeFilter("^[Cc]ustomer.*"));

// To exclude all tables that contain '_FR_' or begin with 'data_'
FilterSettings.TableFilters.Add(new RegexExcludeFilter("(.*_FR_.*)|(^data_.*)"));

// To pass in your own custom Regex
FilterSettings.TableFilters.Add(new RegexIncludeFilter(new Regex("^tableName1$|^tableName2$", RegexOptions.IgnoreCase, TimeSpan.FromMilliseconds(200))));
```

You can also edit the `TableFilter.IsExcluded()` and `HasNameFilter.IsExcluded()` functions to filter using a function instead of a regex.

### Columns filtering
To exclude any columns that begin with 'FK_'
```c#
FilterSettings.ColumnFilters.Add(new RegexExcludeFilter("^FK_.*$"));
```

You can also edit the `ColumnFilter.IsExcluded()` and `HasNameFilter.IsExcluded()` functions to filter using a function instead of a regex.

### Stored procedure filtering
To include the only the stored procedures that begin with 'Order'
```c#
FilterSettings.StoredProcedureFilters.Add(new RegexIncludeFilter("^Order.*$"));
```

You can also edit the `StoredProcedureFilter.IsExcluded()` and `HasNameFilter.IsExcluded()` functions to filter using a function instead of a regex.

### Other customisations
Table/column/etc renaming and other useful customisations are done by editing the callback functions within your `<database>.tt` file.

### Using your own functions to filter
Create a new file called `Filters.ttinclude`. In that file we are going to add an example table filter to filter out any tables with 'order' in the name. Add the following code to that file (don't miss out the + on line 1):
```c#
<#+
public class MyTableFilter : IFilterType<Table>
{
    public bool IsExcluded(Table t)
    {
        return t.DbName.ToLowerInvariant().Contains("order");
    }
}
#>
```

In your `<database>.tt` settings file, add line 2 so the the top of your file looks like:
```c#
<#@ include file="EF.Reverse.POCO.v3.ttinclude" #>
<#@ include file="Filters.ttinclude" #>
```

In your `<database>.tt` settings file, add a line below `FilterSettings.AddDefaults();`
```c#
    FilterSettings.TableFilters.Add(new MyTableFilter());
```

Save your `<database>.tt` settings file.