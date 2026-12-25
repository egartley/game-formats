# Camera

This page describes the camera command, op 5F of [behavior lists](30-behavior.md), and the paths that cameras and objects use. The files have 485 camera commands.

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

| Flag | Description | Count |
|---|---|---|
| 1 | Fix the position of the camera at the point | 99 |
| 2 | Fix the target, the point at which the camera looks | 70 |
| 4 | Release the position. Ignored with flag 1. | 58 |
| 8 | Release the target. Ignored with flag 2. | 41 |
| 20 | With 1 or 2: when the camera is free again, it continues from this point. Without 20, it returns to the last point before it was fixed. | 55 |
| 40 | With 1 or 2: only for one tick | 28 |
| 20000000 | Move to the fixed points in steps of 1/4 of the distance in each tick. Stays on until the camera is free. | 2 |
| 80000000 | The point is the position of object `c` at this time. If the object does not exist, the command does nothing. | 167 |

Without flag 80000000, the point is `a`, `b`, `c`. The game uses the low 16 bits of each, signed.

- If only the position is fixed, the target is 400 above the player.
- If only the target is fixed, the camera stays where it is.

### Settings

A command can use only one of these flags. If there are more, the game uses the first one in this table.
`a` is the number of the camera: 0, or 1 for the second camera of a game with two players.

| Flag | Description | Count |
|---|---|---|
| 400 | Use path `c` with distance `b`. `c` = 0: leave the path. If the path does not exist, nothing changes. | 48 |
| 800 | Path distance = `b` | 20 |
| 1000 | Path height = `b` | 37 |
| 2000 | Path flags = `b` | 57 |
| 4000 | The path mode follows object `b`. 0 = the player. | 0 |
| 8000 | Near distance = `b` | 2 |
| 10000 | Side force = `b` | 0 |
| 20000 | Height = `b` | 15 |
| 40000 | Height tolerance = `b` | 0 |
| 80000 | Set a value that the game does not use | 0 |
| 200000 | Target height = `b` | 7 |
| 400000 | Radius = `b` | 0 |
| 800000 | Wall force = `b` | 0 |
| 1000000 | Start force = `b` | 0 |
| 2000000 | Corner force = `b` | 0 |
| 4000000 | Damping = `b` | 2 |
| 8000000 | Distance = `b` | 25 |
| 10000000 | Put the current camera behind the active player | 3 |
| 100000 | Set all follow values of the current camera to their defaults | 3 |
| 80 | End the fixed mode and the angle mode | 0 |
| 100 | Start the angle mode with angle `b` | 4 |

Flag 40000000 sets (`b` ≠ 0) or clears (`b` = 0) flag 80000 of camera `a`. No file uses it.
Flag 10 is in 51 commands and has no effect.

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
- The files have 33 paths in 12 archives. Camera commands use 15 of them, and [states](25-state-movement.md#path) use 15 to move objects.
  One of these is path 87 of `WRSX01`: the states read its number from L[168]. The other 3 are also in `WRSX01`.

In the path mode, the game finds in each tick the position on the path that is nearest to the player. It can be between two points.

| Value | Description |
|---|---|
| Path distance | Distance along the path from the nearest position to the camera. Positive = in the direction of the later points. |
| Path height | Without path flags 1 and 20: added to the y of the target. Negative = up. |

Without path flags, the camera looks at the nearest position, not at the player.

### Path flags

| Flag | Description | Commands |
|---|---|---|
| 1 | The target is the position of the player | 25 |
| 2 | No effect | 32 |
| 4 | Without flags 1 and 20: the camera is at the nearest position and looks to the side of the path. With flag 1: only the first part. | 0 |
| 8 | As 4, but to the other side | 4 |
| 10 | With 1 or 20: subtract the path height from the y of the target | 0 |
| 20 | As 1, but without flag 10 the y of the target does not change | 0 |
| 80 | The path distance changes by 10 in each tick, not immediately | 20 |
| 100 | The path height changes by 10 in each tick, not immediately | 0 |
| 200 | Only for one tick. The camera leaves the path if no command sets this flag again. | 24 |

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
