C# 13 introduced partial properties, allowing you to split a property declaration between generated code and hand-written code. This gives you full control over property logic (custom getters/setters, validation, change notifications) while keeping the auto-generated declaring declaration in sync with the database schema.

## Enabling Partial Properties

In `Database.tt`, use `Settings.UpdateColumn` to mark specific columns as partial:

```csharp
Settings.UpdateColumn = delegate(Column column, Table table, List<EnumDefinition> enumDefinitions, List<JsonColumnMapping> jsonColumnMappings)
{
    // Mark a single column as partial
    if (table.NameHumanCase.Equals("Product", StringComparison.InvariantCultureIgnoreCase) &&
        column.NameHumanCase.Equals("Sku", StringComparison.InvariantCultureIgnoreCase))
    {
        column.IsPartial = true;
    }

    // Mark multiple columns by name
    var makePartial = new List<string> { "createdby", "createdon", "modifiedby", "modifiedon" };
    if (makePartial.Contains(column.NameHumanCase.ToLower()))
        column.IsPartial = true;
};
```

## Generated Declaring Declaration

The generator emits the declaring partial property:

```csharp
// Generated in Product.cs (auto-generated)
public partial class Product
{
    public int Id { get; set; }           // ID (Primary key)
    public partial string Sku { get; set; } // sku (length: 15)
    public string Name { get; set; }
}
```

## Hand-Written Implementation Declaration

You provide the implementing partial property in a separate file that will not be overwritten:

```csharp
// Product.partial.cs (hand-written — never overwritten by generator)
public partial class Product
{
    private string _sku = string.Empty;

    public partial string Sku
    {
        get => _sku;
        set
        {
            // Custom validation
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("SKU cannot be empty");
            _sku = value.Trim().ToUpperInvariant();
        }
    }
}
```

## Requirements

- Requires C# 13 or later
- The generated file must use `partial class` — set `Settings.EntityClassesModifiers = "public partial";`
- The generator emits the *declaring* partial property; you must provide the *implementing* partial property

## Use Cases

- Custom property validation
- `INotifyPropertyChanged` on specific properties (without full class-level implementation)
- Lazy-loaded computed properties
- Normalizing input values (e.g., trimming, uppercasing)
