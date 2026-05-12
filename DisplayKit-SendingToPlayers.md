# Sending to Players

This guide covers how to spawn canvases for all (or specific) players, as well as controlling their visibility.

# Table of Contents

- [Understanding Canvas Scope](#understanding-canvas-scope)
- [Spawning to All Players](#spawning-to-all-players)
- [Spawning to Specific Players](#spawning-to-specific-players)
- [Visibility Control](#visibility-control)
- [Canvas Events](#canvas-events)

---

# Understanding Canvas Scope

> [!IMPORTANT]
> DisplayKit canvases can be either per-player or global. Understanding the difference is crucial.

## Per-Player Canvases

```csharp
// Per-player canvas - each player gets their own
DisplayCanvas playerCanvas = DisplayCanvas.Create();
playerCanvas.Spawn(playerConnectionId);
```

## Global Canvases

```csharp
// Global canvas - all players see the same thing
DisplayCanvas globalCanvas = DisplayCanvas.Create();
globalCanvas.Spawn(); // Spawns to all current and future players
```

## Comparison

| Feature            | Per-Player                | Global                     |
|--------------------|---------------------------|----------------------------|
| Created per player | Yes                       | No                         |
| Changes affect     | Specific players          | All players                |
| Memory usage       | Higher                    | Lower                      |
| Network traffic    | Per player                | Broadcast once             |
| Best for           | Personal UI               | Shared UI                  |
| Spawn method       | `Spawn(player)`           | `Spawn()`                  |
| Examples           | Specific stats, role info | Announcements, scoreboards |

## Late Joiners

When using `canvas.Spawn()` without parameters:
- Current players receive the canvas immediately
- New players (late joiners) automatically receive the canvas when they connect
- This makes it ideal for persistent UI like round timers or server info

---

# Spawning to All Players

## Global Canvas (All Players)

```csharp
// Spawn to all current AND future players (global canvas)
canvas.Spawn();

// Canvas will be visible by default based on DefaultVisibility
canvas.DefaultVisibility = CanvasVisibility.Visible;
```

## Example: Server Announcement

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

---

# Spawning to Specific Players

## Per-Player Canvas

```csharp
// Spawn to specific player by connection ID (per-player canvas)
canvas.Spawn(connectionId);

// Spawn to specific player by ReferenceHub
ReferenceHub player = ...;
canvas.Spawn(player);
```

## Example: Health Bar Per Player

[//]: # (TODO: use LabAPI wrapper)

```csharp
public class HealthBarUI
{
    private Dictionary<int, PlayerData> playerHealthBars = new Dictionary<int, PlayerData>();

    public void OnPlayerJoined(int connectionId, float maxHealth)
    {
        // Create unique canvas for this player
        DisplayCanvas canvas = DisplayCanvas.Create();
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
        if (playerHealthBars.TryGetValue(connectionId, out PlayerData data))
        {
            data.HealthText.Value = $"{newHealth:F0} / {data.MaxHealth:F0}";
        }
    }
}
```

## Multiple Players

Each player needs their own canvas instance:

[//]: # (TODO: use LabAPI wrapper)

```csharp
public void CreateUIForAllPlayers()
{
    foreach (ReferenceHub player in ReferenceHub.AllHubs)
    {
        // Create unique canvas for each player
        DisplayCanvas individualCanvas = DisplayCanvas.Create();

        // ... setup per-player content ...

        individualCanvas.Spawn(player.connectionToClient.connectionId);
    }
}
```

---

# Visibility Control

## Show/Hide for All Observers

```csharp
// Show canvas to all observers
canvas.Show();

// Hide canvas from all observers
canvas.Hide();

// Set visibility with a bool
canvas.SetVisibility(true);  // Show
canvas.SetVisibility(false); // Hide
```

## Show/Hide for Specific Player

```csharp
// Show to specific player
canvas.Show(player);

// Hide from specific player
canvas.Hide(player);

// Set visibility explicitly
canvas.SetVisibility(player, true);
canvas.SetVisibility(player, false);
```

## Example: Toggle Scoreboard

[//]: # (TODO: use LabAPI wrapper)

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

## Default Visibility

```csharp
// Canvas starts visible when constructed (default behavior)
canvas.DefaultVisibility = CanvasVisibility.Visible;

// Canvas starts hidden when constructed
canvas.DefaultVisibility = CanvasVisibility.Hidden;
```

---

# Canvas Events

[//]: # (TODO: rather inconvenient, maybe add a LabAPI event fired for all canvases, or per instance with Action<Player>)

## OnPlayerCanvasConstructed

Called when a player successfully receives and constructs the canvas:

```csharp
canvas.OnPlayerCanvasConstructed += (connection) =>
{
    // Called when a player's canvas is ready
    // Useful for initialization tasks
    Debug.Log($"Canvas {canvas.Id} constructed for player {connection.connectionId}");
};
```

## Example Usage

```csharp
public void SetupCanvasWithCallback()
{
   DisplayCanvas canvas = DisplayCanvas.Create();

    canvas.OnPlayerCanvasConstructed += (connection) =>
    {
        // Send initial data to player once their canvas is ready
        SendPlayerData(connection.connectionId);
    };

    canvas.Spawn();
}
```

---

# Common Patterns

## Global UI Template

```csharp
public class GlobalTimerUI
{
    private DisplayCanvas _timerCanvas;

    public void OnRoundStart()
    {
        _timerCanvas = DisplayCanvas.Create();

        // ... setup timer UI ...

        // Spawn to ALL players (current and future)
        _timerCanvas.Spawn();
    }

    public void UpdateTime(int secondsRemaining)
    {
        // Update affects ALL players simultaneously
        timerText.Value = secondsRemaining.ToString();
    }
}
```

## Per-Player UI Template

[//]: # (TODO: use LabAPI wrapper)

```csharp
public class RoleDisplayUI
{
    private Dictionary<int, DisplayCanvas> playerCanvases = new Dictionary<int, DisplayCanvas>();

    public void OnRoleAssigned(int connectionId, string roleName)
    {
        // Create canvas for this specific player
        DisplayCanvas canvas = DisplayCanvas.Create();
        canvas.DefaultVisibility = CanvasVisibility.Visible;

        // ... setup role display ...

        // Spawn ONLY to this player
        canvas.Spawn(connectionId);

        playerCanvases[connectionId] = canvas;
    }

    public void OnPlayerDisconnect(int connectionId)
    {
        // Clean up this player's canvas
        if (playerCanvases.TryGetValue(connectionId, out DisplayCanvas canvas))
        {
            canvas.Destroy();
            playerCanvases.Remove(connectionId);
        }
    }
}
```

---

# Next Steps

- [Element Reference](DisplayKit-ElementReference) - Complete canvas API documentation
- [Examples](DisplayKit-Examples) - See practical per-player and global canvas examples
