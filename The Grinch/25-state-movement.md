# Movement of a state

A [state](24-states.md) has 9 movement values and three flag words. Together they give the *wanted speed* of the object,
its direction, its jumps and its attacks. [Movement and collision](61-movement.md) then moves the object.

A value has an effect only if a flag that uses it is set. The object looks along its positive z axis.

## Values

s16[9] at offset 0x1C of the state.

| Value | Offset | Name | Description | Used with |
|---|---|---|---|---|
| 0 | 0x1C | forward | Speed forward. Negative = backward. | Forward, launch |
| 1 | 0x1E | friction | See [Friction](61-movement.md#friction). 0x1000 = normal. | Always |
| 2 | 0x20 | damage | Health that the attack removes | Attack |
| 3 | 0x22 | up | Speed up, height of a jump, or strength of the hover movement | Up, launch, hover |
| 4 | 0x24 | target | [Object reference](34-variables.md#object-references), or number of a [path](35-camera.md#paths) | Turn to an object, jump to an object, path |
| 5 | 0x26 | side | Speed along the x axis. On a path: first point, or largest angle. | Sideways, path |
| 6 | 0x28 | range | Distance from the path | Path |
| 7 | 0x2A | hit_event | Event of the object that the attack hits | Attack |
| 8 | 0x2C | own_hit_event | Event of this object when an attack hits it | Victim |

### Units

| Use | Unit |
|---|---|
| Wanted speed (values 0, 3 and 5) | World units for each 1/60 second. A value of 20 moves the object 40 in each tick. |
| Hover, rise and swing (value 3) | World units for each tick |
| Launch (values 0 and 3) | World units for each tick. The height of a jump is in world units. |

### Values from variables

If a value is positive and flag 4000 or 2000 is set in it, the game reads it from a level variable.
The number `n` of the variable is `value & 0x1FFF`.

| Value | Use | Result |
|---|---|---|
| 0, 3, 5 | Wanted speed | `L[n]`, signed |
| 0, 3 | Launch, flag 4000 | `L[n] × 4` |
| 3 | Height of a jump, flag 4000 | `L[n] × 16` |
| 0, 3 | Launch and height of a jump, flag 2000 | `L[n] × speed factor`. [Action](33-actions.md) 58 sets the factor. |
| 1 | Friction, only flag 4000 | `L[n] × 32` |
| 4 | Path | `L[n]` |
| 6 | Range | `L[n] × 16` |

In some states of `WFFC01` the friction is 0x7D00. Flag 4000 is set in this value, so the game reads memory after the variables.
The number is 32000, which is probably the intended friction (guess).

## Start of a state

These flags have an effect one time, when the state starts.

| Word | Flag | Description |
|---|---|---|
| flags_0 | 8 | Launch: add `forward` to the speed, in the direction of the object. Without flag 10, also add `up` upward. |
| flags_0 | 10 | Jump to the height `up`. Replaces the vertical speed. |
| flags_0 | 4000 | With 8, 10 or one of the next two flags: turn to `target` immediately |
| flags_1 | 4000 | Turn to the object that touched this object last |
| flags_1 | 100000 | Jump to an object, see below |
| flags_1 | 800 | Permits the jump in the air |
| flags_2 | 10 | During the jump, the object turns its front down until it points straight down |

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

## Wanted speed

The game calculates the wanted speed again in each tick, in the axes of the object, and turns it with the object.

| Word | Flag | Description |
|---|---|---|
| flags_0 | 1 | Stand: the wanted speed and the speed are 0. The object does not turn. The other flags of this table have no effect. |
| flags_0 | 2 | Move `forward` |
| flags_0 | 400000 | Move `forward`, also without the stick |
| flags_0 | 800 | Move `up`. With stick control, in proportion to the stick. |
| flags_0 | 20000000 | Hover, see below |
| flags_0 | 8000 | Rise and swing, see below |
| flags_0 | 800000 | Use speed, gravity and collision. Without it, the object moves exactly by the wanted speed, through everything. |
| flags_1 | 10000 | Move `side` along the x axis |
| flags_1 | 80000000 | [Stick control](#stick-control) |

### Hover

- The object stays at a height above the ground. The height is a field of the object: 500, or the value of
  [object action](33-actions.md#object-actions-op-55) 0C.
- In each tick the object moves by 1/64 of the difference, at most `up`. If there is no ground less than 100 below that height, it sinks by `up`.
- It also gets a vertical speed that changes from `up` / 2 upward to `up` / 2 downward in 64 ticks, and then starts again.
- With flag 200000 in `flags_1` it does not measure the ground.

### Rise and swing

The object hangs below a point that is 200 above it. It rises with `up`, and the stick tilts it around this point.
Only the players use it.

### Speed in the air

On the ground, friction moves the speed to the wanted speed. In the air the speed does not change, except in these cases.
The table gives the part of the difference that goes away in each tick. A later row has priority.

| Condition | x, z | y |
|---|---|---|
| Stick control, and the object is in a jump (flag 1 in `status_0`) | 1/4 | 0 |
| `flags_0` 80000000 | 1/4 | 1/2 |
| `flags_0` 400 or 02000000, `flags_1` 20000 | 1 | 1 |
| Rise and swing | 1/512 | 1/8 |
| The object floats (flag 4000 in `status_0`) | 1/4 | 1/4 |
| `flags_2` 1 | 1/8 | 1/8 |
| `flags_2` 8 | 1/16 | 1/16 |
| `flags_0` 200 or 800 | 1/2 | 1/2 |
| `flags_0` 20000000 | 1/16 | 1/16 |

Flag 80000000 in `flags_0` also switches gravity off. It is the flag of objects that fly.

## Direction

| Word | Flag | Description |
|---|---|---|
| flags_0 | 1000 | Turn to `target` |
| flags_0 | 2000 | Turn away from `target` |
| flags_0 | 4000 | With 1000 or 2000: turn immediately |
| flags_0 | 04000000 | Turn to a random direction, after a random time of at most 512 ticks |
| flags_1 | 20 | With 1000 or 2000: use the turn speed, see below |
| flags_1 | 10 | Turn to the camera |
| flags_1 | 80 | At a wall, turn to the direction of the speed. If the object stopped, turn 0x1E in each tick. |
| flags_1 | 200000 | Also turn up and down to `target` (only with 1000). Do not turn back to upright. |
| flags_1 | 4 | Stand at a right angle to the ground |

- The object turns by a part of the remaining angle in each tick: 1/64, or `1 / 2^(n + 2)` with flag 20.
  `n` is the turn speed (op 1D of the [object](23-objects.md#behavior)), and 2 if that is 0.
- If the angles x and z are not 0, the object slowly turns back to upright. Flags 4 and 200000 in `flags_1` prevent this.

### Path

| Word | Flag | Description |
|---|---|---|
| flags_1 | 100 | Follow the path `target` from point `side`. The object looks at a point on a curve through the path points. When the object is less than `range` from it, the point moves on. `forward` with flag 2 gives the speed. |
| flags_1 | 80000 | Stay near the path `target`, at most `range` from it. The object looks in the direction of the path. |
| flags_2 | 200 | With 80000: the object can turn away from the direction of the path by at most `side`. If it is more than `range` / 2 from the path, the angle to the outer side becomes smaller. |
| flags_2 | 400 | With 80000: also for the height and the angle x |
| flags_2 | 2000 | Lean into a curve, at most 45° |

`WRBIKE01` uses flag 80000 for its race: the range is 3000, and the largest angle is 42°.

## Stick control

Flag 80000000 in `flags_1`. Only the players use it.

- The object turns to the direction of the stick, relative to the camera, by 1/4 of the remaining angle in each tick.
- `speed = forward × stick / 128 × (180° − angle) / 180°`. `angle` is the angle that the object still has to turn. `stick` is at most 128.
- The object leans into the turn, unless flag 4 is set in `flags_1`.

| Word | Flag | Description |
|---|---|---|
| flags_1 | 04000000 | The stick selects the step of the transition: the first state if `stick` is less than 120, else the second. Used to walk and run. |
| flags_1 | 08000000 | The stick controls the speed of the animation |

### Special controls

| Word | Flag | Description | Archive |
|---|---|---|---|
| flags_2 | 1 | Swim. The object stays below the surface of the water, without gravity. | `WLUW01` |
| flags_2 | 2 | With 1: dive. The stick turns the object in all directions. | `WLUW01` |
| flags_2 | 4 | With 1: turn the front up, at most 45° | `WLUW01` |
| flags_2 | 8 | The stick leans the object to the side and turns its front up or down, both at most 45°. The lean turns the object around y. | `WRSX01` |
| flags_2 | 80 | Bicycle: the stick leans the object, and the lean turns it. The angle x follows the ground. | `WRBIKE01` |

## Attack

An attack hits only objects with flag 80 in `flags_0`.

| Word | Flag | Description |
|---|---|---|
| flags_0 | 40000 | Attack the players |
| flags_0 | 80000 | Attack other objects |
| flags_0 | 01000000 | Hit the objects that this object touches |
| flags_0 | 200000 | With 01000000: also use the sphere, see below |
| flags_0 | 40000000 | Also hit objects on a line of 1000 along the z axis of the reference node |

- Without 01000000, or with 200000, the attack is a sphere with a radius of 125 around the reference node of the animation.
- An attack removes `damage` from the health of the victim and gives it `hit_event`.
- Flag 200 in `flags_0` of the victim object: it gets the event of a hit, also when it has no health.

### Victim

The state of the victim must permit the hit.

| Word | Flag | Description |
|---|---|---|
| flags_0 | 10000 | A player can hit this object |
| flags_1 | 8 | Other objects can hit this object |
| flags_1 | 8000 | An object that lands on this object hits it, with the `damage` of its state |
| flags_1 | 10000000 | An object that lands on this object does not stand on it. It gets flag 8 in `status_1`. |

A hit starts the first of these transitions that the victim has:

1. Event `own_hit_event` of the victim's state
2. Event `hit_event` of the attacker's state
3. Event 3

If the victim has no health after the hit, event 4 starts. If it does not have a transition for event 4, event 1 starts.

## Contact with other objects

| Word | Flag | Description |
|---|---|---|
| flags_0 | 80 | When the object is on the ground, the next state of the transition starts |
| flags_0 | 100 | Take hold of an object with flag 10000 in `flags_0`, if the object touches it |
| flags_0 | 200 | Hold on to that object and move along its x axis, to 75 from its ends. The ends set the bits 1 and 2 of condition 42. |
| flags_0 | 08000000 | Take hold of an object with flag 4000 in `flags_0` in front of this object, to push it |
| flags_1 | 20000000 | Look for such an object. Sets 100000 in `status_0`. |
| flags_1 | 2000 | Move through objects that have flag 10000000 in `flags_0` |

## Not used

The code has these flags, but no file uses them.

| Word | Flag | Description |
|---|---|---|
| flags_0 | 20, 40 | Pick up an object. Release it. |
| flags_0 | 20000 | An object that this object carries can attack with the sphere and the line |
| flags_0 | 10000000 | The object bounces from the surfaces that it hits. `bounce` of the [object](23-objects.md) gives the strength. |
| flags_1 | 2 | Look for an object to pick up. Sets 200000 in `status_0`. |
| flags_1 | 40 | The direction is at most `range` × 32 from the direction of the camera |
| flags_1 | 400 | Turn by at most the turn speed in each tick |
| flags_1 | 200 | The camera can follow this object instead of the active player (guess) |
| flags_1 | 40000 | Release the object that it carries, with a different status flag |
| flags_1 | 800000 | [Zones](23-objects.md#zones) test this object |
| flags_2 | 20 | Limits the speed to `range × 16` |
| flags_2 | 40 | With flag 100 in `flags_1`: the object also turns up and down to the path |
| flags_2 | 100 | A launch in the direction of `target`, or a jump to it, includes the speed of the target |
| flags_2 | 800 | The left and right buttons turn the object |
| flags_2 | 1000 | The stick leans the object and turns its front up or down. The lean turns the object around y. |
| flags_2 | 4000 | With flag 80 in `flags_1`: turn by at most 0x50 in each tick |
| flags_2 | 20000 | No shadow |
| flags_2 | 40000 | With flag 20 in `flags_0`: find the object, but do not pick it up (guess) |
| flags_2 | 80000 | With flag 20 in `flags_0`: look for the object at the reference node, not in front of this object |
| flags_2 | 100000 | With flag 20 in `flags_0`: changes the search for the object (guess) |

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
