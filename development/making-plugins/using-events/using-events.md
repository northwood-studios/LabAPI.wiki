---
description: This is the legacy way of handing events. Based in the c# event scheme.
---

# ⚡ Legacy Events

## Subscribing to events

All your event subscriptions should be done when your plugin is enabled.

{% code title="MyFirstPlugin.cs" %}
```csharp
public override void Enable()
{
    ServerEvents.WaveRespawned += OnWaveRespawned
}
```
{% endcode %}

## Unsubscribing to events

At the same time, all your event unsubscriptions should be done when your plugin is being disabled.

Unsubscriptions are useful to avoid memory leaks and will ensure that once your plugin is disabled the event won't be called anymore.

{% code title="MyFirstPlugin.cs" %}
```csharp
public override void Disable()
{
    ServerEvents.WaveRespawned -= OnWaveRespawned;
}
```
{% endcode %}
