*This code samples in this page only apply to versions of ConfigR prior to 1.0.*

Although the primary intention of ConfigR is to decouple application code and runtime configuration strategy, you can also use ConfigR as a quick and easy way to just execute some arbitrary C# script from your application. 

Here's all you need to do:

1. Add ConfigR to your project using NuGet (https://www.nuget.org/packages/ConfigR/)
1. Add at least one line to your app to invoke ConfigR. This can be the retrieval of a config value, or it can just be an explicit call to load your .csx file
```csharp
Config.Global.LoadLocalScriptFile(); // loads YourApplication.exe.csx
```
or
```csharp
Config.Global.LoadScriptFile("Some.csx");
```
1. Add *any C# code you like* to your .csx file

Voilà!