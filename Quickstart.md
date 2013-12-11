* Create a console application in Visual Studio
* In the project properties, under Debug, uncheck "Enable the Visual Studio hosting process" *
* Install ConfigR from [NuGet](https://nuget.org/packages/ConfigR/ "ConfigR on Nuget")
* Add a new file named the same as your project output file with a `csx` extension, e.g. `ConsoleApplication1.exe.csx` and in the file properties set `Copy to Output Directory` to `Copy always`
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
    Console.WriteLine("Count: {0}", count);
    Console.WriteLine("Uri: {0}", uri);
}
```
* Run your application, e.g. press <kbd>F5</kbd>

Congratulations! You've freed yourself from the shackles of XML and strings!

\* *Currently the Visual Studio hosting process is not supported. An [issue](https://github.com/config-r/config-r/issues/86) has been raised to fix this.*