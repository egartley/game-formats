# Objects

Objects are the things in a level that the ground does not contain: gems, enemies, trees, and invisible markers. They are in the section
`objects` of a [scene](22-scene.md).

## Layout

`u32 size, u32 count`, then `count` objects of 88 bytes. The bytes behind them are 0. The game creates more objects there.

| Field | Type | Spyro 1 | Spyro 2, 3 | Description |
|---|---|---|---|---|
| data | u32 | 0x00 | 0x00 | Offset of the [object data](#object-data), from the start of the scene |
| next | u32 | 0x04 | 0x04 | 0 in the file |
| collision | u32 | 0x08 | 0x08 | 0 in the file. The current [collision model](50-models.md#collision-model). 0: no collision |
| x, y, z | s32[3] | 0x0C | 0x0C | Position units |
| hits | u32 | 0x18 | 0x18 | 0 in the file |
| shadow | u32 | 0x1C | 0x1C | Bit 31: the object has a shadow |
| matrix | s16[9] | 0x20 | 0x20 | 0 in the file. The rotation, 4096 = 1 |
| cell | s16 | 0x34 | 0x34 | 0 in the file. See Rules |
| class | s16 | 0x36 | 0x36 | Selects the model and the code. See [Appendix E](E-classes.md) |
| height | s16 | 0x38 | 0x38 | Height of the origin above the ground, when the game puts the object on the ground |
| flag_object | u8 | | 0x3A | Spyro 3: 0 in the file. Object whose collected bit counts for this one. 0xFF: itself |
| returns | u8 | 0x3A | 0x3B | See Collected objects |
| animation | u8 | 0x3C | 0x3C | Current animation. Static models of Spyro 2, 3: the part |
| next_animation | u8 | 0x3D | 0x3D | |
| frame | u8 | 0x3E | 0x3E | |
| next_frame | u8 | 0x3F | 0x3F | |
| progress | u8 | 0x40 | 0x40 | Spyro 1: 0 to 63. Spyro 2, 3: `duration` × 16 + units since the start of the frame |
| speed | u8 | 0x41 | 0x41 | Spyro 1: progress in each step. Spyro 2, 3: 0 = the animation stops |
| animation_flags | u8 | 0x42 | 0x42 | 1 = a new frame started, 2 = the animation started again |
| group | u8 | 0x43 | 0x43 | Index in [groups](#groups). 0xFF: none |
| angles | u8[3] | 0x44 | 0x44 | See Place and rotation |
| depth | s8 | 0x47 | 0x47 | Moves the model to the camera in the sort order |
| state | s8 | 0x48 | 0x48 | Negative: free or removed. −1: end of the list |
| substate | u8 | 0x49 | 0x49 | 0 in the file. The code of the class selects the meaning, often a step of `state`. In a gem of Spyro 2 and Spyro 3 it is the number of the color |
| ground_part | u8 | 0x4A | | Part of the ground. The object is only drawn if the part is drawn. 0xFF: always |
| active_range | s8 | 0x52 | 0x4A | See Active objects |
| active | u8 | | 0x4B | 0 in the file. 1: the object is active. In Spyro 2, an object that is not active makes no sound |
| render | u8 | 0x4B | | Bits 0 to 5: `low_range`. Flag 80: see [Shine](54-drawing.md#shine-of-spyro-1) |
| color, shine | u8[3], u8 | 0x4C, 0x4F | | See [Drawing](54-drawing.md) |
| draw_range | u8 | 0x50 | 0x4C | See [Drawing](54-drawing.md#distance) |
| drawn | u8 | 0x51 | 0x4D | 0 in the file. Not 0: the object is visible |
| low_range | u8 | | 0x4E | See [Drawing](54-drawing.md#distance) |
| scale | u8 | 0x57 | 0x4F | Size = `scale` / 32. 0: normal |
| wall_radius | u8 | 0x3B | | 0 in the file. For an object that flies away after a hit: × 4 = distance to walls. 0: 300, 0xFE: no walls, 0xFF: 0 |
| content | u8 | 0x53 | 0x50 | See [Content](#content) |
| sound | u8 | 0x54 | | 0x7F in the file. The channel that plays a sound of the object |
| sound_range | u8 | 0x55 | | × 1024 = distance from which its sounds are not heard. 0: 16384 |
| owner | u8 | 0x56 | | 0 in the file. The object that made this one |
| ground_part | u8 | | 0x52 | Part of the ground below the object. In the file: 0 = always visible, else the game calculates it |
| hit_angle | u8 | | 0x51 | 0 in the file. The angle in which the object flies after a hit. 0: away from Spyro |
| difficulty | u8 | | 0x53 | Spyro 3: see [Difficulty](#difficulty). Spyro 2: bits 0 to 6 = number of spirits that the defeated enemy gives to the [power-up gate](58-behavior.md#power-up-gate-spyro-2). Both: bit 7 = Sparx can go through |
| mode | u32 | | 0x54 | See [Draw modes](54-drawing.md#draw-modes-of-spyro-2-and-spyro-3) |

### Object data

A block for each object, in the section behind the objects. Its layout depends on the class: see [Behavior of objects](58-behavior.md),
[Dialogue](57-dialogue.md) and [Gems, containers and eggs](56-items.md). Free space for new objects follows, 24 bytes
for each. Pointers in the data are in the list `pointers` of the [scene](22-scene.md#pointers).

### Groups

`u32 size, u32 count, u32 offsets[count]`, from the start of the section. A group is a list of `s16` object numbers. The last one has bit 15 set.
In Spyro 2 and Spyro 3, all objects of a group are active when one of them is active.

### Content

What the player gets from the object. In a gem of Spyro 2 and Spyro 3 it is the value of the gem itself.

| Spyro 1 | Spyro 2, 3 | Description |
|---|---|---|
| 83, 84, 85, 86, 87 | 1, 2, 5, 10, 25 | A gem with the value 1, 2, 5, 10, 25 |
| 14 | 211 | An extra life |
| 16 | 16 | A butterfly. In Spyro 1, Sparx comes back if he is lost |
| 34 | | A dragon egg |
| 0, 0xFF | 0, 0xFF | None. In Spyro 1 the object then gives a life orb, or by chance a life or a butterfly |

In Spyro 1 it is always the class of the new object, and the game uses only bits 0 to 6. In Spyro 2 and Spyro 3 only the gem values have a common meaning.
The other numbers are for the code of the class.
More than one gem in an object: see [Spawn point](56-items.md#spawn-point).

### Difficulty

Spyro 3 changes its difficulty to fit the player: 0 = easy, 1 = normal, 2 = hard. An object exists only if bit `1 << difficulty` of the field is set.
Bit 7: the object does not stop Sparx on his way to a gem. See [Kind of an egg](56-items.md#kind-of-an-egg).

## Place and rotation

One turn is 256 units of an angle. `angles` are for the model axes z, x and y, in this order.

1. Turn the model position (x, y, z): first around z with angle 0, then around x with angle 1, then around y with angle 2.
2. Object position + (z, −x, −y).

| Turn | Result |
|---|---|
| Around z | x cos − y sin, x sin + y cos, z |
| Around x | x, y cos − z sin, y sin + z cos |
| Around y | x cos − z sin, y, x sin + z cos |

So a model with the angles 0 looks in the direction of the x axis of the world, and angle 2 turns it counterclockwise as seen from above.

## Rules

### Collected objects

The game stores a bit for each object that was collected or defeated. The field `returns` shows what happens when the player enters the level again.

| Spyro 1 | Spyro 2 | Spyro 3 | Description |
|---|---|---|---|
| 0x7D | 0x7D | 0x7D | Collected objects do not come back |
| 0x7E | 0x7E | 0x7E | The object always comes back, but its content does not |
| 0 to 0x1F | | 1 to 0x20 | The objects with the same number come back together, until all of them are collected |
| 0x7F | 0x7F | 0 | The object comes back when the player enters the level again. When Spyro loses a life, it does not come back if it was defeated before the last checkpoint |
| | | 0x7F, 0xFF | The object always comes back. The game does not store that it was defeated |

### Active objects

The code and the animation of an object run only while it is active. It is active if it was visible, if its distance to
Spyro is less than `active_range` × 1024, or if `active_range` is negative. 0: only when visible.

### Gems

| Subject | Spyro 1 | Spyro 2, 3 |
|---|---|---|
| Class | 83, 84, 85, 86, 87 for the values 1, 2, 5, 10, 25 | 1 for all |
| Part of the model | | 0, 1, 2, 3, 4 for the values 1, 2, 5, 10, 25 |
| Index of the color pair | `shine` = 1 to 5 | 1 to 5. In the file it is always 1. |

### Cells

The game sorts the objects with a collision model in a grid of 32 × 32 cells. A cell has 8192 position units in x and y. Spyro 1 has two grids: one for
collision models with shapes and one for those with triangles.

### Classes without a model

Some classes have no model in the level. Many are invisible markers. In Spyro 1, the gems are [shared models](50-models.md#shared-models).
