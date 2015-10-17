* Create a .NET 4.5 console application in Visual Studio (other project types are also supported)
* Install ConfigR from [NuGet](https://nuget.org/packages/ConfigR/ "ConfigR on Nuget")
* Add a new file named the same as your project output file with a `csx` extension, e.g. `ConsoleApplication1.exe.csx` and in the file properties set `Copy to Output Directory` accordingly:
  * web apps: `Do not copy`
  * all other project types: `Copy always`
* Add some configuration to the csx file e.g.

```csharp
// regular C#, no restrictions!*
Add("Count", 123);
Add("Uri", new Uri("https://github.com/config-r/config-r"));
```

* Add some code to your project which uses the configuration, e.g.:

```csharp
void Main(string[] args)
{ 
    var count = Config.Global.Get<int>("Count");     // it's a System.Int32!
    var uri = Config.Global.Get<Uri>("Uri");         // it's a System.Uri!
    Console.WriteLine("Count: {0}", count);
    Console.WriteLine("Uri: {0}", uri);
}
```

* Run your application, e.g. press <kbd>F5</kbd>

Congratulations! You've freed yourself from the shackles of XML and strings!

### A Note on Web Apps
For a web app, the Web.csx file should not be set to copy to the output folder. Rather, it should live in the root, alongside Web.config. It is this file that is executed at runtime. If Web.csx is set to copy to the output folder then it also appears there, but is not used. If someone sees this and assumes it is being executed then the path used in #r doesn't make any sense, but if it is recognised that the Web.csx in root is being executed then the path does make sense. When references assemblies in the Web.csx file use a path to the dll *relative* to the Web.csx, for example:

```csharp
#r "bin\Custom.Library.dll"
Add("my-key", new Custom.Library.MyCustomType("foo", "bar"));
```

\* _***Note:*** At the time of writing the current Roslyn release lacks support for `async/await` and  `dynamic`._