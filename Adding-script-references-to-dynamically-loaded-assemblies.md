Dynamically loaded assemblies can be referenced and used in your config files.

For a regular local config file:
```C#
// MyApp.exe
var assembly = Assembly.LoadFile("path/to/MyAssembly.dll");
Config.GlobalAutoLoadingReferences.Add(assembly);
var myConfigItem = Config.Global.Get<object>("foo");
```
```C#
// MyApp.csx
Add("myconfigitem", new SomeTypeFromMyAssembly());
```

For a custom config file:
```C#
// MyApp.exe
var assembly = Assembly.LoadFile("path/to/MyAssembly.dll");
Config.Global.LoadScriptFile("MyConfig.csx", assembly);
var myConfigItem = Config.Global.Get<object>("foo");
```