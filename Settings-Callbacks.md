The generator exposes a rich set of callbacks (delegates) that let you hook into the generation pipeline. Set them in `Database.tt` to customize the generated output.

> **Most callbacks now have a page of their own**, with the generated code before and after:
> [TableRename](Settings.TableRename) | [UpdateTable](Settings.UpdateTable) | [UpdateColumn](Settings.UpdateColumn) |
> [ViewProcessing](Settings.ViewProcessing) | [WriteInsideClassBody](Settings.WriteInsideClassBody) |
> [ForeignKeyName](Settings.ForeignKeyName) | [ForeignKeyFilterFunc](Settings.ForeignKeyFilterFunc) |
> [ForeignKeyAnnotationsProcessing](Settings.ForeignKeyAnnotationsProcessing) |
> [AddExtraForeignKeys](Settings.AddExtraForeignKeys) | [MappingTableRename](Settings.MappingTableRename) |
> [StoredProcedureRename](Settings.StoredProcedureRename) |
> [StoredProcedureReturnModelRename](Settings.StoredProcedureReturnModelRename) |
> [StoredProcedureReturnTypes and the return model callbacks](Settings.StoredProcedureReturnTypes) |
> [the enum callbacks](Settings.Enumerations) | [AddJsonColumnMappings](Settings.AddJsonColumnMappings) |
> [AddOwnedEntityMappings](Settings.AddOwnedEntityMappings) | [ColumnIdentity](Settings.ColumnIdentity)
>
> This page keeps the overview of how they fit together. [Settings A-Z](Settings-Reference) is the full index.

---

## Table Callbacks

### Settings.TableRename
**Signature:** `Func<string, string, bool, string>`
**Parameters:** `(name, schema, isView)`

Renames tables before any other processing. Use this to strip prefixes, replace special characters, etc.

```csharp
Settings.TableRename = delegate(string name, string schema, bool isView)
{
    // Strip 'tbl' prefix
    if (name.StartsWith("tbl"))
        name = name.Remove(0, 3);

    // Strip a country suffix
    name = name.Replace("_AB", "");

    // Append "View" suffix to all views
    if (isView)
        name = name + "View";

    return name;
};
```

> **Note:** When using pluralisation, rename to the plural form. For example, if `new CustomPluralizationEntry("Tree", "Trees")` is defined, rename the table to `"Trees"` (plural), not `"Tree"`.

---

### Settings.UpdateTable
**Signature:** `Action<Table>`

Called for each table/view after schema reading, just before `UpdateColumn`. Use this to modify table metadata such as base classes, attributes, or comments.

```csharp
Settings.UpdateTable = delegate(Table table)
{
    // Add a comment to a specific table
    if (table.NameHumanCase.Equals("Orders", StringComparison.InvariantCultureIgnoreCase))
        table.AdditionalComment = "Core order table";

    // Assign a base class based on column presence
    var auditColumns = new List<string> { "createdby", "createdon", "modifiedby", "modifiedon" };
    if (table.Columns.Any(x => auditColumns.Contains(x.NameHumanCase.ToLower())))
        table.BaseClasses = " : IAuditEntity";

    // Add attributes to the class
    table.Attributes.Add("[Serializable]");
};
```

**Useful `Table` properties:**

| Property | Type | Description |
|---|---|---|
| `NameHumanCase` | `string` | The C# class name (after PascalCase conversion) |
| `DbName` | `string` | The original database table name |
| `BaseClasses` | `string` | Base class declaration (e.g., `" : MyBase"`) |
| `Attributes` | `List<string>` | Class-level attributes to add |
| `AdditionalComment` | `string` | Extra comment added to the class |
| `Columns` | collection | All columns in this table |
| `HasPrimaryKey` | `bool` | Whether the table has a primary key |
| `RemoveTable` | `bool` | Set `true` to exclude from generation entirely |

---

### Settings.ViewProcessing
**Signature:** `Action<Table>`

Called for each database view. SQL Server views do not have declared primary keys; use this callback to identify which columns form the primary key. Without this, all non-null columns are treated as primary key columns.

```csharp
Settings.ViewProcessing = delegate(Table view)
{
    switch (view.DbName)
    {
        case "OrdersSummary":
            view.Columns.Single(col => col.DbName == "OrderID").IsPrimaryKey = true;
            break;

        case "OrderDetails":
            // Composite primary key
            foreach (var col in view.Columns.Where(c => c.DbName == "OrderID" || c.DbName == "ProductID"))
                col.IsPrimaryKey = true;
            break;
    }
};
```

---

## Column Callbacks

### Settings.UpdateColumn
**Full page:** [Settings.UpdateColumn](Settings.UpdateColumn)
**Signature:** `Action<Column, Table, List<EnumDefinition>, List<JsonColumnMapping>>`

Called for each column. Use this to rename columns, add attributes, change property types, hide columns, mark partial properties, etc.

```csharp
Settings.UpdateColumn = delegate(Column column, Table table, List<EnumDefinition> enumDefinitions, List<JsonColumnMapping> jsonColumnMappings)
{
    // Rename primary key to "Id"
    if (column.IsPrimaryKey && column.NameHumanCase.Equals(table.NameHumanCase + "Id", StringComparison.InvariantCultureIgnoreCase))
        column.NameHumanCase = "Id";

    // Mark a column as a concurrency token
    if (table.NameHumanCase == "Orders" && column.NameHumanCase == "RowVersion")
        column.IsConcurrencyToken = true;

    // Hide a column (no code generated)
    if (column.ExtendedProperty == "HIDE")
        column.Hidden = true;

    // Exclude a column that exists in a base class
    if (column.NameHumanCase.ToLower() == "createdby")
        column.ExistsInBaseClass = true;

    // Add a custom attribute
    if (column.IsPrimaryKey)
        column.Attributes.Add("[SomeCustomPkAttribute]");

    // Apply override access modifier
    if (column.NameHumanCase == "Id")
        column.OverrideModifier = true; // → public override long Id { get; set; }

    // Make a property partial (C# 13+)
    if (table.NameHumanCase == "Product" && column.NameHumanCase == "Sku")
        column.IsPartial = true;

    // Apply built-in helpers
    Settings.ApplyJsonPropertyNameAttribute(column);
    Settings.ApplyJsonColumnMappings(column, table, jsonColumnMappings);
    Settings.ApplyDataAnnotations(column);
    Settings.ApplyEnumTypeReplacement(column, table, enumDefinitions);
};
```

**Useful `Column` properties:**

| Property | Type | Description |
|---|---|---|
| `NameHumanCase` | `string` | C# property name |
| `DbName` | `string` | Original database column name |
| `PropertyType` | `string` | C# property type (e.g., `"int"`, `"string"`) |
| `SqlPropertyType` | `string` | SQL data type (e.g., `"nvarchar"`, `"json"`) |
| `IsPrimaryKey` | `bool` | Is a primary key column |
| `IsNullable` | `bool` | Is nullable |
| `IsComputed` | `bool` | Is a computed column |
| `IsRowVersion` | `bool` | Is a row version / timestamp column |
| `IsConcurrencyToken` | `bool` | Mark as concurrency token |
| `Hidden` | `bool` | If `true`, no code is generated for this column |
| `ExistsInBaseClass` | `bool` | If `true`, property is skipped (inherited) |
| `OverrideModifier` | `bool` | If `true`, uses `override` modifier |
| `IsPartial` | `bool` | If `true`, generates `partial` property (C# 13+) |
| `Attributes` | `List<string>` | Attributes to add to this property |
| `ExtendedProperty` | `string` | SQL Server extended property value |
| `ExtendedProperties` | `Dictionary<string,string>` | All extended properties by name |

---

### Settings.AddEnumDefinitions
**Signature:** `Action<List<EnumDefinition>>`

Called during setup to add column-to-enum type mappings. This replaces the property type of specific columns with a custom enum type. Since v4.0.50 the same definitions also type stored procedure and table-valued function return columns: a `"*"` entry matches any integral return column of that name, and putting a routine's name in `Table` scopes an entry to that routine. See [Settings.Enumerations](Settings.Enumerations) for the matching rules.

```csharp
Settings.AddEnumDefinitions = delegate(List<EnumDefinition> enumDefinitions)
{
    // Replace OrderHeader.OrderStatus (byte) with an OrderStatusType enum
    enumDefinitions.Add(new EnumDefinition
    {
        Schema   = Settings.DefaultSchema,
        Table    = "OrderHeader",
        Column   = "OrderStatus",
        EnumType = "OrderStatusType"
    });

    // Replace any table's "Priority" column with PriorityLevel enum,
    // and any stored procedure or function return column called "Priority"
    enumDefinitions.Add(new EnumDefinition
    {
        Schema   = Settings.DefaultSchema,
        Table    = "*",          // Wildcard - applies to all tables and routines
        Column   = "Priority",
        EnumType = "PriorityLevel"
    });

    // Only the GetOrdersByStatus procedure's OrderStatus return column
    enumDefinitions.Add(new EnumDefinition
    {
        Schema   = Settings.DefaultSchema,
        Table    = "GetOrdersByStatus",
        Column   = "OrderStatus",
        EnumType = "OrderStatusType"
    });
};
```

---

## Enum Callbacks

### Settings.AddEnum
**Signature:** `Action<Table>`

Called for each table during reverse engineering. Use it to programmatically decide which tables should become enumerations rather than POCOs. Requires `ElementsToGenerate` to include both `Elements.Poco` and `Elements.Enum`.

```csharp
Settings.AddEnum = delegate (Table table)
{
    if (table.HasPrimaryKey &&
        table.PrimaryKeys.Count() == 1 &&
        table.Columns.Any(x => x.PropertyType == "string") &&
        table.NameHumanCase.EndsWith("Enum", StringComparison.InvariantCultureIgnoreCase))
    {
        Settings.Enumerations.Add(new EnumerationSettings
        {
            Name       = table.NameHumanCase.Replace("Enum", "") + "Enum",
            Table      = table.Schema.DbName + "." + table.DbName,
            NameField  = table.Columns.First(x => x.PropertyType == "string").DbName,
            ValueField = table.PrimaryKeys.Single().DbName
        });

        table.RemoveTable = true; // Don't also generate a POCO for this table
    }
};
```

---

### Settings.UpdateEnum
**Signature:** `Action<Enumeration>`

Called for each enumeration before it is rendered. Use it to add attributes to the enum declaration.

```csharp
Settings.UpdateEnum = delegate (Enumeration enumeration)
{
    enumeration.EnumAttributes.Add("[DataContract]");
};
```

---

### Settings.UpdateEnumMember
**Signature:** `Action<EnumerationMember>`

Called for each enum member before it is rendered.

```csharp
Settings.UpdateEnumMember = delegate (EnumerationMember enumerationMember)
{
    enumerationMember.Attributes.Add("[EnumMember]");

    // Access all raw column values for this row
    if (enumerationMember.AllValues.ContainsKey("SomeColumnName"))
        enumerationMember.Attributes.Add($"[SomeAttribute(\"{enumerationMember.AllValues["SomeColumnName"]}\")]");
};
```

---

## POCO Class Body Callback

### Settings.WriteInsideClassBody
**Signature:** `Func<Table, string>`

Returns a string that is inserted inside each generated POCO class body. Use for boilerplate code like `INotifyPropertyChanged` event declarations.

```csharp
Settings.WriteInsideClassBody = delegate(Table t)
{
    // Add INotifyPropertyChanged boilerplate
    return
        "    public event PropertyChangedEventHandler PropertyChanged;" + Environment.NewLine +
        "    protected virtual void OnPropertyChanged([CallerMemberName] string name = null)" + Environment.NewLine +
        "    {" + Environment.NewLine +
        "        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));" + Environment.NewLine +
        "    }" + Environment.NewLine;
};
```

---

## Foreign Key Callbacks

### Settings.ForeignKeyName
**Signature:** `Func<string, ForeignKey, string, Relationship, short, string>`
**Parameters:** `(tableName, foreignKey, foreignKeyName, relationship, attempt)`

Controls how navigation property names are derived from foreign keys. It is called repeatedly for one foreign
key until the name it returns is unique within the table: attempts 1 to 4 are single tries, attempt 5 is
retried with an increasing numeric suffix appended, and attempt 6 is the give-up call whose answer is used
whatever it is. The `attempt` numbers are part of the public contract and are never renumbered, so you can
branch on them safely.

```csharp
Settings.ForeignKeyName = delegate(string tableName, ForeignKey foreignKey, string foreignKeyName, Relationship relationship, short attempt)
{
    // Custom rule: rename based on constraint name pattern
    // FK_TableName_ParentNavName_ChildNavName
    if (foreignKey.ConstraintName.StartsWith("FK_") && foreignKey.ConstraintName.Count(x => x == '_') == 3)
    {
        var parts = foreignKey.ConstraintName.Split('_');
        if (parts[1] == foreignKey.FkTableName)
        {
            if (relationship == Relationship.OneToMany) return parts[3];
            if (relationship == Relationship.ManyToOne) return parts[2];
        }
    }

    // Specific rename
    if (tableName == "Employee" && foreignKey.FkColumn == "ReportsTo")
        return "Manager";

    // Default: return the table name
    return tableName;
};
```

---

### Settings.ForeignKeyFilterFunc
**Signature:** `Func<ForeignKey, ForeignKey>`

Called for each foreign key. Return `null` to exclude the foreign key entirely, or modify properties (e.g., set `IncludeReverseNavigation = false`).

```csharp
Settings.ForeignKeyFilterFunc = delegate(ForeignKey fk)
{
    // Exclude all FKs pointing to the "AuditLog" table
    if (fk.PkTableName == "AuditLog")
        return null;

    // Don't generate reverse navigation for lookup tables
    if (fk.PkTableName.EndsWith("Type") || fk.PkTableName.EndsWith("Status"))
        fk.IncludeReverseNavigation = false;

    // Make FK navigation properties internal
    if (fk.PkTableName == "SensitiveData")
        fk.AccessModifier = "internal";

    return fk;
};
```

---

### Settings.ForeignKeyAnnotationsProcessing
**Signature:** `Func<Table, Table, string, string, string[]>`
**Parameters:** `(fkTable, pkTable, propName, fkPropName)`

Returns an array of attribute strings to add to a navigation property. Return `null` for no attributes.

```csharp
Settings.ForeignKeyAnnotationsProcessing = delegate(Table fkTable, Table pkTable, string propName, string fkPropName)
{
    // Suppress serialization of all navigation properties except User
    if (pkTable.NameHumanCase.Equals("User") && propName.Equals("User"))
        return null;  // No attribute — serialize this one

    return new[] { "System.Runtime.Serialization.IgnoreDataMember" };
};
```

---

### Settings.MappingTableRename
**Signature:** `Func<string, string, string, string>`
**Parameters:** `(mappingTable, tableName, entityName)`

Renames navigation properties generated from many-to-many mapping tables. Useful when two mapping tables link the same pair of tables.

```csharp
Settings.MappingTableRename = delegate(string mappingTable, string tableName, string entityName)
{
    if (mappingTable == "UserRequiredSkills" && tableName == "User")
        return "RequiredSkills";

    if (mappingTable == "UserOptionalSkills" && tableName == "User")
        return "OptionalSkills";

    return entityName; // Default: use the entity name
};
```

---

## Stored Procedure Callbacks

### Settings.StoredProcedureRename
**Signature:** `Func<StoredProcedure, string>`

Renames stored procedures/TVFs. Use to strip prefixes like `sp_` or `usp_`.

```csharp
Settings.StoredProcedureRename = delegate(StoredProcedure sp)
{
    if (sp.NameHumanCase.StartsWith("Sp"))
        return sp.NameHumanCase.Substring(2); // Strip "Sp" prefix

    return sp.NameHumanCase;
};
```

---

### Settings.StoredProcedureReturnModelRename
**Signature:** `Func<string, StoredProcedure, string>`
**Parameters:** `(defaultName, sp)`

Renames the auto-generated return model class for a stored procedure or TVF. The default name is `{ProcName}ReturnModel`.

```csharp
Settings.StoredProcedureReturnModelRename = delegate(string name, StoredProcedure sp)
{
    if (sp.IsTableValuedFunction && sp.NameHumanCase.Equals("GetCustomerOrders"))
        return "CustomerOrder";

    if (sp.NameHumanCase.Equals("SalesByYear"))
        return "SalesSet";

    return name; // Default
};
```

---

### Settings.ReadStoredProcReturnObjectException
**Signature:** `Action<Exception, StoredProcedure>`

Called when an exception occurs while reading the stored procedure return model. Typically happens when the stored proc contains temp tables. Use this to manually specify the return model.

```csharp
Settings.ReadStoredProcReturnObjectException = delegate (Exception ex, StoredProcedure sp)
{
    if (sp.NameHumanCase.Equals("GetOrdersWithTempTable") &&
        ex.Message.StartsWith("Invalid object name", StringComparison.OrdinalIgnoreCase))
    {
        sp.ReturnModels.Add(new List<DataColumn>
        {
            new DataColumn("OrderId",   typeof(int))    { AllowDBNull = false, Unique = true },
            new DataColumn("OrderDate", typeof(DateTime)),
            new DataColumn("Total",     typeof(decimal))
        });
    }
};
```

---

### Settings.ReadStoredProcReturnObjectCompleted
**Signature:** `Action<StoredProcedure>`

Called after the stored procedure return model has been successfully read. Use to add or modify columns in the return model.

```csharp
Settings.ReadStoredProcReturnObjectCompleted = delegate (StoredProcedure sp)
{
    // Add a processing status column to all "Process" stored procedures
    if (sp.ReturnModels.Any() && sp.NameHumanCase.Contains("Process"))
    {
        sp.ReturnModels.First().Add(
            new DataColumn("RowProcessed", typeof(bool)) { AllowDBNull = false }
        );
    }
};
```

---

## Extra Foreign Keys

### Settings.AddExtraForeignKeys
**Signature:** `Action<IDbContextFilter, Generator, List<ForeignKey>, Tables>`

Adds custom foreign key relationships that are not defined in the database. Useful for adding relationships between tables and views, or across schemas.

```csharp
Settings.AddExtraForeignKeys = delegate(IDbContextFilter filter, Generator gen, List<ForeignKey> foreignKeys, Tables tablesAndViews)
{
    // One-to-many: Orders table → Invoices view (via OrderID)
    gen.AddRelationship(filter, foreignKeys, tablesAndViews,
        "orders_to_invoices",
        Settings.DefaultSchema, "Orders",  "OrderID",
        "dbo",                  "Invoices", "OrderID",
        null, null, true);

    // Composite key: OrderDetails → Invoices (via OrderID + ProductID)
    gen.AddRelationship(filter, foreignKeys, tablesAndViews,
        "orderDetails_to_invoices",
        Settings.DefaultSchema, "Order Details", new[] { "OrderID", "ProductID" },
        "dbo",                  "Invoices",       new[] { "OrderID", "ProductID" },
        null, null, true);
};
```

---

## JSON Column Mappings

### Settings.AddJsonColumnMappings
**Signature:** `Action<List<JsonColumnMapping>>`

Maps JSON database columns to specific C# classes instead of `string`. See [JSON column support](JSON-column-support) for full details.

```csharp
Settings.AddJsonColumnMappings = delegate (List<JsonColumnMapping> jsonColumnMappings)
{
    jsonColumnMappings.Add(new JsonColumnMapping
    {
        Schema    = "dbo",
        Table     = "Orders",
        Column    = "ShippingAddress",
        PropertyType        = "Address",
        AdditionalNamespace = "MyApp.Models"
    });

    // Wildcard — map all "Metadata" columns across all tables
    jsonColumnMappings.Add(new JsonColumnMapping
    {
        Schema       = "*",
        Table        = "*",
        Column       = "Metadata",
        PropertyType = "Dictionary<string, object>"
    });
};
```

---

## Column Identity

### Settings.ColumnIdentity
**Signature:** `Func<Column, string>`

Returns the fluent call appended after `.ValueGeneratedOnAdd()` for an identity column. The default
implementation is doing more than it looks, so **replace it rather than overwrite it**:

* On EF 6 and anything below EF Core 8 it returns `.UseSqlServerIdentityColumn()`.
* On **MySQL it returns an empty string**. `UseIdentityColumn()` is a provider extension method, and Pomelo
  spells its equivalent `UseMySqlIdentityColumn`, so emitting `UseIdentityColumn()` for MySQL produces code
  that does not compile. `ValueGeneratedOnAdd()` has already been written by that point and is all Pomelo
  needs for `AUTO_INCREMENT`.
* It matches the column's table against [`Settings.HiLoSequences`](Settings-Reference) and returns
  `.UseHiLo(...)` when one applies.
* Only then does it fall through to `.UseIdentityColumn()`.

If you only need one extra rule, add it and delegate the rest back:

```csharp
Settings.ColumnIdentity = delegate (Column c)
{
    // Use HiLo for one specific table
    if (c.ParentTable.NameHumanCase.Equals("Order", StringComparison.InvariantCultureIgnoreCase))
        return ".UseHiLo(\"order_seq\", \"dbo\")";

    // Keep the shipped behaviour for everything else
    if (!Settings.IsEfCore8Plus())        return ".UseSqlServerIdentityColumn()";
    if (Settings.DatabaseType == DatabaseType.MySql) return string.Empty;
    return ".UseIdentityColumn()";
};
```

Returning a bare `".UseIdentityColumn()"` for every column is the usual mistake: it breaks MySQL and silently
disables `Settings.HiLoSequences`.

---

## Pluralisation

Custom pluralisation entries can be added at the bottom of `Database.tt`:

```csharp
var customEntries = new List<CustomPluralizationEntry>
{
    new CustomPluralizationEntry("Sheep",  "Sheep"),   // Irregular: same plural
    new CustomPluralizationEntry("Status", "Statuses") // Override default
};
Inflector.PluralisationService = new EnglishPluralizationService(customEntries);

// Words that should NOT be pluralised (treated as invariant)
Inflector.IgnoreWordsThatEndWith = new List<string> { "Status", "To", "Data" };

// To disable pluralisation entirely:
// Inflector.PluralisationService = null;
```
