# Default Values
Moss offers some default values like for theming or for drawing. You can access it via the `Defaults` class. Each type of default value has their corresponding method:

```csharp
Defaults.GetDefaultColor("BACKGROUND");
Defaults.GetDefaultTextColor("TEXT_COLOR");
Defaults.GetDefaultValue<string>("LOG_FILE");
```


# Custom Configurations

You can get/set custom configurations with the `Config` class. Sample:

```csharp
Config.Get<string>("theme");
```
