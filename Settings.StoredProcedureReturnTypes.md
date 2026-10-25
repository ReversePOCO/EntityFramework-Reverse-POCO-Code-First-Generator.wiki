Four settings for when the generator cannot work out what a stored procedure returns, or works it out and you want something else.

| Setting | Type | Role |
|---------|------|------|
| `Settings.StoredProcedureReturnTypes` | `Dictionary<string, string>` | Return an entity you already have |
| `Settings.ReadStoredProcReturnObjectException` | `Action<Exception, StoredProcedure>` | Handle a discovery failure |
| `Settings.ReadStoredProcReturnObjectCompleted` | `Action<StoredProcedure>` | Adjust a model that was discovered |
| `Settings.MergeMultipleStoredProcModelsIfAllSame` | `bool` (default `true`) | Collapse identical result sets into one |

## How discovery works, and why it fails

On SQL Server the generator finds out what a procedure returns by **executing it** under `SET FMTONLY ON`.
That returns column metadata without running the statements, so nothing is written - but it is an old feature
with old edges, and it fails on procedures that build temp tables, use dynamic SQL, or branch.

When it fails you get a comment on every generated method for that procedure, an `int` return type, and code
that still compiles. These settings are the four ways to do better.

## Settings.StoredProcedureReturnTypes

The simplest fix. If the procedure returns rows that match an entity you already have, say so and no model is
generated at all:

```csharp
Settings.StoredProcedureReturnTypes.Add("SalesByYear", "SummaryOfSalesByYear");
```

The key can be either the generated method name or the raw database name, so both of these work for the same
procedure. The value is the type name, written verbatim.

It applies whether or not discovery worked. When discovery came back empty - a temp table, dynamic SQL, or any
procedure on MySQL, Oracle or SQLite - the method would return `int`; mapped, it returns `List<T>`, reads the
rows into `T`, and the *Unable to determine return model* comment goes. `T` can be a class you write yourself,
with a property for each column the procedure returns. Older versions ignored the mapping in exactly that case
(#709).

**EF Core.** When the type is one of your generated entities, its own configuration already maps it and the
context adds nothing for the procedure. Any other type - a class you wrote yourself - is registered in
`OnModelCreating` with `modelBuilder.Entity<T>().HasNoKey()`, because `Set<T>()` can only return a type that is
in the model. Older versions registered an entity as keyless too, and EF Core refuses to build that model: *The
entity type 'T' cannot be marked as keyless because it contains a key* (#754).

## Settings.ReadStoredProcReturnObjectException

Called when discovery throws. Declare the shape by hand:

```csharp
Settings.ReadStoredProcReturnObjectException = delegate(Exception ex, StoredProcedure sp)
{
    if (sp.NameHumanCase == "GetRecentOrders" &&
        ex.Message.StartsWith("Invalid object name", StringComparison.OrdinalIgnoreCase))
    {
        sp.ReturnModels.Add(new List<DataColumn>
        {
            new DataColumn("OrderId",   typeof(int))      { AllowDBNull = false, Unique = true },
            new DataColumn("OrderDate", typeof(DateTime)),
            new DataColumn("Total",     typeof(decimal))
        });

        sp.Error = null; // Suppress the "could not determine" comment
    }
};
```

The default implementation records `ex.Message` on `sp.Error`, which is what produces the comment. Set
`sp.Error = null` once you have supplied a shape.

## Settings.ReadStoredProcReturnObjectCompleted

Called after a **successful** discovery, for adjusting the result:

```csharp
Settings.ReadStoredProcReturnObjectCompleted = delegate(StoredProcedure sp)
{
    if (sp.ReturnModels.Any() && sp.NameHumanCase.Contains("Process"))
        sp.ReturnModels.First().Add(new DataColumn("RowProcessed", typeof(bool)) { AllowDBNull = false });
};
```

## Settings.MergeMultipleStoredProcModelsIfAllSame

Some procedures are reported as returning several result sets when they return one - a branch that ends in the
same `SELECT` on each path, typically. Left alone, that generates a wrapper class with `ResultSet1`,
`ResultSet2` and `ResultSet3` holding identical shapes.

With this `true` (the default), identical result sets are collapsed into one and you get a flat model. Turn it
off only if a procedure genuinely returns several result sets that happen to have the same columns and you
need them kept apart.

## Gotchas

**In v4 the exception is not the original one.** Discovery happens in the `efrpg` tool, in another process; the
tool returns the error *message* and the template reconstructs a plain `new Exception(message)`. So
`ex.Message` works exactly as before, and `ex is SqlException` or `ex.Number` no longer do. Carry a v3 rule
over and it silently stops matching.

**`sp.ReturnModels` is `List<List<DataColumn>>`** - a list of result sets, each a list of columns. Adding a
`DataColumn` to `ReturnModels` directly will not compile.

**Only SQL Server executes anything.** PostgreSQL reads set-returning function shapes from `pg_proc`; MySQL,
Oracle and SQLite produce no return models at all, so on those the whole discovery mechanism - and these two
callbacks - never fire. `StoredProcedureReturnTypes` still works everywhere.

**`EXECUTE` permission is required on SQL Server** for discovery to work at all. If you cannot get it, turn
stored procedures off entirely in [Filtering](Filtering) - which is also the single biggest speed-up on a
large database.

**Naming a type that clashes with an entity does not compile.** `StoredProcedureReturnTypes` is written
verbatim into the method signature, and the generator does not check the type exists.

## See also

* [Stored Procedure Return Model Errors](Stored-Procedure-Return-Model-Errors) - the full page, with more recipes
* [Settings.StoredProcedureReturnModelRename](Settings.StoredProcedureReturnModelRename) - naming a model that *was* discovered
* [Settings.UsePropertiesForStoredProcResultSets](Settings.UsePropertiesForStoredProcResultSets)
* [SQL Server](SQL-Server) - how `SET FMTONLY` discovery works
* [Settings Reference](Settings-Reference)
