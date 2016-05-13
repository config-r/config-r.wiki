*This code samples in this page only applies to versions of ConfigR prior to 1.0.*

Dynamically loaded assemblies can be referenced and used in your config files.

For a regular local config file:
```C#
// MyApp.exe
var assembly = typeof(Foo).Assembly; // Alternatively Assembly.Load("Path to assembly");
Config.GlobalAutoLoadingReferences.Add(assembly);
var myConfigItem = Config.Global.Get<object>("myconfigitem");
```
```C#
// MyApp.csx
Add("myconfigitem", new SomeTypeFromTheFooAssembly());
```

For a config file in a custom location:
```C#
// MyApp.exe
var assembly = typeof(Foo).Assembly;
Config.Global.LoadScriptFile("\\path\to\MyConfig.csx", assembly);
var myConfigItem = Config.Global.Get<object>("myconfigitem");
```