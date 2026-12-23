Declares relationships the database does not - between a view and a table, across schemas, or where the constraint was never created.

|  |  |
|--|--|
| **Type** | `Action<IDbContextFilter, Generator, List<ForeignKey>, Tables>` |
| **Default** | Adds nothing |
| **Applies to** | EF 6 and EF Core |
| **Databases** | All |
| **In `Database.tt`?** | Yes, with commented-out examples |

## What it does

The generator reads foreign keys from the database. Anything not declared there does not exist as far as it is
concerned - and there are three common reasons a real relationship is not declared:

* **Views have no foreign keys.** A view joining onto a table is a relationship you can see and the database
  cannot.
* **The constraint was never created.** Plenty of production schemas rely on convention rather than
  constraints, for performance or for history.
* **It crosses a boundary the database will not span** - a linked server, or two databases.

This callback lets you add them by hand. `gen.AddRelationship` does the work:

```csharp
Settings.AddExtraForeignKeys = delegate(IDbContextFilter filter, Generator gen, List<ForeignKey> foreignKeys, Tables tablesAndViews)
{
    // Orders -> Invoices view, on OrderID
    gen.AddRelationship(filter, foreignKeys, tablesAndViews,
        "orders_to_invoices",
        Settings.DefaultSchema, "Orders",   "OrderID",   // principal: schema, table, column
        "dbo",                  "Invoices", "OrderID",   // dependent:  schema, table, column
        null, null, true);                               // parentName, childName, isUnique
};
```

There is an overload taking `string[]` for both column arguments, for a composite key:

```csharp
gen.AddRelationship(filter, foreignKeys, tablesAndViews,
    "orderDetails_to_invoices",
    Settings.DefaultSchema, "Order Details", new[] { "OrderID", "ProductID" },
    "dbo",                  "Invoices",      new[] { "OrderID", "ProductID" },
    null, null, true);
```

## The two name arguments

`parentName` and `childName` set the navigation property names directly, and they **win over**
[`Settings.ForeignKeyName`](Settings.ForeignKeyName) - that callback is never consulted for a relationship
added here. Pass `null` for both to get the usual naming.

```csharp
gen.AddRelationship(filter, foreignKeys, tablesAndViews,
    "orders_to_ordersQry",
    Settings.DefaultSchema, "Orders",     "OrderID",
    "dbo",                  "Orders Qry", "OrderID",
    "ParentFkName", "ChildFkName", true);
```

## When to use it

**Views you want to navigate to.** This and [`Settings.ViewProcessing`](Settings.ViewProcessing) go together:
one gives the view a key, the other connects it to the rest of the model.

**A legacy schema with no declared constraints**, where you know the relationships and want EF to know them
too.

**Do not use it to paper over a missing constraint you could add.** If the relationship is real and the
database could enforce it, adding the constraint fixes this for everyone rather than for your `.tt` only.

## Gotchas

**Both ends must exist and be generated.** Filter one of them out and the relationship refers to a table that
is not there. The callback runs after filtering, so the table you name may already be gone.

**Schema and table names are database names**, before renaming - `"Order Details"`, space included.

**EF will not enforce it, and neither will the database.** You have told EF a relationship exists. If the data
does not honour it, you get orphaned references at run time and no error at generation time.

**`isUnique` chooses one-to-one over one-to-many** for a relationship on more than one column. Getting it wrong
gives you a collection where you wanted a reference, or the reverse. A single-column relationship ignores it and
is worked out from the child column instead: one-to-one only when that column is its table's primary key or has a
unique constraint of its own.

A foreign key read from the database is decided the same way, by the child. Several columns are one-to-one only
when they are exactly the child's primary key or one of its unique indexes; that the key they reference is unique
says nothing, because every key is. A filtered (partial) unique index does not count: it is unique only over the
rows its filter keeps.

**On EF 6 only a shared primary key is one-to-one**, because EF 6 maps a one-to-one by joining the two primary keys.
A foreign key on any other unique column gives the parent a collection that never holds more than one row. In
v4.0.56 and earlier it was generated as one-to-one, and loading it could return the wrong row.

**The `Generator` parameter is the live generator**, and `AddRelationship` is the supported way to use it.
Reaching further into it is not, and the internals change between versions.

## See also

* [Settings.ViewProcessing](Settings.ViewProcessing) - giving the view a key, which it needs first
* [Settings.ForeignKeyName](Settings.ForeignKeyName) - naming relationships the database *did* declare
* [Settings.ForeignKeyFilterFunc](Settings.ForeignKeyFilterFunc) - removing them
* [Settings Callbacks](Settings-Callbacks) | [Settings Reference](Settings-Reference)
