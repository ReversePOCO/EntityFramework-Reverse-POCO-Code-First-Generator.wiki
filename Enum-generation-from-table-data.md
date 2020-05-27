### Given the following tables

```sql
SELECT TypeName, TypeId FROM EnumTest.DaysOfWeek;
```
| TypeName | TypeId |
|------------|-----|
|Sun|	0|
|Mon|	1|
|Tue|2|
|Wed	|3|
|Thu	|4|
|Fri	|6|
|Sat	|7|

```sql
SELECT enum_name, value FROM car_options;
```
|enum_name|	value|
|------------|-----|
|SunRoof|0x01|
|Spoiler	|0x02|
|FogLights	|0x04|
|TintedWindows	|0x08|

### Using these settings in your `<database>.tt` file
```c#
Settings.Enumerations = new List<EnumerationSettings>
{
    // Example
    new EnumerationSettings
    {
        Name       = "DaysOfWeek",          // Enum to generate. e.g. "DaysOfWeek" would result in "public enum DaysOfWeek {...}"
        Table      = "EnumTest.DaysOfWeek", // Database table containing enum values. e.g. "DaysOfWeek"
        NameField  = "TypeName",            // Column containing the name for the enum. e.g. "TypeName"
        ValueField = "TypeId"               // Column containing the values for the enum. e.g. "TypeId"
    },
    new EnumerationSettings
    {
        Name       = "CarOptions",
        Table      = "car_options",
        NameField  = "enum_name",
        ValueField = "value"
    }
```

### Code will be generated as:
```c#
public enum DaysOfWeek
{
    Sun = 0,
    Mon = 1,
    Tue = 2,
    Wed = 3,
    Thu = 4,
    Fri = 6,
    Sat = 7,
}

public enum CarOptions
{
    SunRoof       = 0x01,
    Spoiler       = 0x02,
    FogLights     = 0x04,
    TintedWindows = 0x08,
}
```