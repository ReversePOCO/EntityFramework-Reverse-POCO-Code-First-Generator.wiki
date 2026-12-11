Maps SQL Server system-versioned temporal tables with `IsTemporal()`, so EF Core can query their history.

|  |  |
|--|--|
| **Type** | `bool` |
| **Default** | `true` |
| **Applies to** | **EF Core only** |
| **Databases** | SQL Server |
| **In `Database.tt`?** | Yes |

## What it does

A system-versioned table comes as a pair: the table itself, and a history table SQL Server writes to on every
update and delete. With this setting on, the generator maps the pair the way EF Core expects:

* The table's configuration gets an `IsTemporal()` block naming the history table and the two period columns.
* The period columns become shadow properties. They disappear from the POCO and from the `Property()` calls,
  because EF Core will not build a model where they are ordinary properties - it fails with
  *"Period property 'Department.ValidFrom' must be a shadow property"*.
* The history table is not generated as an entity. EF Core reaches it through `UseHistoryTable()`.

With it off, both tables are generated as ordinary entities, period columns and all, which is what every
version before this setting did.

## Example

```sql
CREATE TABLE dbo.Department
(
    DepartmentId int          NOT NULL,
    Name         nvarchar(50) NOT NULL,
    ValidFrom    datetime2    GENERATED ALWAYS AS ROW START NOT NULL,
    ValidTo      datetime2    GENERATED ALWAYS AS ROW END NOT NULL,
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo),
    CONSTRAINT PK_Department PRIMARY KEY (DepartmentId)
)
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.DepartmentHistory));
```

### `Settings.UseTemporalTables = true` (default)

<!-- docsample: UseTemporalTables/true -->
```csharp
    // Department
    public class DepartmentConfiguration : IEntityTypeConfiguration<Department>
    {
        public void Configure(EntityTypeBuilder<Department> builder)
        {
            builder.ToTable("Department", "dbo");
            builder.ToTable(tb => tb.IsTemporal(ttb =>
            {
                ttb.UseHistoryTable("DepartmentHistory", "dbo");
                ttb.HasPeriodStart("ValidFrom").HasColumnName("ValidFrom").HasPrecision(7);
                ttb.HasPeriodEnd("ValidTo").HasColumnName("ValidTo").HasPrecision(7);
            }));
            builder.HasKey(x => x.DepartmentId).HasName("PK_Department").IsClustered();

            builder.Property(x => x.DepartmentId).HasColumnName(@"DepartmentId").HasColumnType("int").IsRequired().ValueGeneratedNever();
            builder.Property(x => x.Name).HasColumnName(@"Name").HasColumnType("nvarchar(50)").IsRequired().HasMaxLength(50);
        }
    }
```

The history table is left to EF Core:

<!-- docsample: UseTemporalTables/outline-true -->
```csharp
public interface IMyDbContext : IDisposable
public class MyDbContext : DbContext, IMyDbContext
public class MyDbContextFactory : IDesignTimeDbContextFactory<MyDbContext>
public class Department
public class DepartmentConfiguration : IEntityTypeConfiguration<Department>
```

### `Settings.UseTemporalTables = false`

<!-- docsample: UseTemporalTables/false -->
```csharp
    // Department
    public class DepartmentConfiguration : IEntityTypeConfiguration<Department>
    {
        public void Configure(EntityTypeBuilder<Department> builder)
        {
            builder.ToTable("Department", "dbo");
            builder.HasKey(x => x.DepartmentId).HasName("PK_Department").IsClustered();

            builder.Property(x => x.DepartmentId).HasColumnName(@"DepartmentId").HasColumnType("int").IsRequired().ValueGeneratedNever();
            builder.Property(x => x.Name).HasColumnName(@"Name").HasColumnType("nvarchar(50)").IsRequired().HasMaxLength(50);
            builder.Property(x => x.ValidFrom).HasColumnName(@"ValidFrom").HasColumnType("datetime2").IsRequired().ValueGeneratedOnAdd();
            builder.Property(x => x.ValidTo).HasColumnName(@"ValidTo").HasColumnType("datetime2").IsRequired().ValueGeneratedOnAdd();
        }
    }
```

And the history table is an entity of its own:

<!-- docsample: UseTemporalTables/outline-false -->
```csharp
public interface IMyDbContext : IDisposable
public class MyDbContext : DbContext, IMyDbContext
public class MyDbContextFactory : IDesignTimeDbContextFactory<MyDbContext>
public class Department
public class DepartmentHistory
public class DepartmentConfiguration : IEntityTypeConfiguration<Department>
public class DepartmentHistoryConfiguration : IEntityTypeConfiguration<DepartmentHistory>
```

## Using the mapping

History comes from EF Core's temporal query operators, which turn into `FOR SYSTEM_TIME` clauses:

```csharp
var asAtYearEnd = db.Departments.TemporalAsOf(yearEnd).ToList();

var changes = db.Departments
    .TemporalAll()
    .Where(d => d.DepartmentId == id)
    .Select(d => new { d.Name, From = EF.Property<DateTime>(d, "ValidFrom"), To = EF.Property<DateTime>(d, "ValidTo") })
    .ToList();
```

`TemporalFromTo`, `TemporalBetween` and `TemporalContainedIn` cover the other ranges. Inserts, updates and
deletes need nothing special: SQL Server fills the period columns and writes the history rows.

## When to turn it off

**Your code already uses what this setting removes.** A project generated before this setting existed has a
`DepartmentHistory` entity and `ValidFrom`/`ValidTo` properties. Regenerating with the setting on deletes all
three, so anything that reads them stops compiling. Turn it off to keep the old shape, or move that code to the
temporal operators above.

**You want the history table as a plain read model**, for example to page through it with your own filters
rather than EF Core's operators.

## Gotchas

**It needs efrpg 1.4.1 or later.** Older versions of the tool do not report which tables are system-versioned,
so the tables are generated as ordinary entities whatever this is set to, with no message.

**The mapping lives in the configuration class.** It is written into `DepartmentConfiguration`, not the
DbContext. If `Elements.PocoConfiguration` is not in
[`Settings.ElementsToGenerate`](Settings.ElementsToGenerate), the history table and the period columns are still
dropped, but nothing calls `IsTemporal()`; either write that yourself or turn this setting off.

**A temporal query cannot follow a navigation to a table that is not temporal.** `TemporalAsOf(...)` followed
by `Include()` of an ordinary table throws *"Temporal query is trying to use navigation to an entity ... which
itself doesn't map to temporal table"*. That is EF Core's rule, not the generator's; join manually instead.

**EF Core and SQL Server only.** EF 6 has no temporal support, and no other provider has `IsTemporal()`, so on
either the setting is read and ignored and both tables are generated as before.

## See also

* [Settings.ElementsToGenerate](Settings.ElementsToGenerate) - configuration classes must be generated
* [Settings Reference](Settings-Reference)
