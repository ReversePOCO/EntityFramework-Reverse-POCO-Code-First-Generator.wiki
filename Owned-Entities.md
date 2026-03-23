_Available in versions greater than 3.12.0_

This feature lets you group database columns that share a common prefix into an EF Core **owned entity**. Instead of generating individual flat properties for each column, the generator produces a single strongly-typed property together with a `builder.OwnsOne(...)` configuration block that correctly maps each column, and also generates the owned entity class itself.

## What Is an Owned Entity?

An *owned entity* is a plain C# class that represents a group of related columns embedded in a parent table row. EF Core maps it with `OwnsOne` in the configuration class. A classic example is an `Address` type used inside a `Customer` table:

| Database Column | Represents |
|---|---|
| `BillingAddress_Street` | Billing street |
| `BillingAddress_City` | Billing city |
| `BillingAddress_Postcode` | Billing postcode |
| `ShippingAddress_Street` | Shipping street |
| `ShippingAddress_City` | Shipping city |
| `ShippingAddress_Postcode` | Shipping postcode |

Without this feature every column becomes a flat property on `Customer`. With it you get two strongly-typed `Address` properties instead.

## How It Works

1. You add one `OwnedEntityMapping` entry per owned-entity property in `Settings.AddOwnedEntityMappings`.
2. At generation time, columns whose `DbName` starts with `ColumnPrefix` (case-insensitive) are:
   - Removed from the flat POCO property list.
   - Grouped under a new owned-entity property of type `PropertyType`.
3. In the configuration class a `builder.OwnsOne(...)` block is emitted with a `b.Property(...)` line for each grouped column, preserving all type information (`HasColumnName`, `HasColumnType`, `IsRequired`, etc.).
4. One owned entity class file (e.g. `Address.cs`, `Money.cs`) is generated per unique `PropertyType` found across all mappings.

---

## Configuration

In your `Database.tt` file, configure `Settings.AddOwnedEntityMappings` before the generator runs:

```csharp
Settings.AddOwnedEntityMappings = delegate (List<OwnedEntityMapping> mappings)
{
    mappings.Add(new OwnedEntityMapping
    {
        Schema       = Settings.DefaultSchema, // "dbo", "*" for any schema
        Table        = "Customer",             // table name, or "*" for any table
        ColumnPrefix = "BillingAddress_",      // DB column prefix to match
        PropertyName = "BillingAddress",       // property name on the POCO
        PropertyType = "Address",              // C# type name
    });
};

// Optional: place generated owned entity classes in their own sub-folder
Settings.OwnedEntityFolder = @"Data\Owned"; // defaults to Settings.PocoFolder
```

### `OwnedEntityMapping` properties

| Property | Type | Required | Description |
|---|---|---|---|
| `Schema` | `string` | Yes | Database schema (e.g. `"dbo"`). Use `"*"` to match any schema. |
| `Table` | `string` | Yes | Table name. Use `"*"` to match any table. |
| `ColumnPrefix` | `string` | Yes | DB column name prefix. All columns whose `DbName` starts with this value are grouped. |
| `PropertyName` | `string` | Yes | The property name generated on the owning POCO (e.g. `"BillingAddress"`). |
| `PropertyType` | `string` | Yes | The C# type name of the owned entity class (e.g. `"Address"`). |
| `AdditionalNamespace` | `string` | No | Semicolon-separated namespaces to `using`-import in the generated POCO and configuration files for this table. Only needed when the owned entity class lives in a non-default namespace. |

### Related settings

| Setting | Default | Description |
|---|---|---|
| `Settings.OwnedEntityFolder` | `""` | Sub-folder for the generated owned entity class files. Defaults to `Settings.PocoFolder` when empty. |

---

## Generated Owned Entity Class

For each unique `PropertyType` across all mappings the generator produces one class file. The class contains one property per grouped column:

- **Property names** — derived from `OwnedEntityPropertyName` (see [How Property Names Are Derived](#how-owned-entity-property-names-are-derived) below).
- **Property types** — taken directly from the column's C# property type.
- **Nullability** — nullable columns produce `T?`; non-nullable produce `T`.
- **NRT initialisers** — when `Settings.AllowNullStrings = true`, non-nullable reference properties get `= null!;` to satisfy the compiler.
- **Class modifier** — uses `Settings.EntityClassesModifiers` (e.g. `"public"` or `"public partial"`).
- **Deduplication** — when the same `PropertyType` name is used in multiple mappings or tables, all properties are merged by name (first occurrence wins for type and nullability conflicts).

---

## Examples

### Example 1 — Single address on an `Order` table

**Database columns**

```
Orders.ShipAddress_Line1   nvarchar(100) NOT NULL
Orders.ShipAddress_Line2   nvarchar(100) NULL
Orders.ShipAddress_City    nvarchar(50)  NOT NULL
Orders.ShipAddress_Country nvarchar(50)  NOT NULL
```

**Configuration**

```csharp
Settings.AddOwnedEntityMappings = delegate (List<OwnedEntityMapping> mappings)
{
    mappings.Add(new OwnedEntityMapping
    {
        Schema       = "dbo",
        Table        = "Orders",
        ColumnPrefix = "ShipAddress_",
        PropertyName = "ShipAddress",
        PropertyType = "Address"
    });
};
```

**Before** (without owned entity support)

```csharp
// POCO
public class Order
{
    public int    OrderId             { get; set; } // OrderId (Primary key)
    public string ShipAddressLine1   { get; set; } = null!; // ShipAddress_Line1
    public string ShipAddressLine2   { get; set; }          // ShipAddress_Line2
    public string ShipAddressCity    { get; set; } = null!; // ShipAddress_City
    public string ShipAddressCountry { get; set; } = null!; // ShipAddress_Country
}

// Configuration
public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("Orders", "dbo");
        builder.HasKey(x => x.OrderId);

        builder.Property(x => x.ShipAddressLine1).HasColumnName(@"ShipAddress_Line1").HasColumnType("nvarchar(100)").IsRequired();
        builder.Property(x => x.ShipAddressLine2).HasColumnName(@"ShipAddress_Line2").HasColumnType("nvarchar(100)").IsRequired(false);
        builder.Property(x => x.ShipAddressCity).HasColumnName(@"ShipAddress_City").HasColumnType("nvarchar(50)").IsRequired();
        builder.Property(x => x.ShipAddressCountry).HasColumnName(@"ShipAddress_Country").HasColumnType("nvarchar(50)").IsRequired();
    }
}
```

**After** (with owned entity support)

```csharp
// POCO
public class Order
{
    public int     OrderId    { get; set; } // OrderId (Primary key)

    // Owned entities
    public Address ShipAddress { get; set; } = null!;
}

// Configuration
public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("Orders", "dbo");
        builder.HasKey(x => x.OrderId);

        // Owned entities
        builder.OwnsOne(x => x.ShipAddress, b =>
        {
            b.Property(x => x.Line1).HasColumnName(@"ShipAddress_Line1").HasColumnType("nvarchar(100)").IsRequired();
            b.Property(x => x.Line2).HasColumnName(@"ShipAddress_Line2").HasColumnType("nvarchar(100)").IsRequired(false);
            b.Property(x => x.City).HasColumnName(@"ShipAddress_City").HasColumnType("nvarchar(50)").IsRequired();
            b.Property(x => x.Country).HasColumnName(@"ShipAddress_Country").HasColumnType("nvarchar(50)").IsRequired();
        });
    }
}

// Address.cs — auto-generated
public class Address
{
    public string  Line1   { get; set; } = null!;
    public string? Line2   { get; set; }
    public string  City    { get; set; } = null!;
    public string  Country { get; set; } = null!;
}
```

---

### Example 2 — Two addresses on a `Customer` table (billing & shipping)

**Database columns**

```
Customer.BillingAddress_Street    nvarchar(100) NOT NULL
Customer.BillingAddress_City      nvarchar(50)  NOT NULL
Customer.BillingAddress_Postcode  nvarchar(10)  NOT NULL
Customer.ShippingAddress_Street   nvarchar(100) NOT NULL
Customer.ShippingAddress_City     nvarchar(50)  NOT NULL
Customer.ShippingAddress_Postcode nvarchar(10)  NULL
```

Both mappings share `PropertyType = "Address"`. The generator deduplicates across both — `BillingAddress_Postcode` (`NOT NULL`) appears first, so `Postcode` is non-nullable in the generated class even though `ShippingAddress_Postcode` is `NULL`.

**Configuration**

```csharp
Settings.AddOwnedEntityMappings = delegate (List<OwnedEntityMapping> mappings)
{
    mappings.Add(new OwnedEntityMapping
    {
        Schema       = "dbo",
        Table        = "Customer",
        ColumnPrefix = "BillingAddress_",
        PropertyName = "BillingAddress",
        PropertyType = "Address"
    });
    mappings.Add(new OwnedEntityMapping
    {
        Schema       = "dbo",
        Table        = "Customer",
        ColumnPrefix = "ShippingAddress_",
        PropertyName = "ShippingAddress",
        PropertyType = "Address"
    });
};
```

**Generated POCO**

```csharp
public class Customer
{
    public int    CustomerId { get; set; }
    public string Name       { get; set; } = null!;

    // Owned entities
    public Address BillingAddress  { get; set; } = null!;
    public Address ShippingAddress { get; set; } = null!;
}
```

**Generated configuration**

```csharp
builder.OwnsOne(x => x.BillingAddress, b =>
{
    b.Property(x => x.Street).HasColumnName(@"BillingAddress_Street").HasColumnType("nvarchar(100)").IsRequired();
    b.Property(x => x.City).HasColumnName(@"BillingAddress_City").HasColumnType("nvarchar(50)").IsRequired();
    b.Property(x => x.Postcode).HasColumnName(@"BillingAddress_Postcode").HasColumnType("nvarchar(10)").IsRequired();
});
builder.OwnsOne(x => x.ShippingAddress, b =>
{
    b.Property(x => x.Street).HasColumnName(@"ShippingAddress_Street").HasColumnType("nvarchar(100)").IsRequired();
    b.Property(x => x.City).HasColumnName(@"ShippingAddress_City").HasColumnType("nvarchar(50)").IsRequired();
    b.Property(x => x.Postcode).HasColumnName(@"ShippingAddress_Postcode").HasColumnType("nvarchar(10)").IsRequired(false);
});
```

**Auto-generated `Address.cs`** (billing mapping properties win on deduplication)

```csharp
public class Address
{
    public string Street   { get; set; } = null!;
    public string City     { get; set; } = null!;
    public string Postcode { get; set; } = null!;
}
```

---

### Example 3 — Money value object (`Amount` + `Currency` columns)

**Database columns**

```
Invoice.TotalAmount_Value    decimal(18,2) NOT NULL
Invoice.TotalAmount_Currency char(3)       NOT NULL
```

**Configuration**

```csharp
Settings.AddOwnedEntityMappings = delegate (List<OwnedEntityMapping> mappings)
{
    mappings.Add(new OwnedEntityMapping
    {
        Schema       = "dbo",
        Table        = "Invoice",
        ColumnPrefix = "TotalAmount_",
        PropertyName = "TotalAmount",
        PropertyType = "Money"
    });
};
```

**Generated POCO**

```csharp
public class Invoice
{
    public int   InvoiceId   { get; set; }

    // Owned entities
    public Money TotalAmount { get; set; } = null!;
}
```

**Generated configuration**

```csharp
builder.OwnsOne(x => x.TotalAmount, b =>
{
    b.Property(x => x.Value).HasColumnName(@"TotalAmount_Value").HasColumnType("decimal(18,2)").HasPrecision(18,2).IsRequired();
    b.Property(x => x.Currency).HasColumnName(@"TotalAmount_Currency").HasColumnType("char(3)").IsFixedLength().IsRequired();
});
```

**Auto-generated `Money.cs`**

```csharp
public class Money
{
    public decimal Value    { get; set; }
    public string  Currency { get; set; } = null!;
}
```

---

## How Owned Entity Property Names Are Derived

1. The `ColumnPrefix` is normalised: trailing underscores/spaces are removed, then all non-alphanumeric characters are removed.
2. The normalised prefix is stripped (case-insensitive) from the column's `NameHumanCase`.
3. Whatever remains becomes the owned entity property name.

| Prefix | Column `DbName` | Column `NameHumanCase` | Owned entity property |
|---|---|---|---|
| `BillingAddress_` | `BillingAddress_Street` | `BillingAddressStreet` | `Street` |
| `BillingAddress_` | `BillingAddress_City` | `BillingAddressCity` | `City` |
| `TotalAmount_` | `TotalAmount_Value` | `TotalAmountValue` | `Value` |
| `addr_` | `addr_line1` | `AddrLine1` | `Line1` |

---

## Using `ToJson()` (EF Core 8+)

To store the owned entity as a JSON column rather than as separate columns, add `.ToJson()` inside the `OwnsOne` configuration. Use a **partial class** to extend the generated configuration without modifying it:

```csharp
// In a hand-written partial class file:
public partial class CustomerConfiguration
{
    partial void InitializePartial(EntityTypeBuilder<Customer> builder)
    {
        // Store BillingAddress as JSON in a single column
        builder.OwnsOne(x => x.BillingAddress, b => b.ToJson());
    }
}
```

Set `Settings.ConfigurationClassesModifiers = "public partial";` to enable partial configuration classes.

---

## Limitations

- **EF Core only.** `OwnsOne` is not available in EF6; the feature has no effect when `Settings.GeneratorType = GeneratorType.Ef6`.
- **`FileBasedTemplate` mode** does not generate owned entity classes and does not yet render `OwnedEntities`/`OwnedEntityConfigs` model properties in the built-in mustache files. Extend your own mustache files to support them.
- **Shared `PropertyType` across mappings** — when the same type name is used for columns with different shapes in different tables, properties are merged by name and the first occurrence wins for type and nullability. Design your column naming consistently to avoid surprises.
- **Wildcard table matching** (`Table = "*"`) applies the same mapping to every table in the schema that has matching columns. Use with care.
