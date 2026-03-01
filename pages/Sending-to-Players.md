# Sending to Players

This guide covers how to spawn canvases to players and control their visibility.

## Table of Contents

- [Understanding Canvas Scope](#understanding-canvas-scope)
- [Spawning to All Players](#spawning-to-all-players)
- [Spawning to Specific Players](#spawning-to-specific-players)
- [Visibility Control](#visibility-control)
- [Canvas Events](#canvas-events)

---

## Understanding Canvas Scope

**Important:** DisplayKit canvases can be either per-player or global. Understanding the difference is crucial.

### Per-Player Canvases

- Each player gets their own unique canvas
- Changes affect only that specific player's view
- Use when each player needs unique content
- Examples: Health bars, inventory, role displays, personal stats

```csharp
// Per-player canvas - each player gets their own
DisplayCanvas playerCanvas = DisplayCanvas.Create();
playerCanvas.Spawn(playerConnectionId);
```

### Global Canvases

- Single canvas shared across all spawned players
- Changes affect ALL observers simultaneously
- Use for shared UI that everyone sees
- Examples: Server announcements, countdown timers, scoreboards

```csharp
// Global canvas - all players see the same thing
DisplayCanvas globalCanvas = DisplayCanvas.Create();
globalCanvas.Spawn(); // Spawns to all current and future players
```

### Comparison

| Feature | Per-Player | Global |
|---------|-----------|--------|
| Created per player | Yes | No |
| Changes affect | One player | All players |
| Memory usage | Higher | Lower |
| Network traffic | Per player | Broadcast once |
| Best for | Personal UI | Shared UI |
| Spawn method | `Spawn(connectionId)` | `Spawn()` |

---

## Spawning to All Players

### Global Canvas (All Players)

```csharp
// Spawn to all current AND future players (global canvas)
canvas.Spawn();

// Canvas will be visible by default based on DefaultVisibility
canvas.DefaultVisibility = CanvasVisibility.Visible;
```

### Example: Server Announcement

```csharp
public class AnnouncementSystem
{
    private DisplayCanvas announcementCanvas;

    public void OnWaitingForPlayers()
    {
        announcementCanvas = DisplayCanvas.Create();
        announcementCanvas.DefaultVisibility = CanvasVisibility.Hidden;

        // ... setup UI elements ...

        // Global canvas - spawns to all players (current and future)
        announcementCanvas.Spawn();
    }

    public void ShowAnnouncement(string message)
    {
        // Update and show
        announcementText.Value = message;
        announcementCanvas.Show();
    }
}
```

### Late Joiners

When using `canvas.Spawn()` without parameters:
- Current players receive the canvas immediately
- New players (late joiners) automatically receive the canvas when they connect
- This makes it ideal for persistent UI like round timers or server info

---

## Spawning to Specific Players

### Per-Player Canvas

```csharp
// Spawn to specific player by connection ID (per-player canvas)
canvas.Spawn(connectionId);

// Spawn to specific player by ReferenceHub
ReferenceHub player = ...;
canvas.Spawn(player);
```

### Example: Health Bar Per Player

```csharp
public class HealthBarUI
{
    private System.Collections.Generic.Dictionary<int, PlayerData> playerHealthBars =
        new System.Collections.Generic.Dictionary<int, PlayerData>();

    public void OnPlayerJoined(int connectionId, float maxHealth)
    {
        // Create unique canvas for this player
        var canvas = DisplayCanvas.Create();
        canvas.DefaultVisibility = CanvasVisibility.Visible;

        // ... setup health bar UI ...

        // Spawn only to this player
        canvas.Spawn(connectionId);

        playerHealthBars[connectionId] = new PlayerData
        {
            Canvas = canvas,
            MaxHealth = maxHealth
        };
    }

    public void UpdatePlayerHealth(int connectionId, float newHealth)
    {
        // Update only this player's health bar
        if (playerHealthBars.TryGetValue(connectionId, out var data))
        {
            data.HealthText.Value = $"{newHealth:F0} / {data.MaxHealth:F0}";
        }
    }
}
```

### Multiple Players

Each player needs their own canvas instance:

```csharp
public void CreateUIForAllPlayers()
{
    foreach (var player in ReferenceHub.AllHubs)
    {
        // Create unique canvas for each player
        DisplayCanvas individualCanvas = DisplayCanvas.Create();

        // ... setup per-player content ...

        individualCanvas.Spawn(player.connectionToClient.connectionId);
    }
}
```

---

## Visibility Control

### Show/Hide for All Observers

```csharp
// Show canvas to all observers
canvas.Show();

// Hide canvas from all observers
canvas.Hide();

// Set visibility explicitly
canvas.SetVisibility(true);  // Show
canvas.SetVisibility(false); // Hide
```

### Show/Hide for Specific Player

```csharp
// Show to specific player
canvas.Show(connectionId);
canvas.Show(player);

// Hide from specific player
canvas.Hide(connectionId);
canvas.Hide(player);

// Set visibility explicitly
canvas.SetVisibility(connectionId, true);
canvas.SetVisibility(connectionId, false);
```

### Example: Toggle Scoreboard

```csharp
public class ScoreboardUI
{
    private DisplayCanvas scoreboardCanvas;

    public void OnTabKeyPressed(int connectionId)
    {
        // Show scoreboard to this player only
        scoreboardCanvas.Show(connectionId);
    }

    public void OnTabKeyReleased(int connectionId)
    {
        // Hide scoreboard from this player only
        scoreboardCanvas.Hide(connectionId);
    }
}
```

### Default Visibility

```csharp
// Canvas starts visible when constructed
canvas.DefaultVisibility = CanvasVisibility.Visible;

// Canvas starts hidden when constructed
canvas.DefaultVisibility = CanvasVisibility.Hidden;
```

---

## Canvas Events

### OnPlayerCanvasConstructed

Called when a player successfully receives and constructs the canvas:

```csharp
canvas.OnPlayerCanvasConstructed += (connection) =>
{
    // Called when a player's canvas is ready
    // Useful for initialization tasks
    Debug.Log($"Canvas {canvas.Id} constructed for player {connection.connectionId}");
};
```

### Example Usage

```csharp
public void SetupCanvasWithCallback()
{
    var canvas = DisplayCanvas.Create();

    canvas.OnPlayerCanvasConstructed += (connection) =>
    {
        // Send initial data to player once their canvas is ready
        SendPlayerData(connection.connectionId);
    };

    canvas.Spawn();
}
```

---

## Common Patterns

### Global UI Template

```csharp
public class GlobalTimerUI
{
    private DisplayCanvas timerCanvas;

    public void OnRoundStart()
    {
        timerCanvas = DisplayCanvas.Create();
        timerCanvas.DefaultVisibility = CanvasVisibility.Visible;

        // ... setup timer UI ...

        // Spawn to ALL players (current and future)
        timerCanvas.Spawn();
    }

    public void UpdateTime(int secondsRemaining)
    {
        // Update affects ALL players simultaneously
        timerText.Value = secondsRemaining.ToString();
    }
}
```

### Per-Player UI Template

```csharp
public class RoleDisplayUI
{
    private System.Collections.Generic.Dictionary<int, DisplayCanvas> playerCanvases =
        new System.Collections.Generic.Dictionary<int, DisplayCanvas>();

    public void OnRoleAssigned(int connectionId, string roleName)
    {
        // Create canvas for this specific player
        var canvas = DisplayCanvas.Create();
        canvas.DefaultVisibility = CanvasVisibility.Visible;

        // ... setup role display ...

        // Spawn ONLY to this player
        canvas.Spawn(connectionId);

        playerCanvases[connectionId] = canvas;
    }

    public void OnPlayerDisconnect(int connectionId)
    {
        // Clean up this player's canvas
        if (playerCanvases.TryGetValue(connectionId, out var canvas))
        {
            canvas.Despawn();
            playerCanvases.Remove(connectionId);
        }
    }
}
```

---

## Next Steps

- [Element Reference](Element-Reference.md) - Complete canvas API documentation
- [Examples](Examples.md) - See practical per-player and global canvas examples
