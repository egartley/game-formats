# Movement of a state

A [state](24-states.md) has 9 movement values and three flag words. Together they give the *wanted speed* of the object,
its direction, its jumps and its attacks. [Movement and collision](61-movement.md) then moves the object.

A value has an effect only if a flag that uses it is set. The object looks along its positive z axis.

## Values

s16[9] at offset 0x1C of the state.

| Value | Offset | Name | Description | Used with | States |
|---|---|---|---|---|---|
| 0 | 0x1C | forward | Speed forward. Negative = backward. | Forward, launch | 995 |
| 1 | 0x1E | friction | See [Friction](61-movement.md#friction). 0x1000 = normal. | Always | 4068 |
| 2 | 0x20 | damage | Health that the attack removes | Attack | 217 |
| 3 | 0x22 | up | Speed up, height of a jump, or strength of the hover movement | Up, launch, hover | 463 |
| 4 | 0x24 | target | [Object reference](34-variables.md#object-references), or number of a [path](35-camera.md#paths) | Turn to an object, jump to an object, path | 591 |
| 5 | 0x26 | side | Speed along the x axis. On a path: first point, or largest angle. | Sideways, path | 107 |
| 6 | 0x28 | range | Distance from the path | Path | 31 |
| 7 | 0x2A | hit_event | Event of the object that the attack hits | Attack | 42 |
| 8 | 0x2C | own_hit_event | Event of this object when an attack hits it | Victim | 16 |

"States" is the number of states in which the value is not 0.

### Units

| Use | Unit |
|---|---|
| Wanted speed (values 0, 3 and 5) | World units for each 1/60 second. A value of 20 moves the object 40 in each tick. |
| Hover, rise and swing (value 3) | World units for each tick |
| Launch (values 0 and 3) | World units for each tick. The height of a jump is in world units. |

### Values from variables

If a value is positive and flag 4000 or 2000 is set in it, the game reads it from a level variable.
The number of the variable is `value & 0x1FFF`.

| Value | Use | Result |
|---|---|---|
| 0, 3, 5 | Wanted speed | L[n], signed |
| 0, 3 | Launch, flag 4000 | L[n] × 4 |
| 3 | Height of a jump, flag 4000 | L[n] × 16 |
| 0, 3 | Launch and height of a jump, flag 2000 | L[n] × speed factor. [Action](33-actions.md) 58 sets the factor. |
| 1 | Friction, only flag 4000 | L[n] × 32 |
| 4 | Path | L[n] |
| 6 | Range | L[n] × 16 |

In 10 states of `WFFC01` the friction is 0x7D00. Flag 4000 is set in this value, so the game reads memory after the variables.
Probably the author meant 32000 (guess).

## Start of a state

These flags have an effect one time, when the state starts.

| Word | Flag | Description | States |
|---|---|---|---|
| flags_0 | 8 | Launch: add `forward` to the speed, in the direction of the object. Without flag 10, also add `up` upward. | 139 |
| flags_0 | 10 | Jump to the height `up`. Replaces the vertical speed. | 169 |
| flags_0 | 4000 | With 8, 10 or one of the next two flags: turn to `target` immediately | 198 |
| flags_1 | 4000 | Turn to the object that touched this object last | 29 |
| flags_1 | 100000 | Jump to an object, see below | 34 |
| flags_1 | 800 | Permits the jump in the air | 98 |
| flags_2 | 10 | During the jump, the object turns its front down until it points straight down | 4 |

- Flags 8 and 10 of `flags_0` and flags 4000 and 100000 of `flags_1` have no effect if the object is in the air
  (flag 1, 20 or 400 in `status_0`). Flag 800 clears these bits first.
- A launch releases the object from its parent. If the object hung on an object with flag 10000 in `flags_0`, it keeps the
  speed of the parent's reference node for one tick.

### Jump

`speed = sqrt(80 × height + 100) / 2 + 5`, in units for each tick. With a gravity of 10 for each tick, the object rises to `height`.

### Jump to an object

The game calculates the speed that moves the object to the middle of `target`.
The highest point of the jump is `up` above that middle. If the object is already higher than this point, it jumps `up` higher.
If the game does not find `target`, the object starts with the speed `forward` and `up`.

Flag 100 in `flags_2` includes the speed of the target in the calculation. No file uses it.

## Wanted speed

The game calculates the wanted speed again in each tick, in the axes of the object, and turns it with the object.

| Word | Flag | Description | States |
|---|---|---|---|
| flags_0 | 1 | Stand: the wanted speed and the speed are 0. The object does not turn. The other flags of this table have no effect. | 4133 |
| flags_0 | 2 | Move `forward` | 613 |
| flags_0 | 400000 | Move `forward`, also without the stick | 67 |
| flags_0 | 800 | Move `up`. With stick control, in proportion to the stick. | 35 |
| flags_0 | 20000000 | Hover, see below | 31 |
| flags_0 | 8000 | Rise and swing, see below | 40 |
| flags_0 | 800000 | Use speed, gravity and collision. Without it, the object moves exactly by the wanted speed, through everything. | 2799 |
| flags_1 | 10000 | Move `side` along the x axis | 80 |
| flags_1 | 80000000 | [Stick control](#stick-control) | 657 |

### Hover

- The object stays at a height above the ground. The height is a field of the object: 500, or the value of
  [object action](33-actions.md#object-actions-op-55) 0C.
- In each tick the object moves by 1/64 of the difference, at most `up`. If there is no ground less than 100 below that height, it sinks by `up`.
- It also gets a vertical speed that changes from `up` / 2 upward to `up` / 2 downward in 64 ticks, and then starts again.
- With flag 200000 in `flags_1` it does not measure the ground.

### Rise and swing

The object hangs below a point that is 200 above it. It rises with `up`, and the stick tilts it around this point.
The players use it, and one other object in `MGCR01`.

### Speed in the air

On the ground, friction moves the speed to the wanted speed. In the air the speed does not change, except in these cases.
The table gives the part of the difference that goes away in each tick. A later row has priority.

| Condition | x, z | y |
|---|---|---|
| Stick control, and the object is in a jump (flag 1 in `status_0`) | 1/4 | 0 |
| `flags_0` 80000000 (341 states) | 1/4 | 1/2 |
| `flags_0` 400 or 02000000, `flags_1` 20000 | 1 | 1 |
| Rise and swing | 1/512 | 1/8 |
| The object floats (flag 4000 in `status_0`) | 1/4 | 1/4 |
| `flags_2` 1 | 1/8 | 1/8 |
| `flags_2` 8 | 1/16 | 1/16 |
| `flags_0` 200 or 800 | 1/2 | 1/2 |
| `flags_0` 20000000 | 1/16 | 1/16 |

Flag 80000000 in `flags_0` also switches gravity off. It is the flag of objects that fly.

## Direction

| Word | Flag | Description | States |
|---|---|---|---|
| flags_0 | 1000 | Turn to `target` | 342 |
| flags_0 | 2000 | Turn away from `target` | 18 |
| flags_0 | 4000 | With 1000 or 2000: turn immediately | 198 |
| flags_0 | 04000000 | Turn to a random direction, after a random time of at most 512 ticks | 6 |
| flags_1 | 20 | With 1000 or 2000: use the turn speed, see below | 96 |
| flags_1 | 10 | Turn to the camera | 219 |
| flags_1 | 80 | At a wall, turn to the direction of the speed. If the object stopped, turn 0x1E in each tick. | 23 |
| flags_1 | 200000 | Also turn up and down to `target` (only with 1000). Do not turn back to upright. | 18 |
| flags_1 | 4 | Stand at a right angle to the ground | 175 |

- The object turns by a part of the remaining angle in each tick: 1/64, or 1 / 2^(n + 2) with flag 20.
  `n` is the turn speed (op 1D of the [object](23-objects.md#behavior)), and 2 if that is 0.
- If the angles x and z are not 0, the object slowly turns back to upright. Flags 4 and 200000 in `flags_1` prevent this.

### Path

| Word | Flag | Description | States |
|---|---|---|---|
| flags_1 | 100 | Follow the path `target` from point `side`. The object looks at a point on a curve through the path points. When the object is less than `range` from it, the point moves on. `forward` with flag 2 gives the speed. | 7 |
| flags_1 | 80000 | Stay near the path `target`, at most `range` from it. The object looks in the direction of the path. | 19 |
| flags_2 | 200 | With 80000: the object can turn away from the direction of the path by at most `side`. If it is more than `range` / 2 from the path, the angle to the outer side becomes smaller. | 9 |
| flags_2 | 400 | With 80000: also for the height and the angle x | 4 |
| flags_2 | 2000 | Lean into a curve, at most 45° | 10 |

`WRBIKE01` uses flag 80000 for its race: the range is 3000, and the largest angle is 42°.

## Stick control

Flag 80000000 in `flags_1`. Only the players use it.

- The object turns to the direction of the stick, relative to the camera, by 1/4 of the remaining angle in each tick.
- `speed = forward × stick / 128 × (180° − angle) / 180°`. `angle` is the angle that the object still has to turn. `stick` is at most 128.
- The object leans into the turn, unless flag 4 is set in `flags_1`.

| Word | Flag | Description | States |
|---|---|---|---|
| flags_1 | 04000000 | The stick selects the step of the transition: the first state if `stick` is less than 120, else the second. Used to walk and run. | 72 |
| flags_1 | 08000000 | The stick controls the speed of the animation | 91 |

### Special controls

| Word | Flag | Description | States | Archive |
|---|---|---|---|---|
| flags_2 | 1 | Swim. The object stays below the surface of the water, without gravity. | 11 | `WLUW01` |
| flags_2 | 2 | With 1: dive. The stick turns the object in all directions. | 8 | `WLUW01` |
| flags_2 | 4 | With 1: turn the front up, at most 45° | 1 | `WLUW01` |
| flags_2 | 8 | The stick turns the object around all axes (guess: a sled in the air) | 4 | `WRSX01` |
| flags_2 | 80 | Bicycle: the stick leans the object, and the lean turns it. The angle x follows the ground. | 6 | `WRBIKE01` |

## Attack

An attack hits only objects with flag 80 in `flags_0`.

| Word | Flag | Description | States |
|---|---|---|---|
| flags_0 | 40000 | Attack the players | 47 |
| flags_0 | 80000 | Attack other objects | 163 |
| flags_0 | 01000000 | Hit the objects that this object touches | 61 |
| flags_0 | 200000 | With 01000000: also use the sphere, see below | 123 |
| flags_0 | 40000000 | Also hit objects on a line of 1000 along the z axis of the reference node | 3 |

- Without 01000000, or with 200000, the attack is a sphere with a radius of 125 around the reference node of the animation.
- An attack removes `damage` from the health of the victim and gives it `hit_event`.
- Flag 200 in `flags_0` of the victim object: it gets the event of a hit, also when it has no health.

### Victim

The state of the victim must permit the hit.

| Word | Flag | Description | States |
|---|---|---|---|
| flags_0 | 10000 | A player can hit this object | 278 |
| flags_1 | 8 | Other objects can hit this object | 1881 |
| flags_1 | 8000 | An object that lands on this object hits it, with the `damage` of its state | 1 |
| flags_1 | 10000000 | An object that lands on this object does not stand on it. It gets flag 8 in `status_1`. | 210 |

A hit starts the first of these transitions that the victim has:

1. Event `own_hit_event` of the victim's state
2. Event `hit_event` of the attacker's state
3. Event 3

If the victim has no health after the hit, event 4 starts. If it does not have a transition for event 4, event 1 starts.

## Contact with other objects

| Word | Flag | Description | States |
|---|---|---|---|
| flags_0 | 80 | When the object is on the ground, the next state of the transition starts | 189 |
| flags_0 | 100 | Take hold of an object with flag 10000 in `flags_0`, if the object touches it | 262 |
| flags_0 | 200 | Hold on to that object and move along its x axis, to 75 from its ends. The ends set the bits 1 and 2 of condition 42. | 313 |
| flags_0 | 08000000 | Take hold of an object with flag 4000 in `flags_0` in front of this object, to push it | 109 |
| flags_1 | 20000000 | Look for such an object. Sets 100000 in `status_0`. | 95 |
| flags_1 | 2000 | Move through objects that have flag 10000000 in `flags_0` | 5 |

## Not used

The code has these flags, but no file uses them.

| Word | Flag | Description |
|---|---|---|
| flags_0 | 20, 40 | Pick up an object. Release it. |
| flags_1 | 2 | Look for an object to pick up. Sets 200000 in `status_0`. |
| flags_1 | 40 | The direction is at most `range` × 32 from the direction of the camera |
| flags_1 | 400 | Turn by at most the turn speed in each tick |
| flags_1 | 200 | The look-around view can start (guess) |
| flags_1 | 40000 | Release the object that it carries, with a different status flag |
| flags_1 | 800000 | [Zones](23-objects.md#zones) test this object |
| flags_2 | 20 | Limits the speed to `range` × 16 |
| flags_2 | 20000 | No shadow |

## Example

State 3 of an object in `WFFC01` that jumps to object 298:

```
flags_0     00800000    speed, gravity and collision
flags_1     00100000    jump to an object
friction    0x7D00
up          0x64        100 above the middle of the target
target      0x12A       object 298
```

## Unknown

See [Appendix D](D-unknown.md#level-script).
