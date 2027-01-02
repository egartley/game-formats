# Cameras

The game has one camera at a time. It is an object of one of the kinds below. The kind is not in the files:
the code of the players, of the objects and of the [trigger scripts](25-trigger-scripts.md) selects it. This page gives the links to the game data.

## Kinds

| Kind | Name in the executable | Selected by |
|---|---|---|
| 0 | Camera | Start of the game, before a level is ready (guess) |
| 1 | Follow | Normal camera behind the player. Instruction 58. |
| 2 | Scan | The player looks around: state 15 |
| 3 | FirstPerson | View of the character: states 32, 33 and 74 |
| 4 | PoleGrab | Pole Spin: state 30 |
| 5 | Fixed | Instruction 59. The camera stands at the first point of a path and looks at the second point. |
| 6 | PathFollow | The map has both paths 0B000041 and 0B000042. See Camera on a path. |
| 7 | PathDrag | A trigger type that is not in the game |
| 8 | Cutscene | A [camera command](31-script-commands.md#camera-type-a) in a cutscene |
| 9 | Fall | The player has fallen out of the level |
| 10 | Cannon | Spyro is in a cannon |
| 11 | BallGadgetFollow | Ball gadget |
| 12 | NPC | The player talks to a character. It shows the player and the character. Instruction 66. |
| 13 | Boss | Fights against Gnasty Gnorc, Ineptune, Red and Mecha-Red |
| 14 | | The kind that the game used before the current one |
| 15 | Tunnel | Levels of Sparx |
| 16 | Rocket | Shows an object for some time, such as a firework. HintCamera uses it too. |
| 17 | OnBallGadgetPad | The player stands on the pad of the ball gadget |

A new camera starts at once, or it starts at the position of the old one and moves to its own.

## Rules

### Camera on a path

If a map has the paths 0B000041 and 0B000042, the game uses the kind 6 from the start. The camera moves along 0B000041. The second path
has the points that belong to it, at which the camera looks (guess). Only the test level `playroom.edb` has these paths.

### End of a cutscene

The [event](31-script-commands.md#events) 1600003F says what the camera does after the cutscene. The first value has these flags:

| Flag | Description |
|---|---|
| 1 | With flag 2: the camera moves from its last position to the player. Without it, it is there at once. |
| 2 | The normal camera comes back. Without it, the camera before the cutscene comes back. |
| 4 | With flag 2: the second value is used. It is the time in seconds of a special movement at the start of the normal camera (guess). |

Most cutscenes have 3. Many of them have a second value too, but without flag 4 the game does not use it.

### Shaking

A shake has four values: the time of one cycle in seconds, the size, the duration in steps of 1/60 second, and the start angle in radians.
The camera moves in a sine curve. The size decreases to 0 in a straight line during the duration.

- The event 1600001F has these four values in this order.
- A CameraShaker trigger (41000186) has the value 0 for the duration in units of 20 steps, and the value 1 for the size in units of 0.35. One cycle has 0.15 seconds.
  Only `realm1b.edb` has one: 2.0 and 1.0.

The size also sets the strength of the vibration of the controller: size × 256, at most 255.

### HintCamera, 4100017E

No file has this trigger. The code reads the values 0 (path for the camera), 1 (limited to 1.0 to 50.0), 2 (limited to 5.0) and 3 (time in seconds at the end, limited to 10.0).
When the player is less than 5.0 away, the camera leaves the player and moves along the path.

## Unknown

See [Appendix D](D-unknown.md#movement-and-cameras).
