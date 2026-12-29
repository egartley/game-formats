# Camera

This page describes the camera command, op 5F of [behavior lists](30-behavior.md), and the paths that cameras and objects use.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | flags | See Flags |
| 0x04 | u32 | a | Position x, or camera number |
| 0x08 | u32 | b | Position y, or a signed value |
| 0x0C | u32 | c | Position z, [object reference](34-variables.md#object-references), or path id |

## Modes

In each tick, the game uses the first mode in this table that is active.

| Mode | Active | Camera |
|---|---|---|
| Fixed | The position or the target is fixed | See Fixed position and target |
| Angle | Flag 100 was used | Stands at an angle of the world around the player |
| Path | A path is set | Moves along a path with the player |
| Follow | Always | Follows the player and avoids walls |

## Flags

### Fixed position and target

One command can have more than one of these flags. They change the current camera.

| Flag | Description |
|---|---|
| 1 | Fix the position of the camera at the point |
| 2 | Fix the target, the point at which the camera looks |
| 4 | Release the position. Ignored with flag 1. |
| 8 | Release the target. Ignored with flag 2. |
| 20 | With 1 or 2: when the camera is free again, it continues from this point. Without 20, it returns to the last point before it was fixed. |
| 40 | With 1 or 2: only for one tick |
| 20000000 | Move to the fixed points in steps of 1/4 of the distance in each tick. Stays on until the camera is free. |
| 80000000 | The point is the position of object `c` at this time. If the object does not exist, the command does nothing. |

Without flag 80000000, the point is `a`, `b`, `c`. The game uses the low 16 bits of each, signed.

- If only the position is fixed, the target is 400 above the player.
- If only the target is fixed, the camera stays where it is.

### Settings

A command can use only one of these flags. If there are more, the game uses the first one in this table.
`a` is the number of the camera: 0, or 1 for the second camera of a game with two players.

| Flag | Description |
|---|---|
| 400 | Use path `c` with distance `b`. `c` = 0: leave the path. If the path does not exist, nothing changes. |
| 800 | Path distance = `b` |
| 1000 | Path height = `b` |
| 2000 | Path flags = `b` |
| 4000 | The path mode follows object `b`, or the player if `b` is 0. No file uses it. |
| 8000 | Near distance = `b` |
| 10000 | Side force = `b`. No file uses it. |
| 20000 | Height = `b` |
| 40000 | Height tolerance = `b`. No file uses it. |
| 80000 | Set a value that the game does not use. No file uses it. |
| 200000 | Target height = `b` |
| 400000 | Radius = `b`. No file uses it. |
| 800000 | Wall force = `b`. No file uses it. |
| 1000000 | Start force = `b`. No file uses it. |
| 2000000 | Corner force = `b`. No file uses it. |
| 4000000 | Damping = `b` |
| 8000000 | Distance = `b` |
| 10000000 | Put the current camera behind the active player |
| 100000 | Set all follow values of the current camera to their defaults |
| 80 | End the fixed mode and the angle mode. No file uses it. |
| 100 | Start the angle mode with angle `b` |

Flag 40000000 sets (`b` ≠ 0) or clears (`b` = 0) flag 80000 of camera `a`. No file uses it.
Flag 10 has no effect.

### Follow values

| Value | Default | Description |
|---|---|---|
| Distance | 1200 | Distance between the camera and the player. Also used in the angle mode. |
| Near distance | 200 | If the camera is above its target and nearer than this without y, it moves to the side |
| Side force | 20 | Force of this movement |
| Height | 300 | Height of the camera above the player |
| Height tolerance | 50 | The camera corrects its height only if the error is larger than this |
| Target height | 300 | Height of the target above the player. 150 while the player is attached to an object. |
| Radius | 300 | Distance that the camera keeps from walls |
| Wall force | 10 | Force along a wall that hides the player |
| Start force | 10 | Force after the camera starts again behind the player |
| Corner force | 15 | Force around the edge of a wall |
| Damping | 400 | Part of the speed that the camera loses in each tick, / 0x1000 |

## Paths

A path is a [placed object](23-objects.md) with flag 40 in `flags_1`. The id of the object is the number of the path.

- When the level starts, the game plays the animation of [kind](22-resources.md#kinds) 19 and then removes the object.
- The position of the reference node in each frame is one point of the path. The unit is the unit of the world.
- A path is closed: the first point follows the last point.
- Camera commands use paths, and [states](25-state-movement.md#path) use paths to move objects.
- The states of `WRSX01` read the number of path 87 from L[168]. No command or state uses the paths 88, 89 and 91 of this archive.

In the path mode, the game finds in each tick the position on the path that is nearest to the player. It can be between two points.

| Value | Description |
|---|---|
| Path distance | Distance along the path from the nearest position to the camera. Positive = in the direction of the later points. |
| Path height | Without path flags 1 and 20: added to the y of the target. Negative = up. |

Without path flags, the camera looks at the nearest position, not at the player.

### Path flags

| Flag | Description |
|---|---|
| 1 | The target is the position of the player |
| 2 | No effect |
| 4 | Without flags 1 and 20: the camera is at the nearest position and looks to the side of the path. With flag 1: only the first part. No file uses it. |
| 8 | As 4, but to the other side |
| 10 | With 1 or 20: subtract the path height from the y of the target. No file uses it. |
| 20 | As 1, but without flag 10 the y of the target does not change. No file uses it. |
| 80 | The path distance changes by 10 in each tick, not immediately |
| 100 | The path height changes by 10 in each tick, not immediately. No file uses it. |
| 200 | Only for one tick. The camera leaves the path if no command sets this flag again. |

## Example

A [zone](23-objects.md#zones) of `WDIPP01`. While player 1 is in the zone, the camera moves 1500 in front of the player on path 431 and looks at the player:

```
if the camera path is not 431:
    5F  00 04 00 00  00 00 00 00  DC 05 00 00  AF 01 00 00    path 431, distance 1500
    5F  00 20 00 00  00 00 00 00  01 02 00 00  00 00 00 00    path flags 201
    5F  00 10 00 00  00 00 00 00  E8 03 00 00  00 00 00 00    path height 1000
always:
    5F  00 20 00 00  00 00 00 00  01 02 00 00  00 00 00 00    path flags 201, again in each tick
```

## Unknown

See [Appendix D](D-unknown.md#behavior).
