---
description: Adding your own configurations to a plugin is pretty straightforward!
---

# ⚙️ Adding Configurations

## Configuration Class

Any class that can be serialized is a class that can be used for configurations.

For example:

<pre class="language-csharp" data-title="MyPluginConfigurationClass.cs"><code class="lang-csharp">public class <a data-footnote-ref href="#user-content-fn-1">MyPluginConfigurationClass</a>
{
    public int MyConfigurableInt <a data-footnote-ref href="#user-content-fn-2">{ get; set; }</a> = 10; // 10 will be the default value
}
</code></pre>

{% hint style="danger" %}
Fields **won't be** serialized. Always **use properties** for the settings you want to be serialized.
{% endhint %}

## Simple Plugin Configuration

If you only need a plugin with one configuration file and less customization, check out the following tutorial.

{% content-ref url="adding-configurations.md" %}
[adding-configurations.md](adding-configurations.md)
{% endcontent-ref %}

## Advanced Configurations

In case you need more flexibility or customization, the configuration system has you covered!

{% content-ref url="adding-configurations-1.md" %}
[adding-configurations-1.md](adding-configurations-1.md)
{% endcontent-ref %}

[^1]: It can have any name you want it to have

[^2]: Don't miss this part, it is important!
