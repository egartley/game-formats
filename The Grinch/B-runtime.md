# Appendix B: Run-time structures

These structures exist only in memory. This page gives the known fields.

## Object (0x1B4 bytes)

"Op" is the op of the [object](23-objects.md) that sets the field.

| Offset | Type | Name | Op |
|---|---|---|---|
| 0x000 | u32 | Next object | |
| 0x008 | u32[3] | `flags_0`, `flags_1`, `flags_2` | 16 |
| 0x014 | u32[3] | `event_masks` | 16 |
| 0x020 | u32[3] | `status_0`, `status_1`, `status_2` | |
| 0x02C | u32 | `event_list` | 16 |
| 0x030 | u8 | Not used | 15 |
| 0x031 | u8 | `type` | 13 |
| 0x032 | u8 | `section` | 1F |
| 0x033 | s8 | `depth_bias` + 16 | 38 |
| 0x034 | u16 | `id` | 27 |
| 0x036 | u16 | `shadow` | 45 |
| 0x038 | u16 | `bounce` | 37 |
| 0x03A | u16 | `surface_friction` | 37 |
| 0x03C | s16 | `health` | 1E |
| 0x03E | s16 | `margin` | 37 |
| 0x040 | u16 | `friction` | 37 |
| 0x042 | u16 | Mass with attached objects | 37 |
| 0x044 | u16 | `mass` | 37 |
| 0x046 | s16 | Part of the object in the mass at 0x042. 0x1000 = 1.0. | 37 |
| 0x048 | u16 | `saved_bit` | 65 |
| 0x04A | u16 | `radius` + `margin` | 1C, 37 |
| 0x04C | u32 | Square of the radius | |
| 0x050 | u32 | `link` | 27 |
| 0x054 | u32 | Last object that touched this object | |
| 0x058 | s16[3] | Added to the movement of the next tick, for example by a parent | |
| 0x05E | u16 | `hit_event` of the last [attack](25-state-movement.md#attack) | |
| 0x060 | s16[3] | `box_min` − `margin` | 1B, 37 |
| 0x066 | u16 | Damage of the attacks in this tick | |
| 0x068 | s16[3] | `box_max` + `margin` | 1C, 41, 37 |
| 0x06E | u16 | `activity` | 39 |
| 0x070 | s16[3] | Speed x, y, z, × 16 | |
| 0x076 | u16 | `range` | 39 |
| 0x078 | u32 | Collision boxes | 61 |
| 0x07C | s16[3] | Position of the reference node | |
| 0x082 | u16 | Timer in ticks | |
| 0x084 | u32 | Reference node | |
| 0x088 | u32 | [Collision shape](#collision-shape-0xa0-bytes), or 0 | |
| 0x08C | u32 | First child | |
| 0x090 | u32 | Parent | |
| 0x094 | u32 | Next child of the same parent | |
| 0x098 | u32 | First resource | 0F |
| 0x0A4 | | Matrix | |
| 0x0E4 | u32 | Scale and rotation in use | |
| 0x0E8 | u32 | Matrix of the parent | |
| 0x0EC | s16[3] | `scale` | 12 |
| 0x0F4 | s16[3] | `rotation` | 11 |
| 0x0FC | s16[3] | `position` | 10 |
| 0x108 | u32 | Collision polygon on which the object stands | |
| 0x10C | u32 | First transition | 31 |
| 0x110 | u32 | First state | 2F |
| 0x114 | u32 | First behavior list | 4D |
| 0x118 | u32 | `first_list` | 39 |
| 0x120 | u32 | [Path follower](#path-follower-0x14-bytes) | |
| 0x125 | u8[2] | `far_distance_1`, `far_distance_2` | 39 |
| 0x127 | s8 | Collision box in use | |
| 0x128 | u8[2] | [Shade](61-movement.md#shade): now, wanted (0 or 0x10) | |
| 0x12A | u8[2] | L[510], L[511] | |
| 0x12C | s16 | Type of the last hit | |
| 0x148 | u32 | Collision surface below the object | |
| 0x14E | u16 | Animation frame + 1 | |
| 0x157 | u8 | 0 in the first tick of a frame | |
| 0x16C | u16[2] | `image_position` of an animated texture | 0B |
| 0x170 | u16[2] | `color_position` of an animated texture | 0C |
| 0x17C | u32 | Current transition. In a message: remaining ticks (u16), then the number of the text (u16). | |
| 0x180 | u32 | Current state | |
| 0x18C | u16 | Step of the transition | |
| 0x190 | s16 | Remaining angle to turn, or −1 if the object does not turn to a wanted angle | |
| 0x196 | u16 | Turn speed, or [push directions](33-actions.md#push-directions-action-51) | 1D |
| 0x198 | s16 | [Hover](25-state-movement.md#hover) height. If it is 0, the height is 500. Other uses: the angle x at the start of a jump, the lean on a path. | |
| 0x1A4 | u16 | Sides on which the wall continues, see [Climb](61-movement.md#climb) | |
| 0x1A6 | s16 | Height above the ground or the water | |
| 0x1B0 | u32 | Remembered object | |

### Status words

Only the known bits are in this table.

| Word | Flag | Description |
|---|---|---|
| status_0 | 1 | In the air after a jump |
| status_0 | 2 | On the ground, or on an object without flag 8 in `flags_0` |
| status_0 | 4 | Touches a wall or slope |
| status_0 | 8 | On an object with flag 8 in `flags_0` |
| status_0 | 10 | An object landed on this object |
| status_0 | 20 | In the air: falls |
| status_0 | 40, 80 | Touches an object, a player |
| status_0 | 100 | Does not move |
| status_0 | 200 | Holds on to an object, or swims |
| status_0 | 400 | With flag 1: falls after the highest point of a jump |
| status_0 | 1000 | The state has an [attack](25-state-movement.md#attack) (flag 40000 or 01000000) |
| status_0 | 2000 | The game will remove the object |
| status_0 | 4000 | Floats on an object with flag 100000 or 800000 in `flags_0` |
| status_0 | 8000 | Another object carries it |
| status_0 | 10000 | Its carrier threw it, or an op detached it |
| status_0 | 40000 | Pushes an object |
| status_0 | 80000 | [Swings](25-state-movement.md#rise-and-swing) |
| status_0 | 100000 | An object to push is in front |
| status_0 | 200000 | An object to pick up is in front |
| status_0 | 400000 | Its carrier released it with state flag 40 in `flags_0` |
| status_0 | 800000 | Swims: rises to the surface after flag 01000000 |
| status_0 | 01000000 | Swims: sinks after it entered the water from the air |
| status_0 | 02000000 | Has no health |
| status_0 | 04000000, 08000000 | An object, a player hit this object with an attack |
| status_0 | 10000000 | The game moved it to the active player |
| status_0 | 40000000 | Bounced. Only with state flag 10000000 in `flags_0`. |
| status_0 | 80000000 | The player does not move, because the camera is in the look-around view. The game clears it in each tick. |
| status_1 | 1 | Its attack removed all health of a player |
| status_1 | 2 | Its attack hit a player |
| status_1 | 4 | Outside the view: the game does not draw it and does not play its animation. Always set for types 10 and 23. |
| status_1 | 8 | Landed on an object whose state has flag 10000000 in `flags_1` |
| status_1 | 10 | An object pushes it |
| status_1 | 20 | In water, near the surface |
| status_1 | 40 | In water |
| status_1 | 80 | Its carrier released it. The game clears it when an object picks it up. |
| status_1 | 300 | For a player: at a [ledge](61-movement.md#ledge) |
| status_1 | 800 | Copy of flag 1000 in `flags_1` of the state. Only for the players. |
| status_1 | 1000 | Copy of flag 2000 in `flags_1` of the state |
| status_1 | 2000 | In the box of an object of type 27. No file has this type. |
| status_1 | 4000 | Only for scripts: the code does not read it, but clears it in each tick |
| status_1 | 8000 | The first update is done |
| status_1 | 10000 | The player is in the look-around view |
| status_1 | 100000 | Its attack hit an object |
| status_1 | 800000 | Hit a ceiling |
| status_1 | 01000000, 02000000 | This object selected player 1, player 2 for [reference](34-variables.md#object-references) 0A |
| status_1 | 0C000000 | At a wall to [climb](61-movement.md#climb) |
| status_1 | 40000000 | [Flag 80000 of op 56](31-commands.md#with-flag-80000000) damaged it |
| status_2 | 1 | Hit the ground with a speed of more than 180 |
| status_2 | 2 | Stands on an object without flag 8 in `flags_0` |
| status_2 | 4 | Another object stands on this object |
| status_2 | 10 | Jumped from its parent, and keeps the movement of the parent |
| status_2 | 20 | The game does not update the object. The code does not set this flag. |
| status_2 | 40 | [Slide](61-movement.md#slide) |
| status_2 | 80 | [Flag 100000 of op 56](31-commands.md#with-flag-80000000) threw it |
| status_2 | 100 | The active player has changed |
| status_2 | 200 | Attacks cannot hit it. The code does not set this flag. |
| status_2 | 400 | Stopped at a wall. Only with flag 80 or 800000 in `flags_2`. |
| status_2 | 800 | The player looks at this object in the look-around view. Only if bit 8 of G[73] is set, and no rule sets that bit. |
| status_2 | 1000 | In the [shade](61-movement.md#shade) |
| status_2 | 2000 | The player selected a gadget |
| status_2 | 4000 | An object hit this object |
| status_2 | 8000 | Hit the mesh, or an object with flag 80000 in `flags_2`, hard and almost at a right angle |
| status_2 | 10000 | Leans far to a side, in a sharp turn |
| status_2 | 20000 | An attack of player 2 hit it |
| status_2 | 40000 | The game stopped its [streamed animation](51-streams.md) because of incorrect data (guess) |

## State (0x2C bytes)

| Offset | Type | Name in [State](24-states.md#state-op-2f-48-bytes) |
|---|---|---|
| 0x00 | u32 | Next state |
| 0x04 | u16 | `play_flags` |
| 0x06 | u16 | `id` |
| 0x08 | u16 | `animation` |
| 0x0A | u16 | `list_1` |
| 0x0C | u16 | `list_2` |
| 0x0E | s16[5] | `forward`, `friction`, `damage`, `up`, `target` |
| 0x18 | u16[2] | `hit_event`, `own_hit_event` |
| 0x1C | s16[2] | `side`, `range` |
| 0x20 | u32[3] | `flags_0`, `flags_1`, `flags_2` |

## Transition (0x10 bytes)

| Offset | Type | Name |
|---|---|---|
| 0x00 | u32 | Next transition |
| 0x04 | u16 | `event` |
| 0x06 | u16[5] | `states` |

## Collision shape (0xA0 bytes)

Positions are relative to the origin of the [collision mesh](60-collision.md).

| Offset | Type | Description | Shape |
|---|---|---|---|
| 0x00 | u32 | Flags, see the next table | All |
| 0x04 | u32 | Next record. It was used before this one. | All |
| 0x08 | u32 | Previous record | All |
| 0x0C | u32 | Object | All |
| 0x10 | s16[3] | Center | All |
| 0x18 | s32 | Largest half size of the box: the radius of a sphere | All |
| 0x1C | s16[3] | First end of the middle line | Capsule |
| 0x24 | s16[3] | Second end | Capsule |
| 0x2C | s16[3] | Vector from the first end to the second | Capsule |
| 0x34 | s32 | Radius | Capsule |
| 0x1C | 3 × 8 bytes | Vectors from the center to the middle of the faces x, y, z. Each is s16[3] and 2 bytes of padding. | Box |
| 0x34 | 3 × 8 bytes | Directions of the axes x, y, z, 0x4000 = 1.0. Each is s16[3] and 2 bytes of padding. | Box |
| 0x4C | s32[3] | Translation from the mesh to the box | Box |
| 0x58 | s16[3] | Half sizes | Box |
| 0x60 | 0x20 bytes | Rotation matrix of the box | Box |
| 0x80 | 0x20 bytes | Transposed rotation matrix | Box |

| Flag | Description |
|---|---|
| 1, 2, 8 | Sphere, capsule, box |
| 80 | Does not stop other objects: 02000000 or 400 in `flags_0` |
| 100 | A sphere for touches: 400 in `flags_0` |
| 200 | Copy of 40000000 in `flags_0` |
| 400 | A half size is 0: no shape |
| 20000000 | The object moved |
| 40000000 | The object turned |
| 80000000 | New record |
| F0000000 | If one of these bits is set, the game calculates the shape again |

## Zone (0x30 bytes)

| Offset | Type | Name |
|---|---|---|
| 0x00 | u32 | Next zone |
| 0x08 | u32[2] | `flags_0`, `flags_1` |
| 0x10 | s16[3] | Position |
| 0x16 | s16 | Fourth value of op 1C |
| 0x18 | s16[3] | Rotation |
| 0x1E | u16 | Section |
| 0x20 | s16[3] | Opposite corner, relative to the position |
| 0x28 | u32 | First behavior list |

## Camera (0x2C0 bytes)

The values are described in [Camera](35-camera.md).

| Offset | Type | Name |
|---|---|---|
| 0x004 | s32[3] | Position |
| 0x010 | s32[3] | Target |
| 0x03C | u32 | Flags, see below |
| 0x048 | s32[3] | Fixed position |
| 0x058 | s32[3] | Fixed target |
| 0x0A0 | u32 | Index of the nearest path point |
| 0x0A4 | s32[2] | Path distance: now, wanted |
| 0x0AC | s32[2] | Path height: now, wanted |
| 0x0B4 | u32 | Path flags |
| 0x0B8 | u32 | Object that the path mode follows |
| 0x0BC | u32 | Path, or 0 if there is no path |
| 0x0C0 | s32[3] | Speed in the follow mode, × 0x1000 |
| 0x118 | s32 | Distance |
| 0x11C | s32 | Near distance |
| 0x120 | s32 | Side force |
| 0x124 | s32 | Height |
| 0x128 | s32 | Height tolerance |
| 0x134 | s32 | Target height |
| 0x138 | s32 | Radius |
| 0x13C | s32 | Wall force |
| 0x140 | s32 | Start force |
| 0x144 | s32 | Corner force |
| 0x148 | s32 | Damping |
| 0x150 | u32 | Partner (action 7C) |
| 0x156 | s16 | Angle of the angle mode |

| Flag | Description |
|---|---|
| 8, 10000 | Release the target, the position after this tick |
| 20 | Move to the fixed points in steps |
| 400, 800 | The position, the target is fixed |
| 4000, 8000 | Continue from the fixed position, target |
| 100000 | Angle mode |
| 200000 | The player cannot turn the camera |

## Path

| Offset | Type | Name |
|---|---|---|
| 0x00 | u32 | Next path |
| 0x08 | u16 | Id |
| 0x0A | u16 | Number of points |
| 0x0C | s32[4] | Points: x, y, z, not used |

## Path follower (0x14 bytes)

| Offset | Type | Contents |
|---|---|---|
| 0x00 | s16 | Number of the path point |
| 0x02 | u16 | Progress from one point to the next. The end is at 0x800. State flag 80000 uses only bit 10: look for the nearest point again. |
| 0x04 | s16[3] | Position that the object looks at |
| 0x0A | s8 | −1 if the follower is free |
| 0x0C | u32 | Point before the last one |
| 0x10 | u32 | Path |

## Known addresses

| Address | Contents |
|---|---|
| 0x80010000 | Current level number |
| 0x80010058 | Saved variables, G[0] |
| 0x80083D30 | Condition functions |
| 0x80083E6C | Action functions |
| 0x8008FA2C | Active player |
| 0x8008FA30 | Other player |
| 0x8008FA54 | Tick, 0 or 1. Selects one of two buffers. |
| 0x8008FA70 | First template |
| 0x8008FAF0 | First object in the level |
| 0x8008FB2C | First path |
| 0x8008FB88 | First zone |
| 0x8008FBC4 | Number of the current camera |
| 0x8008FFE8 | 10 particle emitters, 0x9C bytes each |
| 0x80091A10 | Collision mesh |
| 0x80094BE8 | 24 sound channels, 0x1C bytes each |
| 0x8009529C | Level variables, L[0] |
| 0x80097E10 | 4 cameras, 0x2C0 bytes each |
