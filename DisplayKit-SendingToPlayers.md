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
playerCanvas.Spawn(player);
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

```csharp
// Spawn to all current AND future players (global canvas)
canvas.Spawn();
```

<details>
<summary>Example: Server Announcement</summary>

```csharp
public class AnnouncementSystem
{
    private DisplayCanvas _announcementCanvas;

    public void OnWaitingForPlayers()
    {
        _announcementCanvas = DisplayCanvas.Create();
        _announcementCanvas.DefaultVisibility = CanvasVisibility.Hidden;

        // ... setup UI elements ...

        // Global canvas - spawns to all players (current and future)
        _announcementCanvas.Spawn();
    }

    public void ShowAnnouncement(string message)
    {
        // Update and show
        _announcementText.Value = message;
        _announcementCanvas.Show();
    }
}
```

</details>

---

# Spawning to Specific Players

```csharp
// Spawn to a specific player using the extension method
Player player = ...;
canvas.Spawn(player); // using LabApi.Features.Extensions.DisplayKit;

// Spawn to a specific player by connection ID (per-player canvas)
canvas.Spawn(connectionId);

// Spawn to a specific player by ReferenceHub
ReferenceHub hub = ...;
canvas.Spawn(hub);
```

<details>
<summary>Example: Health Bar Per Player</summary>

```csharp
public class HealthBarUI
{
    // alternative approach: custom data store
    private readonly Dictionary<Player, PlayerData> _playerHealthBars = [];
    
    public void OnWaitingForPlayers()
    {
        _playerHealthBars.Clear();
    }

    public void OnPlayerRoleChanged(Player player, float maxHealth)
    {
        // Create unique canvas for this player
        DisplayCanvas canvas = DisplayCanvas.Create();

        // ... setup health bar UI ...

        // Spawn only to this player
        canvas.Spawn(player);

        _playerHealthBars[player] = new PlayerData
        {
            Canvas = canvas,
            MaxHealth = maxHealth
        };
    }

    public void OnPlayerLeft(Player player)
    {
        // Clean up this player's canvas
        if (_playerHealthBars.Remove(player, out PlayerData data))
        {
            data.Canvas.Destroy();
        }
    }

    public void UpdatePlayerHealth(Player player, float newHealth)
    {
        // Update only this player's health bar
        if (_playerHealthBars.TryGetValue(player, out PlayerData data))
        {
            data.HealthText.Value = $"{newHealth:F0} / {data.MaxHealth:F0}";
        }
    }
}
```

</details>

<details>
<summary>Multiple Players</summary>

If each player needs their own canvas instance:

```csharp
public void CreateUIForAllPlayers()
{
    foreach (Player player in Player.ReadyList)
    {
        // Create unique canvas for each player
        DisplayCanvas individualCanvas = DisplayCanvas.Create();

        // ... setup per-player content ...

        individualCanvas.Spawn(player);
    }
}
```

</details>

---

# Visibility Control

<details>
<summary>Show/Hide for All Observers</summary>

```csharp
// Show canvas to all observers
canvas.Show();

// Hide canvas from all observers
canvas.Hide();

// Set visibility with a bool
canvas.SetVisibility(true);  // Show
canvas.SetVisibility(false); // Hide
```

</details>

<details>
<summary>Show/Hide for Specific Player</summary>

```csharp
// Show to specific player
canvas.Show(player);

// Hide from specific player
canvas.Hide(player);

// Set visibility explicitly
canvas.SetVisibility(player, true);
canvas.SetVisibility(player, false);
```

</details>

<details>
<summary>Default Visibility</summary>

```csharp
// Canvas starts visible when constructed (default behavior)
canvas.DefaultVisibility = CanvasVisibility.Visible;

// Canvas starts hidden when constructed
canvas.DefaultVisibility = CanvasVisibility.Hidden;
```

</details>

<details>
<summary>Example: Toggle Scoreboard</summary>

```csharp
public class ScoreboardUI
{
    private DisplayCanvas _scoreboardCanvas;

    public void OnTabKeyPressed(Player player)
    {
        // Show scoreboard to this player only
        _scoreboardCanvas.Show(player);
    }

    public void OnTabKeyReleased(Player player)
    {
        // Hide scoreboard from this player only
        _scoreboardCanvas.Hide(player);
    }
}
```

</details>

---

# Canvas Events

[//]: # (TODO: rather inconvenient, maybe add a LabAPI event fired for all canvases, or per instance with Action<Player>)

<details>
<summary>OnPlayerCanvasConstructed</summary>

Called when a player successfully receives and constructs the canvas:

```csharp
canvas.OnPlayerCanvasConstructed += (connection) =>
{
    // Called when a player's canvas is ready
    // Useful for initialization tasks
    Debug.Log($"Canvas {canvas.Id} constructed for player {connection.connectionId}");
};
```

</details>

<details>
<summary>Example Usage</summary>

[//]: # (TODO: why not just send the data before spawning?)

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

</details>

---

# Common Patterns

<details>
<summary>Global UI Template</summary>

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
        _timerText.Value = secondsRemaining.ToString();
    }
}
```

</details>

<details>
<summary>Per-Player UI Template</summary>

```csharp
public class RoleDisplayUI
{
    private readonly Dictionary<Player, DisplayCanvas> _playerCanvases = [];

    public void OnWaitingForPlayers()
    {
        _playerCanvases.Clear();
    }

    public void OnRoleAssigned(Player, string roleName)
    {
        // Create canvas for this specific player
        DisplayCanvas canvas = DisplayCanvas.Create();

        // ... setup role display ...

        // Spawn ONLY to this player
        canvas.Spawn(player);

        _playerCanvases[player] = canvas;
    }

    public void OnPlayerLeft(Player player)
    {
        // Clean up this player's canvas
        if (_playerCanvases.Remove(player, out DisplayCanvas canvas))
        {
            canvas.Destroy();
        }
    }
}
```

</details>

---

# Next Steps

- [Element Reference](DisplayKit-ElementReference) - Complete canvas API documentation
- [Examples](DisplayKit-Examples) - See practical per-player and global canvas examples
