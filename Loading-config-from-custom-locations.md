*This code samples in this page only applies to versions of ConfigR prior to 1.0.*

Easy peasy:

```C#
Config.Global.LoadScriptFile("path/to/MyConfig.csx");
```

You can even load config from the web!

```C#
Config.Global.LoadWebScript(new Uri(
    "https://gist.github.com/adamralph/6843899/raw/8cfdb09ad00655edb389cb0761aca44fb24f83fb/sample-config2.csx"));
```