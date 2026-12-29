# Mechanisms and platforms

This page describes two sections of [EDF files](26-edf.md): `Mech` and `Dynamic_AI_Properties`.
A mechanism is an entity that reacts to the player: an exit, a power-up gate, a whirlwind, a turret and others.
A platform is an entity that moves under the weight of the player.

## Class of a mechanism

The entries of the `Mech` section select the class. `Type` in the section exists only for five classes.

| Class | Value | Selected by |
|---|---|---|
| Exit | 135 | `ExitInfo`, if no entry before it selected a class |
| Power-up gate | 136 | `PowerUp` |
| Whirlwind | 137 | `Speed` or `Height` |
| Zoe (checkpoint) | 138 | `Laser` |
| Leaves | 144 | `Type: Leaves` |
| Turret | 145 | `Type: Turret` |
| Hazard | 146 | `Type: Hazard` |
| Booster ring | 148 | `Type: Booster` |
| Dragon statue | 149 | `StoneMRBs` or `Conversations` |
| Hub exit | 150 | `Type: HubExit` |
| Treasure chest | 151 | `KeyWorldFlag` |

The files also have `Type: Swirl`, `Zoe`, `Statue` and `TreasureChest` outside of the section. The game does not know these
words.

## Common entries

| Entry | Values | Description |
|---|---|---|
| `DetectionDist` | number | Distance in meters. The mechanism starts to react to the player. |
| `ActivationDist` | number | Distance in meters. The mechanism does its action. |
| `WorldFlag` | 2 numbers | [World flag](30-ai-states.md#world-flag): level and number |
| `INACTIVE` | | The mechanism does nothing until `WorldFlag` is set. Then it plays `ActiveClip`. |
| `INVISIBLE` | | The mechanism is hidden while it is inactive |
| `InactiveClip`, `ActiveClip` | number | Number of the animation in each state |

## Exits

| Entry | Values | Description |
|---|---|---|
| `TransitionInfo` | string | CNK file of the transition scene |
| `ExitInfo` | 2 or 3 strings | Level, name of the entry point in it, and optionally the name of a path. The player moves along the path into the exit. Example: `"THE_HUB.xxx" "HUB_F_DD_POINT"`. |
| `SAVE_ENTRY_POINT` | | If the player goes back to the hub through the menu, they arrive at the entry point of this exit. The keyword has another meaning in a hub exit. |

If the level in `ExitInfo` is the current level, the level does not change: the player goes to the entry point immediately. Such
an exit has no `TransitionInfo`.

A hub exit works like an exit, but it is closed until its world flag is set. With `SAVE_ENTRY_POINT`, a hub exit is a whirlwind
that lifts the player, and it is hidden while it is closed.

## Power-up gates

The power-up starts when the player goes through the plane of the gate within `ActivationDist`.

| Entry | Values | Description |
|---|---|---|
| `PowerUp` | word | `Flight`, `Super_Flame`, `Super_Speed`, `Invincibility`, `Challenge`, `SuperFireChallenge` |
| `PowerUpTime` | number | Time in seconds. A bar shows it. |
| `FirstWorldFlag`, `LastWorldFlag` | 2 numbers each | Challenges: range of world flags, one for each target |
| `Script` | string | Challenges: [conversation script](31-conversation-scripts.md) when the player wins |

A challenge sets all flags of the range when it starts. The player wins when all of them are off. If the time ends or the
player dies, the game turns all of them off and the challenge can start again.
`SuperFireChallenge` also gives the super flame.

## Whirlwinds

| Entry | Values | Description |
|---|---|---|
| `Speed` | number | Upward speed in meters per second |
| `Height` | number | Height in meters. The model is scaled by this value; it is 33 meters high at scale 1. |
| `Radius` | number | Radius in units. The player is lifted if they are within this distance in X and in Z. |
| `Direction` | number | Heading in degrees at which the player leaves the whirlwind |

The whirlwind catches the player only below half of its height.

## Zoe

| Entry | Values | Description |
|---|---|---|
| `Laser` | section | Lightning to the player: `Geometry_File` (effect) and `Node` (start node) |
| `Script` | string | Conversation script before the first use |

When the player is within `ActivationDist`, the game saves the position as the new entry point.

## Dragon statues

| Entry | Values | Description |
|---|---|---|
| `StoneMRBs` | 4 strings | Models of the stones: bubble, ice, electricity, wing shield |
| `Conversations` | 4 strings | Conversation scripts in the same order |

If the player has one of the stones in the inventory, the statue takes it, runs the script and gives the breath.

## Treasure chests

| Entry | Values | Description |
|---|---|---|
| `KeyWorldFlag` | 2 numbers | World flag of the used key. It identifies the key in the inventory. |
| `WorldFlag` | 2 numbers | World flag of the opened chest |

If the player has the key, the chest takes it, opens and releases a dragonfly.

## Hazards

A hazard moves forward and backward on a path. It hurts the player on contact.

| Entry | Values | Description |
|---|---|---|
| `HazardSpline` | string | Name of the path |
| `HazardSpeed` | number | Speed of the phase in radians per second. Position on the path (0 to 1) = cos²(`HazardSpeed` × time). |
| `HazardRadius` | number | Part of the path (0 to 1) at each end in which the model of that end plays its animation and its sound |
| `Geometry_File`, `AGRFile` | string | Model and animations of the objects at the two ends |

An end object also hurts the player, at a distance of less than 173 units. A hazard without a collision shape hurts the player
at a distance of less than 200 units.

## Booster rings

| Entry | Values | Description |
|---|---|---|
| `PowerUpTime` | number | Duration of the super speed in seconds |
| `ActivateTimeAttack`, `ActivateRace` | | The ring is active in this mode of a [speedway](29-minigames.md#speedways) |

## Leaves and turrets

Leaves play animation 1 if the player moves or lands within `DetectionDist`, and animation 0 at other times.

A turret has no entries of its own. The player presses the action button near it, walks to it and aims it. The breath fires it.

## Platforms

`Dynamic_AI_Properties` describes the movement of an entity of type `Dynamic_AI`.

| Entry | Values | Description |
|---|---|---|
| `Type` | word | `NONE` (0) or `Walkable` (1) |
| `Spyro_Weight` | number | Weight of the player |
| `Platform_Physics` | section | Movement of one platform. Maximum 16. |
| `Spring_Physics` | section | Connection of two platforms. Maximum 16. |

The first `Platform_Physics` section is for the node `walkable_surface_A` of the model, the second for `walkable_surface_B`,
and so on. The first spring connects the first and the second platform, the second spring the second and the third, and so on.

### Platform_Physics

| Entry | Description |
|---|---|
| `Platform_Type` | `NONE` (0), `Bouncy` (1) or `Wobble` (2). Only `Bouncy` moves. |
| `Platform_Weight` | Weight while the player is not on the platform |
| `Translation_Stiffness`, `Translation_Friction` | Spring and damping of the vertical movement |
| `Rotation_Stiffness_X_Axis`, `Rotation_Friction_X_Axis` | The same for the rotation about X. Also for `Y` and `Z`. |

The game calculates the vertical movement 60 times per second:

```
v = v + force - stiffness * x - friction * v
x = x + v
```

`x` is the displacement in units and `force` is the negative weight plus the forces of the springs. The platform comes to rest
at `x` = −weight / stiffness. If the stiffness is 0, the platform does not move vertically.

The rotation follows the same rule in degrees. Its torque is the cross product of the vector (0, 0.0003 × `Spyro_Weight`, 0) and
the position of the player relative to the platform. An axis with stiffness 0 does not turn.

### Spring_Physics

| Entry | Description |
|---|---|
| `Pull_Force_X`, `Pull_Force_Y`, `Pull_Force_Z` | Pulls the two platforms together if they are farther apart than at rest |
| `Push_Force_X`, `Push_Force_Y`, `Push_Force_Z` | Pushes them apart if they are nearer than at rest. No file uses it. |
| `Twist_Force` | Turns the platforms back to their rest angle, per degree |
| `Pull_Friction_X`, `Pull_Friction_Y`, `Pull_Friction_Z` | Not used |
| `Push_Friction_X`, `Push_Friction_Y`, `Push_Friction_Z` | Not used |
| `Twist_Friction` | Not used |

The force is the entry × (distance − rest distance) / rest distance × the direction component. The game measures the rest distance and
the rest angle in the first 5 updates.

### Example

From `jj_platforms_1.edf`:

```
Dynamic_AI_Properties
{
    Type: Walkable
    Spyro_Weight: 1.0
    Platform_Physics
    {
        Platform_Type: Bouncy
        Platform_Weight: 0.0
        Translation_Stiffness: 0.025
        Translation_Friction: 0.01
        Rotation_Stiffness_X_Axis: 0.02
        Rotation_Friction_X_Axis: 0.01
        Rotation_Stiffness_Z_Axis: 0.02
        Rotation_Friction_Z_Axis: 0.01
    }
}
```

The platform sinks 1 / 0.025 = 40 units under the player.

## Unknown

See [Appendix D](D-unknown.md#edf-files).
