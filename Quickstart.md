* Create a console app in Visual Studio
* Install ConfigR from [NuGet](https://nuget.org/packages/ConfigR/ "ConfigR on Nuget")
* Add a new file named the same as your project output file with a `csx` extension, e.g. `ConsoleAppliction1.exe.csx` and in the file properties set `Copy to Output Directory` to `Copy always`
* Add some configuration to the csx file e.g.

```csharp
// regular C#, no restrictions!
Add("Count", 123);
Add("Uri", new Uri("https://github.com/config-r/config-r"));
```

* Add some code to your project which uses the configuration, e.g.:

```csharp
void Main(string[] args)
{ 
    var count = Configurator.Get<int>("Count");     // it's a System.Int32!
    var uri = Configurator.Get<Uri>("Uri");         // it's a System.Uri!
}
```

* Build the project and run the exe directly. If you try to run through Visual Studio you will run into the error "Could not find file ConsoleAppliction1.vshost.exe.csx"

Congratulations! You've freed yourself from the shackles of XML and strings! :trophy: