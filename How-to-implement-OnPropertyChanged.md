In EF.Reverse.POCO.Core.ttinclude line 1082, change

from
```c#
Entity = string.Format(
    "public {0}{1} {2} {{ get; {3}set; }}{4}{5}",
    (OverrideModifier ? "override " : ""), WrapIfNullable(PropertyType, this), NameHumanCase, Settings.UsePrivateSetterForComputedColumns && IsComputed ? "private " : string.Empty, initialization, inlineComments
);
```

to

```c#
Entity = string.Format(
    "public {0}{1} {2} {{ get {{ return {2}; }} {3}set{{{2}=value;OnPropertyChanged(\"{2}\");}} }}{4}{5}",
    (OverrideModifier ? "override " : ""), WrapIfNullable(PropertyType, this), NameHumanCase, Settings.UsePrivateSetterForComputedColumns && IsComputed ? "private " : string.Empty, initialization, inlineComments
);
```

Changes to `database.tt` :
```c#
Settings.AdditionalNamespaces = new[] { "System.ComponentModel" };

// Writes optional base classes
Func<Table, string> WritePocoBaseClasses = t =>
{
    return ": INotifyPropertyChanged";
};


// Writes any boilerplate stuff inside the POCO class
Action<Table> WritePocoBaseClassBody = t =>
{
    WriteLine("        public event PropertyChangedEventHandler PropertyChanged;");
    WriteLine(@"        protected void OnPropertyChanged(string name)
    {
        PropertyChangedEventHandler handler = PropertyChanged;
        if (handler != null)
        {
            handler(this, new PropertyChangedEventArgs(name));
        }
    }");
};
```