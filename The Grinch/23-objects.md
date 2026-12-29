# Objects

An object is an item, a character, a zone or an invisible controller. Each group in this table creates one object.

| Group | Name | Description |
|---|---|---|
| 07 | Placed object | Exists from the start. Most have a position. |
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
| 27 | u16 | id | More than one object can have the same id. Player 1 has 2, player 2 has 3. |
| | u16 | link | Id of another object, or 0 if there is no link. See Links. |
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
| 61 | u16 | flags | Collision box, one op for each box. The game uses the flags of the first box at run time, when it changes the box. The values in the files have no effect. |
| | s16[6] | box | Minimum x, maximum y, minimum z, maximum x, minimum y, maximum z |
| 37 | s16 | margin | Added to all sides of the boxes, and to the radius |
| | u16 | mass | |
| | u16 | bounce | Strength of the bounce. Used only in a state with flag 10000000 in `flags_0`, and no file has one. Projectile: id of the target. |
| | u16 | surface_friction | Friction for objects that stand on this object. Projectile: id of the template to spawn at the hit. |
| | u16 | friction | Additional friction of this object |

### Appearance and activity

| Op | Operand | Name | Description |
|---|---|---|---|
| 38 | s16 | depth_bias | The game uses only the low byte |
| 45 | u16 | shadow | Id of the template whose model of kind 0C is the shadow |
| 39 | u16 | activity | See Activity |
| | u16 | range | Distance from the camera. [Sky](46-sky.md): s16, added to y. |
| | u32 | first_list | Behavior list that runs first in each tick, or 0 if there is none. Only `WFFC01` uses it. |
| | u16 | far_distance_1 | Distance / 256 at which the model of kind 0E replaces the main model. If the value is 0, the main model stays. |
| | u16 | far_distance_2 | The same for kind 0F. 0 in all files. |

### Behavior

| Op | Operand | Name | Description |
|---|---|---|---|
| 16 | u32 | flags_0 | See Object flags |
| | u32 | flags_1 | |
| | u32 | flags_2 | |
| | u32 | event_list | Behavior list that runs on an event |
| | u32[3] | event_masks | The bits of the three run-time status words that run `event_list` |
| 1E | u16 | health | Projectile: damage. Mirror: axis, see [Mirror](#mirror). |
| 1D | u32 | parameter | Types 00, 05, 0E: turn speed. Object with flag 4000 in `flags_0`: [push directions](33-actions.md#push-directions-action-51). Type 1E: event for the object it hits. |
| 2F | State | | See [States](24-states.md#state-op-2f-48-bytes) |
| 31 | Transition | | See [States](24-states.md#transition-op-31-12-bytes) |
| 4D | u16 | list | Start of a behavior list with this id. From 10000 up, the id is valid in the full level. |
| 4E to 60 | | | Commands of the list |

### Animated texture

Only objects of types 02 and 14 have these ops. See [Animated textures](40-textures.md#animated-textures).

| Op | Operand | Name | Description |
|---|---|---|---|
| 0B | u16[2] | image_position | x, y in video memory to which the game copies the image |
| 0C | u16[2] | color_position | x, y in video memory to which the game copies the color table |
| 41 | s16[3] | box_max | Type 14: number of the first picture, a value that the type does not use, ticks for each picture. If the ticks are 0, the game copies one time. |

### Without effect

| Op | Operand | Description |
|---|---|---|
| 15 | u8 | 2 in all files. Not used. |
| 19, 1A | 4 bytes | No file uses them |
| 40 | 20 bytes | No file uses it |

## Values

### Object types

The type selects the function that updates the object in each tick. "Groups" gives the script groups that create objects of the type.

| Type | Groups | Description |
|---|---|---|
| 00 | 07, 08 | Simple object. No skeleton in some templates. |
| 02 | 07 | [Animated texture](40-textures.md#animated-textures) with states. No position and no model. |
| 03 | 08 | The menu. It loads the blueprint [image](10-disc.md#images) in [L[140]](34-variables.md#level-variables). Only the template with id 0x1D has this type. |
| 04 | 07, 08 | Sprite object. See [Sprite object](#sprite-object). |
| 05 | | The update function is empty. Not in any file. |
| 09 | 63 | Sky |
| 0A | 07 | [Mirror](#mirror). Only in `WDSG01`. |
| 0E | 07, 08 | Object with states |
| 10 | 0A | Logic object |
| 14 | 07 | [Animated texture](40-textures.md#animated-textures) without states. No position and no model. |
| 1E | 08 | Projectile |
| 1F | 08 | [Text](72-text.md) message. The game shows a message with a copy of the template that has id 0x18. |
| 21 | | An attached object to which [op 59](31-commands.md) sends events. Not in any file. |
| 23 | 0A | Logic object that only runs its lists. Only in `MCCOMP01`. |

### Object flags

Only the known flags are in this table.

| Word | Flag | Description |
|---|---|---|
| flags_0 | 1 | Zone: ignore the rotation |
| flags_0 | 1, 10, 40000 | Collision shape: capsule, sphere, box. See [Movement and collision](61-movement.md#shapes). |
| flags_0 | 2, 800, 2000 | Other objects can [pick it up](25-state-movement.md#not-used). No file uses them. |
| flags_0 | 8 | An object that lands on this object becomes its child and moves with it |
| flags_0 | 20 | The game copies the pictures of the sprite as an [animated texture](40-textures.md#animated-textures). The game sets this flag for type 02. |
| flags_0 | 80 | An [attack](25-state-movement.md#attack) can hit it |
| flags_0 | 100 | Collides with other objects |
| flags_0 | 200 | Event 4 does not start when it has no health |
| flags_0 | 400 | [Touches other objects](61-movement.md#other-objects) as a sphere, and does not stop them |
| flags_0 | 1000 | The game removes its skeleton while the object is outside the view |
| flags_0 | 4000 | Can be [pushed](25-state-movement.md#contact-with-other-objects) |
| flags_0 | 8000 | [Op 56](31-commands.md#compound-action-op-56) can run a list on this object if it is in the radius (flags 8 and 10) |
| flags_0 | 10000 | Other objects can [hold on to it](25-state-movement.md#contact-with-other-objects) |
| flags_0 | 80000 | Pushes the objects that touch it along its z axis. The strength is the turn speed, less at a larger distance. No file uses it. |
| flags_0 | 100000, 800000 | An object with flag 100 in `flags_1` floats on this object. No file uses it. |
| flags_0 | 200000 | A [streamed animation](51-streams.md) moves the object. The game sets it. |
| flags_0 | 01000000 | [Zones](#zones) test this object in all states. Without it, only in states with flag 800000 in `flags_1`. |
| flags_0 | 02000000 | [Touches other objects](61-movement.md#other-objects), but does not stop them, and they do not stop it |
| flags_0 | 04000000 | Player |
| flags_0 | 08000000 | A point in the collision with the mesh |
| flags_0 | 10000000 | An object whose state has flag 2000 in `flags_1` [moves through it](25-state-movement.md#contact-with-other-objects) |
| flags_0 | 40000000 | Also stops objects with flag 02000000. No file uses it. |
| flags_1 | 2 | A zone can remove the object. No file uses it. |
| flags_1 | 4 | The game does not read it. Only one object in `WLCC01` has it. |
| flags_1 | 8 | Menu: the game draws the object separately from the scene. At most 2 objects. |
| flags_1 | 40 | [Path](35-camera.md#paths) |
| flags_1 | 80 | The [mirror](#mirror) shows the object |
| flags_1 | 100 | Can float on objects with flag 100000 or 800000 in `flags_0`. No file uses it. |
| flags_1 | 200 | The game writes the health to L[1]. 0x80 is the health at the start. No file uses it. |
| flags_1 | 400, 800 | The first, the second controller moves the object. If only one person plays, the game gives 400 to the active player and 800 to the other player. |
| flags_1 | 1000 | Zone: water |
| flags_1 | 8000 | Play the setup animation (kind 18) first |
| flags_1 | 10000, 40000 | Player 1, player 2 can pick up the object. No file uses them. |
| flags_1 | 80000 | The depth of a polygon is that of its farthest corner, not the average |
| flags_1 | 100000 | Its top edges are [ledges](61-movement.md#ledge) |
| flags_1 | 200000 | The [shadow](#appearance-and-activity) of an object that is attached to this object is on this object |
| flags_1 | 400000 | Attached objects follow its reference node, not its position |
| flags_1 | 800000 | If the camera is lower than the object, the depth bias is −0x40, and op 38 has no effect |
| flags_1 | 01000000 | When the object attaches to a different object, it moves into the box of that object, at most 20 in each tick. No file uses it. |
| flags_1 | 02000000 | Draw distance 64000. Set in all skies. |
| flags_1 | 04000000 | Sprite object: starts lower by half its height |
| flags_1 | 08000000 | Sprite: its center is at the position. Without the flag, its bottom is at the position. |
| flags_1 | 10000000 | Type 21: the object does not turn around y with its parent. The files set it only for type 0E, where it has no effect. |
| flags_1 | 20000000 | Draw distance 16383. No file uses it. |
| flags_1 | 40000000 | The game updates the object also while it is [paused](34-variables.md#level-variables) |
| flags_2 | 1 | An object that lands on this object slides to the nearest side, 30 in each tick |
| flags_2 | 4 | Do not create the object if its saved bit is set |
| flags_2 | 8 | The camera does not go through the object |
| flags_2 | 10 | A launch follows the angles x and y of the object. Without the flag, it follows only its direction in the horizontal plane. |
| flags_2 | 20 | Camera on a node: the follow mode then starts from a point 400 in front of the camera (guess) |
| flags_2 | 40 | Camera on a node: the camera moves 1/8 of the distance in each frame. No file uses it. |
| flags_2 | 80 | Stops at walls. Sets 400 in `status_2`. |
| flags_2 | 100 | The game does not read it. Only one object in `WVDT01` has it. |
| flags_2 | 200 | Tests for [shade](61-movement.md#shade) |
| flags_2 | 400 | Gets its shade from objects of type 25. No file has this type, so the flag has no effect. |
| flags_2 | 800 | Slides along a surface at a contact (guess). No file uses it. |
| flags_2 | 1000 | The angles x and z do not go back to 0 |
| flags_2 | 2000 | [No collision](61-movement.md). No file uses it. |
| flags_2 | 4000 | [Particles](45-particles.md#emitter-flags) of an emitter with flag 400 can hit the object |
| flags_2 | 8000 | The players have it, but no code that reads it is known |
| flags_2 | 40000 | Camera on a node: the camera turns with the node around all axes |
| flags_2 | 80000 | An object that hits this object hard gets the flag 8000 in its `status_2` |
| flags_2 | 100000 | Use the second rotation order. See [Matrix](#matrix). |
| flags_2 | 200000 | The game does not draw the object. No file uses it. |
| flags_2 | 400000 | The object and the players [do not stop each other](61-movement.md#other-objects) |
| flags_2 | 800000 | Stops at a surface that it moves against. Sets 400 in `status_2`. |
| flags_2 | 02000000 | The shadow is always on the mesh below the object, not on its parent or on the polygon on which it stands |
| flags_2 | 10000000 to 80000000 | Collides with surfaces that have flag 1000 to 8000. See [Collision](60-collision.md#surface-flags). |

### Activity

| Flag | Description |
|---|---|
| 1 | Active only if its section is visible. With flag 4 or 8, it must also be in the visible part of that section. |
| 2 | Active only if the camera is in `range`. The range is also the draw distance, if it is less than that of the level. |
| 4 | As 8, but the game then also tests the corners of the box |
| 8 | Active only if the sphere around the object is in the view |
| 10 | With flag 4 or 8: stays active outside the view, but the game does not draw it |
| 20 | Dormant |
| 40 | Stays active when the test of flag 1, 2, 4 or 8 fails, but the game does not draw it. The game sets this for the players. |
| 80 | With flag 4 or 8: the game draws its shadow also when the object is outside the view. No file uses it. |
| 100 | The game does not read it. Only `WVDT01` has it. |
| 400 | Use `far_distance_1` and `far_distance_2` |
| 800 | The game updates the object before the objects without this flag |
| 1000, 2000 | The game updates the object only for the first, the second camera. Only `MGCR01` has them. |
| 4000 | Not active while its parent is outside the view |

- The game does not update or draw an object that is not active.
- An object with the value 0 is always active. The parent of the active player and the objects attached to that player are also always active.
- When the view is zoomed in, `range` increases, and the flags 10 and 40 do not keep an object active that fails the test of flag 4 or 8.

## Rules

### Matrix

`T × Ry × Rz × Rx × S`, or `T × Ry × Rx × Rz × S` with flag 100000 in `flags_2`.

### Links

- Objects of types 02, 04, 05, 0E and 21 use their link. Objects of type 10 use only the lists of the linked object.
- The game adds the lists, transitions and states of the linked object after the object's own.
- The game searches the placed objects first, then the templates.

### Sprite object

- An object of type 04 shows the pictures of its first resource of kind 17, each for 2 ticks, and then starts again.
- The game calculates the box and the radius from the size of the first picture. The ops 1B and 1C have no effect.

### Mirror

- An object of type 0A is a mirror. The game draws each object with flag 80 in `flags_1` a second time, mirrored, if it is in the box of the mirror.
- `health` gives the axis: flag 1 is x, flag 2 is y. Without these flags, the axis is z.
- The mirror plane goes through the position of the mirror, at a right angle to the axis.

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

- Some zones in `WFCC01` and `WLMC01` have flag 100 in `flags_0`. The game does not read it.
- A water zone sets the height of an object above the surface, and tints the screen when the camera is in it.
  Only `WLUW01` has water zones.

## Example

First template of `WVDT01`:

```
2C 08                                     group 08, template
27  24 00  00 00                          id 0x24, no link
0F  38 02                                 resource 0x238
11  00 10  00 10  00 10                   rotation: one full turn on each axis, the same as 0
12  00 10 00 00  00 10 00 00  00 10 00 00 scale 1.0, 1.0, 1.0
1B  CD FF  00 00  D7 FF                   box minimum -51, 0, -41
1C  28 00  93 FF  29 00  7F 00            box maximum 40, -109, 41, radius 127
37  00 00  00 10  00 00  00 08  00 00     mass 0x1000, surface friction 0x800
13  00                                    type 00
```

In this box, the y values have the opposite order: the "minimum" y is the bottom.

## Unknown

See [Appendix D](D-unknown.md#level-script).
