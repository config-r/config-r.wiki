*This code samples in this page only applies to versions of ConfigR prior to 1.0.*

ConfigR allows you to write your config in C# instead of XML - that's really all there is to it. From that point on you can use your imagination to go wild in what you do in that C#.

So far the main benefit found is being able to completely decouple apps from configuration strategy, allowing each to evolve separately. E.g. the apps just dumbly retrieve config values and the config script can inspect the current machine name, app version etc., go and fetch the appropriate config from a network share or HTTP endpoint, etc.

At the time of writing, in a current real world use of ConfigR, the current machine name is determined and then the script executes
```csharp
Load("\\configserver\configshare\{app name}\{machine name}.csx");
```
The remote csx's are pre-generated and, of course, can do whatever further magic they need to, but typically they just add the key value pairs right now.
The beauty is that the apps don't need to know about any of this. They just dumbly retrieve config values:
```csharp
var foo = Configurator.Get<int>("foo");
```
A natural extension of this strategy is to also use the app version allowing for versioned config:
```csharp
Load("\\configserver\configshare\{app name}\{app version}\{machine name}.csx");
```
Removing the need for string conversion is of course another benefit. The `"foo"` value gets added as an `int` in the config. `Get<T>()` just casts from the internal storage as a dictionary of `object` instances, no conversion takes place at all.