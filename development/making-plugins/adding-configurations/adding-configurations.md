---
description: Adding your own configurations to a plugin is pretty straightforward!
---

# ⚙️ Simple Plugin Configuration

## Simple Configurable Plugin

If you only need a plugin with one configuration file, you can use the `Plugin<T>` class. To use it, you just have to edit your `Plugin` class to inherit from `Plugin<T>`.

{% hint style="warning" %}
This is a beginner friendly solution, but we always recommend using the advanced configuration system to handle configurations in case you need more customization or freedom.&#x20;
{% endhint %}

{% code title="MyFirstPlugin.cs" %}
```csharp
public class MyFirstPlugin : Plugin<MyPluginConfigurationClass>
{
    public override void Enable()
    {
        // this.Config will have my loaded configuration! 
        Logger.Info("MyConfigurableInt is " + Config.MyConfigurableInt);
        
        // We can also easily save our configuration!
        Config.MyConfigurableInt = 20;
        SaveConfig();
    }
}
```
{% endcode %}

{% hint style="success" %}
`Plugin<T>` ensures that if the user has broken the configuration file, `Config` will use its default values.
{% endhint %}

You can also override the default path of the config file for the plugin!

{% code title="MyFirstPlugin.cs" %}
```csharp
public override string ConfigFileName { get; set; } = "config.yml";
```
{% endcode %}

