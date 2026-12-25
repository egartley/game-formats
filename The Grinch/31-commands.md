# Commands

This page describes the ops 4D to 60 of [behavior lists](30-behavior.md).

- `control` is a u16 with the [control bits](30-behavior.md#rules-in-a-list). An op with `control` is a condition. The others are actions.
- `object` is an [object reference](34-variables.md#object-references).

## Layout

| Op | Operand | Description | Count |
|---|---|---|---|
| 4D | u16 list | Start of a list | 9895 |
| 4E | u32 event | Return an [event](30-behavior.md#events) | 7305 |
| 4F | u16 control, u16 zero, u32 mask | A bit of `mask` is set in `status_0` of this object | 541 |
| 50 | u16 control, u16 zero, u32 mask | The same for `status_1` | 449 |
| 51 | u16 control, u16 zero, u32 mask | The same for `status_2` | 122 |
| 52 | u16 control, u16 number, u16 a, u16 b | [Condition](32-conditions.md) | 18844 |
| 53 | u16 number, u16 a, u16 b | [Action](33-actions.md) | 25824 |
| 54 | u16 control, u16 number, u32 value, u32 object | [Object condition](32-conditions.md#object-conditions-op-54) | 783 |
| 55 | u32 number, u32 value, u32 object | [Object action](33-actions.md#object-actions-op-55) | 948 |
| 56 | u32 flags, u32 a, u32 b, u32 c | [Compound action](#compound-action-op-56) | 9660 |
| 57 | u16 control, u16 zero, u32 flags, u32 a, u32 b, u32 c | [Object test](#object-test-op-57) | 6313 |
| 58 | u16 control, u16 zero, u16 buttons, u16 mask | [Controller test](#controller-test-op-58) | 3031 |
| 59 | u32 event | Send an event to the attached object of type 21 | 0 |
| 5A | u16 control, u16 zero, u32 mask | A bit of `mask` is set in `flags_0` of the parent | 97 |
| 5B | u16 control, u16 zero, u32 mask | The same for one of the children | 19 |
| 5C | u16 control | Always true | 4143 |
| 5D | u16 control, u16 list, u32 object | Run a list on an object. True if a rule in it succeeded. | 4540 |
| 5E | u16 control, u16 frame, u32 flags, u32 object | [Frame effect](#frame-effect-op-5e) | 837 |
| 5F | u32[4] | [Camera command](35-camera.md) | 485 |
| 60 | u16 control, u16 sound, u8 frame, u8 zero, u16 skip | Play a sound at a frame of the animation. `skip` = number of times to be silent between two sounds. | 1653 |

`status_0`, `status_1` and `status_2` are run-time words of the object. See [Appendix B](B-runtime.md#status-words). Frame numbers start at 0.

## Compound action (op 56)

One op can have more than one flag. If a flag spawns an object, "target" is the new object. If not, target is object `c`.

### Without flag 80000000

| Flag | Description |
|---|---|
| 1 | Detach this object from its parent |
| 8 | Run list `a` on all objects in radius `b` |
| 10, 800 | Spawn template `c`, `b` times, at the reference node of this object |
| 20 | Play sound `a` |
| 40 | Stop sound `a` |
| 80 | Attach this object to target |
| 100 | Remember target |
| 200 | Detach the children |
| 400 | Remove this object |
| 1000 | Go to [level](10-disc.md#level-numbers) `a` |
| 2000 | Set the checkpoint at the position of this object |
| 4000 | Send event `a` to target |
| 8000 | Copy the remembered object to target |
| 10000 | With spawn: copy the health to the new object |
| 20000 | Remove target |
| 40000 | Attach target to this object |
| 80000 | Return the event "next step" |
| 100000 | Move target to this object |
| 200000 | Store target as the last attached object |
| 400000 | Set the turn speed of target to `a` |
| 800000 | Move this object to the surface of the water |
| 1000000 | With move or detach: keep the angle of the object |
| 2000000 | Set the remembered object of object `b` to target |
| 4000000 | Return the event "previous step" |
| 8000000 | With spawn: use all three angles of this object, not only y |
| 10000000 | Return the event "step `a`" |
| 20000000 | With move or detach: keep the object out of walls |
| 40000000 | With spawn: use the position of this object, not of its reference node |

### With flag 80000000

| Flag | Description |
|---|---|
| 1 | Move the last attached object by `a`, `b`, `c` |
| 2, 8 | Set the checkpoint to position `a`, `b`, `c` |
| 4 | Move this object by `a`, `b`, `c` |
| 10 | Run list `a` on all objects in radius `b` |
| 20 | L[`a`] = distance / 256 between objects `b` and `c`, without y |
| 40 | L[`a`] = distance / 256 between objects `b` and `c` |
| 100 | Set the bits `a` in the [activity](23-objects.md#activity) of object `c` |
| 200 | Clear these bits |
| 400 | L[`a`] = health of object `c` |
| 800 | Health of object `c` = L[`a`] |
| 4000 | Move the other player to the active player |
| 8000 | Clear the bits `a`, `b` in the event masks of object `c` |
| 10000 | Set these bits |
| 20000 | Change the model of an object. `a` = object, `b` = object that supplies the model, `c` = model number. |
| 80000 | Damage: subtract `b` from the health of object `c` and send it event `a` |
| 200000 | Emit particles from emitter `c` |
| 400000 | Angle of this object = y position of object `c`. Probably an error in the game (guess). |

## Object test (op 57)

All selected tests must be true.

| Flag | Test |
|---|---|
| 1 | Random number < `a` / 65536 |
| 2 | Random number < `b` / 65536. Ignored with flag 1. |
| 4 | The animation is at frame `a` |
| 8 | The animation is at its end |
| 10 | Always false |
| 20 | The id of the last object that touched this one is `c` |
| 40 | The target is not the same as before. Object `c` is the new target. |
| 80 | The animation is at its start |
| 80000000 | Test of object `c`. The next table shows the types. |

| Flags | Test of object `c` |
|---|---|
| 80000000 | It exists |
| 81000000 | It is at frame `a` |
| 82000000 | This object can see it |
| 83000000 | Its direction is between angles `a` and `b` |
| 85000000 | Its transition is `a` |
| 86000000 | Its state is `a` |
| 87000000 | Its speed is between `a` and `b`. `b` = 0: no maximum. |
| 88000000 | Its distance is `a` or less, without y |
| 98000000 | Its distance is `a` or more, without y |
| A8000000 | Its distance is `a` or less |
| B8000000 | Its distance is `a` or more |
| 89000000 | Its angle is between `a` and `b` |
| 8A000000 | Its y is between `a` and `b` |
| 8B000000 | Its y minus the y of this object is between `a` and `b` |
| 8C000000 | It is the remembered object |
| 8D000000 | The difference between the two angles is between `a` and `b` |

## Controller test (op 58)

The test is true if all bits of `buttons` are pressed and at least one pressed button is in `mask`.

| Bit | Button | Bit | Button | Bit | Button | Bit | Button |
|---|---|---|---|---|---|---|---|
| 0001 | L2 | 0010 | Triangle | 0100 | Select | 1000 | Up |
| 0002 | R2 | 0020 | Circle | 0200 | L3 | 2000 | Right |
| 0004 | L1 | 0040 | Cross | 0400 | R3 | 4000 | Down |
| 0008 | R1 | 0080 | Square | 0800 | Start | 8000 | Left |

The high byte of `control` selects the input:

| Bit | Meaning |
|---|---|
| 0100 | Use the physical buttons, without the button configuration of the player |
| 0200 | Pressed now |
| 0400 | Pressed now, but not in the last tick |
| Neither 0200 nor 0400 | As 0400 for the buttons in `press_buttons` of the [draw settings](21-scene.md#drawsettings-14-bytes), as 0200 for the others |
| 0800, 1000, 2000, 4000 | Controller 1, 2, 3, 4. If no bit is set: the controller of the object. |
| 8000 | Use the direction of the analog stick, relative to the direction in which the active player looks |

## Frame effect (op 5E)

The op operates only in the first tick of a frame. The object must have a reference node, or flag 4000 must be set.

| Flag | Description |
|---|---|
| 1 | Spawn template `object` and attach it |
| 2 | Spawn template `object` |
| 800 | Ignore `frame` |
| 2000 | With flag 2: the new object gets the direction of the reference node |
| 4000 | Use the position of the object, not of its reference node |
| 10000 | Make a surface mark, such as a footprint, with the sprite of template `object`. The object must be on the ground. |
| 40000 | True from `frame` on |
| 80000 | True up to `frame` |

## Unknown

See [Appendix D](D-unknown.md#behavior).
