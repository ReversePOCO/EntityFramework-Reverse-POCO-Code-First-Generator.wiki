Maps each table's CHECK constraints with `HasCheckConstraint()`, so a migration or `EnsureCreated()` recreates them.

|  |  |
|--|--|
| **Type** | `bool` |
| **Default** | `false` |
| **Applies to** | **EF Core only** |
| **Databases** | SQL Server, PostgreSQL, MySQL 8.0.16+, Oracle 12c+, SQLite |
| **In `Database.tt`?** | Yes |

## What it does

EF Core builds a database from its model, not from the database you reverse engineered. A CHECK constraint that is
not in the model is not in the first migration either, so a database created from that migration accepts rows the
original would have refused.

With this setting on, every CHECK constraint on a generated table becomes one `HasCheckConstraint()` call in the
table's configuration. It is written on the table builder, `builder.ToTable(tb => ...)`, so it works with
`UseDataAnnotations` on as well.

* **The expression is the database's own SQL**, exactly as its catalogue reports it, which is often not what was
  written: SQL Server rewrites `State IN ('NEW', 'SHIPPED')` as `([State]='SHIPPED' OR [State]='NEW')`. EF Core
  passes it to the database untouched, so it only runs on the database it came from. That is why the setting is off
  by default.
* **Disabled constraints are left out**: SQL Server's `NOCHECK`, MySQL's `NOT ENFORCED` and Oracle's `DISABLE`.
  `HasCheckConstraint()` cannot say a constraint is switched off, and a migration would switch it on.
* **Oracle's NOT NULL constraints are left out.** Oracle stores each one as a system-named check; the column's
  nullability already says it.
* **An unnamed SQLite constraint is named `CK_<table>_<n>`.** EF Core needs a name, and SQLite is the only
  database that lets a constraint have none.
* Views have no check constraints, and EF6 has no equivalent, so neither gets anything.

The constraints are read by the `efrpg` tool from version 1.5.0. An older tool sends none, so the setting has
nothing to map until the tool is updated.

## Example

```sql
CREATE TABLE dbo.Shipment
(
    ShipmentId int         NOT NULL,
    State      varchar(10) NOT NULL,
    Quantity   int         NOT NULL,
    CONSTRAINT PK_Shipment PRIMARY KEY (ShipmentId),
    CONSTRAINT CK_Shipment_State    CHECK (State IN ('NEW', 'PICKING', 'SHIPPED')),
    CONSTRAINT CK_Shipment_Quantity CHECK (Quantity > 0)
);
```

### `Settings.GenerateCheckConstraints = false` (default)

<!-- docsample: GenerateCheckConstraints/false -->
```csharp
    // Shipment
    public class ShipmentConfiguration : IEntityTypeConfiguration<Shipment>
    {
        public void Configure(EntityTypeBuilder<Shipment> builder)
        {
            builder.ToTable("Shipment", "dbo");
            builder.HasKey(x => x.ShipmentId).HasName("PK_Shipment").IsClustered();

            builder.Property(x => x.ShipmentId).HasColumnName(@"ShipmentId").HasColumnType("int").IsRequired().ValueGeneratedNever();
            builder.Property(x => x.State).HasColumnName(@"State").HasColumnType("varchar(10)").IsRequired().IsUnicode(false).HasMaxLength(10);
            builder.Property(x => x.Quantity).HasColumnName(@"Quantity").HasColumnType("int").IsRequired();
        }
    }
```

### `Settings.GenerateCheckConstraints = true`

<!-- docsample: GenerateCheckConstraints/true -->
```csharp
    // Shipment
    public class ShipmentConfiguration : IEntityTypeConfiguration<Shipment>
    {
        public void Configure(EntityTypeBuilder<Shipment> builder)
        {
            builder.ToTable("Shipment", "dbo");
            builder.ToTable(tb => tb.HasCheckConstraint("CK_Shipment_Quantity", @"([Quantity]>(0))"));
            builder.ToTable(tb => tb.HasCheckConstraint("CK_Shipment_State", @"([State]='SHIPPED' OR [State]='PICKING' OR [State]='NEW')"));
            builder.HasKey(x => x.ShipmentId).HasName("PK_Shipment").IsClustered();

            builder.Property(x => x.ShipmentId).HasColumnName(@"ShipmentId").HasColumnType("int").IsRequired().ValueGeneratedNever();
            builder.Property(x => x.State).HasColumnName(@"State").HasColumnType("varchar(10)").IsRequired().IsUnicode(false).HasMaxLength(10);
            builder.Property(x => x.Quantity).HasColumnName(@"Quantity").HasColumnType("int").IsRequired();
        }
    }
```

## See also

* [Settings Reference](Settings-Reference)
