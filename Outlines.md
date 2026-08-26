# Outlines Effects

## Overview

A system designed to mark specific objects using a colored *outline* with a configurable thickness and additional properties.<br>
The system supports server-to-client synchronisation, allowing outline configuration and state to be synchronised properly.<br>
It also supports local outline creation for base-game functionality, such as highlighting the pickup currently being hovered over. As of version 15.0, this is the only outline spawned locally, all other outlines can be disabled or modified server-side via code.

![Outlines Intro](Images/outlines-intro.png)

## How it works

Each outlinable object has an `OutlineEffectController`, this controller is responsible for adding/removing/editing outlines by you to the associated object.<br>
For convenience, both base game and wrapper classes for players and pickups have extension methods `TryAddOutline(..)`, `TryRemoveOutline(..)` and so on.<br>
These allow you to add an outline without the need to get the controller from somewhere in the object's hierarchy.

### Adding outline

To a single player
```cs
OutlineEffect effect = new OutlineEffect(0, Color.yellow, 3, 0, true, false, modifiersList); // modifiers can be null of course, but more about these later

bool success = player.TryAddOutline(effect);
```


To multiple players
```cs
OutlineEffect effect = new OutlineEffect(0, Color.red, 5, 0, true, false, null);

foreach(Player player in Player.ReadyList)
{
	// We need to make new instances for each controller, see caution section below why!
	bool result = player.TryAddOutline(effect.Clone()); 

	// use result for whatever.. will fail if the player is not IFpcRole
}
```

> [!CAUTION]
> Do not add a single outline instance to multiple controllers, it will result in unintended behaviour.<br>
> Use `OutlineEffect::Clone()` or the copy constructor to give it to multiple controllers from 1 template you create.

> [!IMPORTANT]
> In some cases, adding an outline may require 1 frame delay if you attempt to give it right after spawning item/changing player role.<br>

### Removing outline
```cs
OutlineEffect effect = new OutlineEffect(0, Color.yellow, 3, 0, true, false, null);

player.TryAddOutline(effect);

// either remove by outline id

bool res = player.TryRemoveOutline(effect.OutlineId);

// or you can use the reference for the **player-specific** instance
res = player.TryRemoveOutline(myOutlineEffect);
```

## Properties

Each base outline has these properties:<br>
`OutlineId` - Server-created **unique** integer identifier for every outline instance, used to correctly sync, remove and edit outlines over the network.<br>
`TargetControllerNetworkId` - Network identifier of the controller that owns the outline. Used to ensure the outline is synchronised with the correct controller.<br>
`Priority` - Determines the outline's priority within the controller. Outlines with a higher priority take precedence. If multiple outlines have the same priority, the outline added first takes precedence.<br>
`OutlineColor` - Specifies the colour of the outline.<br>
`OutlineThickness` - Specifies the overall thickness of the outline.<br>
`StencilShrink` - How much the outline drawn will shrink into the model itself, making the outline more aggressive on body parts such as face, clothes and other sudden changes. Generally recommended to leave at 0.<br>
`SeeThroughWalls` - Determines whether the outline is rendered through walls. When enabled, this property also manages server-side role synchronisation, position distribution, and client-side culling required for correct rendering.<br>
`Fill` - Determines whether the model is filled in addition to rendering its outline.<br>
`Modifiers` - Read-only collection of modifiers initialised by the constructor. All modifiers in the collection are synchronised with the client.<br>

### Modifying outlines
Outline properties are synchronised only once during creation. To support dynamic client-side changes, we provide a modifier system that can update outline properties using values such as distance, health, or custom float values.<br>
## Implementations

### OutlineEffect
Basic outline implementation. The outline is visible to **all** players.

### RoleBasedOutlineEffect
Synchronizes outline visibility so that the effect is only visible to players with the specified `Role`.

### TeamBasedOutlineEffect
Allows developers to specify the target `Team` for outline visibility. 
Specific `Role` values within the `Team` can also be excluded. <br>
(This is, for example, used for SCP teammate outlines, as SCP-079 doesn't see outlines of his teammates)

## Modifiers
There are currently several modifiers available for dynamically modifying outline properties.<br>
Most modifiers are evaluated client-side by default.<br>
Modifiers that require network synchronization are evaluated using values synchronized through the network controller.

#### DistanceBasedOutlineModifier
The most basic modifier added to all base game outlines. 
Allows you to fade in and out the alpha colour of the outline based on the player's distance to the target.

> [!NOTE]
> Outlines are still rendered and are visible if you walk into the player/item model.
> This may cause a sudden spike in bright colour, and it is recommended to fade it out when close.

![Distance Modifier](Images/distance-modifier.mp4)

#### CurveBasedOutlineModifier
Modifier which changes based on an `AnimationCurve` evaluation based on the `NetworkTime.time` property.
Every property can be changed based on a curve, or left null to not be evaluated over time and set to a constant based on the outline property. The evaluation is done client-side.

> [!NOTE]
> AnimationCurves sent over the network are automatically set to loop behaviour by default.

![Curve Rainbow](Images/curve-rainbow.mp4)<br>

#### NetworkedCurveModifier
Modifier that is evaluated on the curve, but the evaluation is done via a synchronised value over the network controller by the server.

#### PlayerStatOutlineModifier
Subclass of `NetworkedCurveModifier` which automatically changes the value from 0-1f based on the specified player's `SyncedStatBase`.

## FAQ

Q: Can I put an outline on any networked object?<br>
A: Not now, unfortunately, but this is something we might look into in the future, as this system is likely to be used in future base-game features which may require it.

Q: Can I disable the currently implemented base-game outlines?<br>
A: Yes, all outlines except for the pickup when searching items are server-side, you are free to modify them as you wish!

Q: How performant is this system? Should I be concerned about performance?<br>
A: Server-side performance is completely fine, all it does is the server-updatable modifiers and sends them to clients if they need updating.
But we still recommend not putting outline on every object possible.

Q: Can I go beyond the value of 1 for colour properties?<br>
A: ![Outline Sun](Images/outline-sun.png)