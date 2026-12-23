Two small settings about what the generated `DbContext` and its interface declare for themselves.

|  |  |  |
|--|--|--|
| | `Settings.AddParameterlessConstructorToDbContext` | `Settings.UseInheritedBaseInterfaceFunctions` |
| **Type** | `bool` | `bool` |
| **Default** | `true` | `false` |
| **Applies to** | EF 6 and EF Core | EF 6 and EF Core |
| **In `Database.tt`?** | Yes | Yes |

## Settings.AddParameterlessConstructorToDbContext

Controls whether the generated context has a `public MyDbContext()`.

**On EF 6** it passes the connection string name to its base:

```csharp
public MyDbContext()
    : base("Name=MyDbContext")
{
}
```

The argument comes from
[`Settings.DefaultConstructorArgument`](Settings.Runtime-Values), which derives from
`Settings.ConnectionStringName` unless you set it.

**On EF Core** it passes nothing. Whether a context made with it has a connection is decided by
[`Settings.OnConfiguration`](Settings.OnConfiguration). Without it, the context can only be made with
`DbContextOptions<MyDbContext>`, or with an `IConfiguration` when `OnConfiguration` is `Configuration`.

**Turn it off** when a base class of your own supplies the connection, or when you always construct the
context with an explicit connection or options and want the compiler to enforce that.

## Settings.UseInheritedBaseInterfaceFunctions

The generated `IMyDbContext` normally declares everything itself - `SaveChanges`, `Add`, `Attach`, `Entry`,
`Find`, `Remove`, `Update`, `Database`, `Set<T>` and the async variants. That is a long list, and if you have
your own base interface declaring some of them you now have them twice.

Turn this on and the interface declares only the `DbSet` properties and the stored procedure methods, taking
everything else from whatever
[`Settings.DbContextInterfaceBaseClasses`](Settings.DbContextBaseClass) names.

```csharp
Settings.DbContextInterfaceBaseClasses      = "IDisposable, IMyDataContext";
Settings.UseInheritedBaseInterfaceFunctions = true;
```

**Turn it on** when you have a shared context interface across several generated contexts and want the common
members declared once. **Leave it off** otherwise, which is the case for most people - the generated interface
is then self-contained and needs nothing from you.

## Gotchas

**`UseInheritedBaseInterfaceFunctions` with the default `IDisposable` will not compile.** `IDisposable`
declares `Dispose()` and nothing else, so the generated context implements an interface that no longer
requires `SaveChanges` while your code still calls it through the interface. Turn it on only alongside a base
interface that actually declares the members.

**The base interface must match EF's signatures exactly**, generic constraints and `CancellationToken`
defaults included. A near-miss produces a context that does not implement its own interface.

**Turning off the parameterless constructor turns off the generated factory too**, because the factory calls it.
The exception is a context made `partial` with `Settings.DbContextClassModifiers`, whose constructor may be in a
file of your own: the factory is still generated, and does not compile unless you have written one. Set
[`Settings.AddIDbContextFactory`](Settings.AddIDbContextFactory) to `false` if you have not.

In v4.0.56 and earlier the factory was generated either way and did not compile, so turn both off together there.

## See also

* [Settings.OnConfiguration](Settings.OnConfiguration) - where an EF Core context gets its connection from
* [Settings.DbContextBaseClass](Settings.DbContextBaseClass) - including `DbContextInterfaceBaseClasses`
* [Settings.AdditionalContextInterfaceItems](Settings.AdditionalNamespaces) - adding members rather than removing them
* [Settings.AddIDbContextFactory](Settings.AddIDbContextFactory)
* [Settings Reference](Settings-Reference)
