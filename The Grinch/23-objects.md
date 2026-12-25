# Objects

An object is an item, a character, a zone or an invisible controller. Each group in this table creates one object.

| Group | Name | Description |
|---|---|---|
| 07 | Placed object | Exists from the start. 1832 of 1976 have a position. |
| 08 | Template | Has no position. Scripts spawn copies of it. Other objects can link to it. |
| 09 | Zone | A box that runs behavior lists for the objects in it |
| 0A | Logic object | Has no model. Runs behavior lists. |
| 63 | Sky | Has a world model and moves with the camera |

[States](24-states.md) describe what an object does.

## Layout

All five groups use the same ops.

### Identity

| Op | Operand | Name | Description |
|---|---|---|---|
| 27 | u16 | id | Not unique. 2 = player 1, 3 = player 2. |
| | u16 | link | Id of another object, 0 = none. See Links. |
| 13 | u8 | type | See Object types |
| 0F | u16 | resource | [Resource](22-resources.md) id. One op for each resource. The order is important. |
| 65 | u16 | saved_bit | Number of a bit in the saved data |

### Placement

| Op | Operand | Name | Description |
|---|---|---|---|
| 10 | s32[3] | position | x, y, z. All values fit in s16. |
| 11 | u16[3] | rotation | x, y, z |
| 12 | u32[3] | scale | x, y, z |
| 1F | u8 | section | Number of the world section |

### Size and physics

| Op | Operand | Name | Description |
|---|---|---|---|
| 1B | s16[3] | box_min | Minimum x, y, z |
| 1C | s16[3] | box_max | Maximum x, y, z |
| | s16 | radius | |
| 41 | s16[3] | box_max | Maximum x, y, z, without a radius |
| 61 | u16 | flags | Collision box, one op for each box. 0 in all files. |
| | s16[6] | box | Minimum x, maximum y, minimum z, maximum x, minimum y, maximum z |
| 37 | s16 | margin | Added to all sides of the boxes, and to the radius |
| | u16 | mass | |
| | u16 | bounce | Bounce (guess). Projectile: id of the target. |
| | u16 | surface_friction | Friction for objects that stand on this object. Projectile: id of the template to spawn at the hit. |
| | u16 | friction | Additional friction of this object |

### Appearance and activity

| Op | Operand | Name | Description |
|---|---|---|---|
| 38 | s16 | depth_bias | The game uses only the low byte |
| 45 | u16 | shadow | Id of the template whose model of kind 0C is the shadow |
| 39 | u16 | activity | See Activity |
| | u16 | range | Distance from the camera. [Sky](46-sky.md): s16, added to y. |
| | u32 | first_list | Behavior list that runs first in each tick. In two objects of `WFFC01`; 0 = none. |
| | u16 | far_distance_1 | Distance / 256 at which the model of kind 0E replaces the main model. In 63 objects; 0 = never. |
| | u16 | far_distance_2 | The same for kind 0F. 0 in all files. |

### Behavior

| Op | Operand | Name | Description |
|---|---|---|---|
| 16 | u32 | flags_0 | See Object flags |
| | u32 | flags_1 | |
| | u32 | flags_2 | |
| | u32 | event_list | Behavior list that runs on an event |
| | u32[3] | event_masks | The bits of the three run-time status words that run `event_list` |
| 1E | u16 | health | Projectile: damage |
| 1D | u32 | parameter | Types 00, 05, 0E: turn speed. Type 1E: event for the object it hits. |
| 2F | State | | See [States](24-states.md#state-op-2f-48-bytes) |
| 31 | Transition | | See [States](24-states.md#transition-op-31-12-bytes) |
| 4D | u16 | list | Start of a behavior list with this id. From 10000 up, the id is valid in the full level. |
| 4E to 60 | | | Commands of the list |

### Not used

| Op | Description |
|---|---|
| 0B, 0C | u16[2]. Only in types 02 and 14. Possibly old positions of an image and its colors in video memory (guess). |
| 15 | u8, always 2 |
| 19, 1A, 40 | Not in any file |

## Values

### Object types

The type selects the function that updates the object in each tick.

| Type | Placed | Template | Other | Description |
|---|---|---|---|---|
| 00 | 15 | 836 | | Simple object. No skeleton in some templates. |
| 02 | 138 | | | No position, no model |
| 03 | | 19 | | Unknown |
| 04 | 27 | 42 | | Unknown |
| 09 | | | 21 | Sky |
| 0A | 1 | | | Unknown |
| 0E | 1789 | 1104 | | Object with states |
| 10 | | | 1092 | Logic object |
| 14 | 6 | | | No position, no model |
| 18 | | | | Text message. The game creates it at run time. |
| 1E | | 48 | | Projectile |
| 1F | | 55 | | Unknown |
| 23 | | | 1 | Logic object, unknown |

### Object flags

Only the known flags are in this table.

| Word | Flag | Description |
|---|---|---|
| flags_0 | 1 | Zone: ignore the rotation |
| flags_0 | 1, 10, 40000 | Collision shape: capsule, sphere, box. See [Movement and collision](61-movement.md#shapes). |
| flags_0 | 8 | Other objects can stand and ride on it (guess) |
| flags_0 | 80 | An [attack](25-state-movement.md#attack) can hit it |
| flags_0 | 100 | Collides with other objects |
| flags_0 | 200 | Event 4 does not start when it has no health |
| flags_0 | 4000 | Can be [pushed](25-state-movement.md#contact-with-other-objects) |
| flags_0 | 10000 | Other objects can [hold on to it](25-state-movement.md#contact-with-other-objects) |
| flags_0 | 80000 | Pushes the objects that touch it along its z axis. The strength is the turn speed, less at a larger distance. |
| flags_0 | 08000000 | A point in the collision with the mesh |
| flags_0 | 04000000 | Player. Also set: 400 in `flags_1` for player 1, 800 for player 2. |
| flags_1 | 2 | A zone can remove the object |
| flags_1 | 40 | [Path](35-camera.md#paths) |
| flags_1 | 1000 | Zone: water |
| flags_1 | 8000 | Play the setup animation (kind 18) first |
| flags_1 | 100000 | Its top edges are [ledges](61-movement.md#ledge) |
| flags_1 | 02000000 | Draw distance 64000. Set in all skies. |
| flags_2 | 4 | Do not create the object if its saved bit is set |
| flags_2 | 80 | Stops at walls. Sets 400 in `status_2`. |
| flags_2 | 200 | Tests for [shade](61-movement.md#shade) |
| flags_2 | 80000 | An object that hits this object hard gets the flag 8000 in its `status_2` |
| flags_2 | 00100000 | Use the second rotation order (see Rules) |
| flags_2 | 10000000 to 80000000 | Collides with surfaces that have flag 1000 to 8000. See [Collision](60-collision.md#surface-flags). |

### Activity

| Flag | Description |
|---|---|
| 02 | Active only if the camera is in `range` |
| 20 | Dormant |
| 40 | Always active. The game sets this for the players. |

## Rules

### Matrix

`T × Ry × Rz × Rx × S`, or `T × Ry × Rx × Rz × S` with flag 00100000 in `flags_2`.

### Links

- Objects of types 02, 04, 05, 0E and 21 use their link.
- The game adds the lists, transitions and states of the linked object after the object's own.
- The game searches the placed objects first, then the templates.

### Start pose

1. Take the first resource of kind 0D (model) and the first of kind 01 (skeleton).
2. If flag 8000 is set in `flags_1`, apply the animation of kind 18.
3. Find transition 2. If it does not exist, find transition 1.
4. Play the animation of the first state in this transition.

## Zones

- A zone is a box. One corner is the position (op 10). Op 1C gives the opposite corner, relative to the position.
- The box turns with the rotation (op 11), unless flag 1 is set in `flags_0`.
- The lists of a zone run in each tick for each object in the box.
- The list id selects the object:

| List id | Object |
|---|---|
| 8 | The active player |
| 0A | Player 1 or player 2 |
| 15 | Objects with flag 2 in `flags_1`. The game removes them. Not in any file. |
| Other | The object with this id |

- A water zone sets the height of an object above the surface, and tints the screen when the camera is in it.
  The 6 water zones are in `WLUW01`.

## Example

First template of `WVDT01`:

```
2C 08                                     group 08, template
27  24 00  00 00                          id 0x24, no link
0F  38 02                                 resource 0x238
11  00 10  00 10  00 10                   rotation: one full turn on each axis (= none)
12  00 10 00 00  00 10 00 00  00 10 00 00 scale 1.0, 1.0, 1.0
1B  CD FF  00 00  D7 FF                   box minimum -51, 0, -41
1C  28 00  93 FF  29 00  7F 00            box maximum 40, -109, 41, radius 127
37  00 00  00 10  00 00  00 08  00 00     mass 0x1000, surface friction 0x800
13  00                                    type 00
```

In this box, the y values have the opposite order: the "minimum" y is the bottom.

## Unknown

See [Appendix D](D-unknown.md#level-script).
