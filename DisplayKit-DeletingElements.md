# Deleting Elements

This guide covers how to remove elements and canvases.

## Table of Contents

- [Removing a Single Element](#removing-a-single-element)
- [Removing All Children](#removing-all-children)
- [Despawning a Canvas](#despawning-a-canvas)
- [Cleanup Best Practices](#cleanup-best-practices)

---

## Removing a Single Element

Remove an element from the hierarchy with the `Remove()` method:

```csharp
// Remove an element from the hierarchy and all of its children
myElement.Remove(); // Removes from all clients and server
```

### What Remove() Does

- Removes element from its parent's children list
- Sends removal message to all clients observing the canvas
- Recursively removes all children elements
- Cleans up network resources

### Example

```csharp
public void RemoveNotification(DisplayElement notification)
{
    notification.Remove();
}
```

---

## Removing All Children

Remove all child elements from a parent:

```csharp
// Remove all children of an element
foreach (IDisplayElement child in parentElement.Children)
{
    child.Remove();
}
```

### Helper Method Pattern

```csharp
public void ClearPanel(DisplayElement panel)
{
    // Create a copy of the list since we're modifying it
    List<IDisplayElement> children = new List<IDisplayElement>(panel.Children);

    foreach (IDisplayElement child in children)
    {
        child.Remove();
    }
}
```

### Example: Clearing a List

```csharp
public class PlayerListUI
{
    private DisplayElement listContainer;

    public void RefreshList()
    {
        // Clear existing entries
        foreach (IDisplayElement child in listContainer.Children)
        {
            child.Remove();
        }

        // Add new entries
        // Add new entries, note: this is just a code example and GetPlayer() and AddPlayerEntry is not implemented!
        foreach (Player player in GetPlayers())
        {
            AddPlayerEntry(player);
        }
    }
}
```

---

## Despawning a Canvas

Remove a canvas from all players and clean up:

```csharp
// Remove a canvas from all players and clean up
canvas.Despawn();
```

### What Despawn() Does

- Sends destruction message to all observers
- Removes canvas from `DisplayKitManager.ServerCanvases`
- Cleans up network resources
- Recycles the canvas ID for future use

### When to Despawn

- When the UI is no longer needed
- When your plugin disables
- When a round/game ends
- When all players leave

### Example Pattern

```csharp
public class MyUI
{
    private DisplayCanvas canvas;

    public void OnEnabled()
    {
        canvas = DisplayCanvas.Create();
        // ... setup canvas ...
        canvas.Spawn();
    }

    public void OnDisabled()
    {
        canvas?.Despawn();
        canvas = null;
    }
}
```

---

## Cleanup Best Practices

### Track Per-Player Canvases

When using per-player canvases, track them for cleanup:

```csharp
public class HealthBarUI
{
    private Dictionary<int, DisplayCanvas> playerCanvases = new Dictionary<int, DisplayCanvas>();

    public void OnPlayerJoined(int connectionId)
    {
        DisplayCanvas canvas = CreateHealthBarCanvas();
        canvas.Spawn(connectionId);
        playerCanvases[connectionId] = canvas;
    }

    public void OnPlayerLeft(int connectionId)
    {
        if (playerCanvases.TryGetValue(connectionId, out DisplayCanvas canvas))
        {
            canvas.Despawn();
            playerCanvases.Remove(connectionId);
        }
    }

    public void OnDisabled()
    {
        // Clean up all canvases
        foreach (DisplayCanvas canvas in playerCanvases.Values)
        {
            canvas.Despawn();
        }
        playerCanvases.Clear();
    }
}
```

### Clean Up Event Handlers

```csharp
public class EventUI
{
    private DisplayCanvas canvas;
    private DisplayText statusText;

    public void OnEnabled()
    {
        CreateCanvas();
        SetupEventHandlers();
    }

    public void OnDisabled()
    {
        // clean up your event subscriptions after yourself, then despawn the canvas
        CleanupEventHandlers();
        canvas?.Despawn();
    }
}
```

### Use Null-Conditional Operator

```csharp
public void OnDisabled()
{
    // Safe even if canvas is null
    canvas?.Despawn();

    // Also set to null to prevent accidental use
    canvas = null;
}
```

---

## Common Cleanup Scenarios

### Round Reset

```csharp
public void OnRoundEnd()
{
    // Despawn all UI canvases
    foreach (DisplayCanvas canvas in GetActiveCanvases())
    {
        canvas.Despawn();
    }

    // Clear references
    ClearCanvasReferences();
}
```

### Player Disconnect

```csharp
public void OnPlayerDisconnected(int connectionId)
{
    // Remove player's health bar
    if (playerHealthBars.TryGetValue(connectionId, out DisplayCanvas healthCanvas))
    {
        healthCanvas.Despawn();
        playerHealthBars.Remove(connectionId);
    }

    // Remove player's inventory UI
    if (playerInventoryUIs.TryGetValue(connectionId, out DisplayCanvas inventoryCanvas))
    {
        inventoryCanvas.Despawn();
        playerInventoryUIs.Remove(connectionId);
    }
}
```

### Plugin Disable

```csharp
public void OnDisabled()
{
    // Clean up global UI
    globalAnnouncementCanvas?.Despawn();
    scoreboardCanvas?.Despawn();

    // Clean up all per-player UI
    foreach (var kvp in playerCanvases)
    {
        kvp.Value.Despawn();
    }

    playerCanvases.Clear();

    // Clear all references
    globalAnnouncementCanvas = null;
    scoreboardCanvas = null;
}
```

---

## Important Notes

> [!WARNING]
> **Always despawn canvases** when done to prevent memory leaks and network issues
> **Despawn vs Hide** - Use `Despawn()` when completely done, use `canvas.Hide()` for temporary hiding
> **Element cleanup** - Elements are automatically cleaned up when their canvas is despawned

> [!CAUTION]
> **Don't reuse despawned canvases** - Create new canvases instead

---

## Next Steps

- [Sending to Players](DisplayKit-SendingToPlayers.md) - Understanding canvas scope
