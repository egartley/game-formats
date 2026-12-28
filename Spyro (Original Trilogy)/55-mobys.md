# Mobys

Mobys are the things in a level that the ground does not contain: gems, enemies, trees, and invisible markers. They are in the section
`mobys` of a [scene](22-scene.md).

## Layout

`u32 size, u32 count`, then `count` mobys of 88 bytes. The bytes behind them are 0. The game creates more mobys there.

| Field | Type | S1 | S2, S3 | Description |
|---|---|---|---|---|
| data | u32 | 0x00 | 0x00 | Offset of the [moby data](#moby-data), from the start of the scene |
| next | u32 | 0x04 | 0x04 | 0 in the file. Pointer to the next moby in the same [cell](#cells), or 0 for the last one |
| collision | u32 | 0x08 | 0x08 | 0 in the file. Pointer to the current [collision model](50-models.md#collision-model), or 0 if the moby has none |
| x, y, z | s32[3] | 0x0C | 0x0C | Position units |
| hits | u32 | 0x18 | 0x18 | 0 in the file. The attacks that hit the moby, see [Hits](56-items.md#hits) |
| shadow | u32 | 0x1C | 0x1C | Bit 31 is 1 if the moby has a shadow, else 0. The other bits are 0 in the file |
| matrix | s16[9] | 0x20 | 0x20 | 0 in the file. The rotation, 4096 = 1 |
| cell | s16 | 0x34 | 0x34 | 0 in the file. Number of the [cell](#cells), or −1 if the moby has no collision model |
| class | s16 | 0x36 | 0x36 | Selects the model and the code. See [Appendix E](E-classes.md) |
| height | s16 | 0x38 | 0x38 | Height of the origin above the ground, when the game puts the moby on the ground |
| flag_moby | u8 | | 0x3A | Only S3: 0 in the file. Number of the moby whose collected bit counts for this one. The game sets it to 0xFF, which means the moby itself |
| returns | u8 | 0x3A | 0x3B | See [Collected mobys](#collected-mobys) |
| animation | u8 | 0x3C | 0x3C | Current animation. Static models of S2, S3: the part |
| next_animation | u8 | 0x3D | 0x3D | Animation of `next_frame`. In the file it is equal to `animation` |
| frame | u8 | 0x3E | 0x3E | Current frame of `animation` |
| next_frame | u8 | 0x3F | 0x3F | The frame after it. The game draws a mix of both frames. In the file it is equal to `frame` |
| progress | u8 | 0x40 | 0x40 | 0 in the file. The position between `frame` and `next_frame`. S1: 0 to 63. S2, S3: `duration` × 16 + time since the start of the frame, in 1/60 second |
| speed | u8 | 0x41 | 0x41 | S1: the change of `progress` in each 1/30 second. S2, S3: 1 if the animation runs, 0 if it stops |
| animation_flags | u8 | 0x42 | 0x42 | 0 in the file. Bit 0 is 1 if a new frame started. Bit 1 is 1 if the animation started again |
| group | u8 | 0x43 | 0x43 | Index of the group in [groups](#groups), or 0xFF if the moby is in no group |
| angles | u8[3] | 0x44 | 0x44 | See [Place and rotation](#place-and-rotation) |
| depth | s8 | 0x47 | 0x47 | Moves the model to the camera in the sort order |
| state | s8 | 0x48 | 0x48 | A step in the code of the class. A negative value means that the moby is removed or that its place is free. −1 is at the end of the list of mobys |
| substate | u8 | 0x49 | 0x49 | 0 in the file. The code of the class selects the meaning, often a step of `state`. In a gem of S2 and S3 it is the number of the color |
| ground_part | u8 | 0x4A | | Number of a part of the ground. The game draws the moby only if it draws this part. With 0xFF the moby does not depend on a part |
| active_range | s8 | 0x52 | 0x4A | See [Active mobys](#active-mobys) |
| active | u8 | | 0x4B | 0 in the file. 1 if the moby is active, else 0. In S2, a moby that is not active makes no sound |
| render | u8 | 0x4B | | Bits 0 to 5: `low_range`, see [Distance](54-drawing.md#distance). Flag 80: see [Shine](54-drawing.md#shine-of-s1) |
| color, shine | u8[3], u8 | 0x4C, 0x4F | | See [Materials](54-drawing.md#materials-of-s1) and [Shine](54-drawing.md#shine-of-s1) |
| draw_range | u8 | 0x50 | 0x4C | See [Drawing](54-drawing.md#distance) |
| drawn | u8 | 0x51 | 0x4D | 0 in the file. 0 if the game did not draw the moby in the last picture. S2, S3: 2 if the moby was completely inside the view, else 1 |
| low_range | u8 | | 0x4E | See [Drawing](54-drawing.md#distance) |
| scale | u8 | 0x57 | 0x4F | Size of the model = `scale` / 32. With 0 the size is 1 |
| moby_radius | u8 | 0x3B | | 0 in the file. Used while the moby flies away after a hit, see [Fly away](#fly-away-s1) |
| content | u8 | 0x53 | 0x50 | See [Content](#content) |
| sound | u8 | 0x54 | | 0x7F in the file. Number of the channel that plays a sound of the moby, or 0x7F if there is none |
| sound_range | u8 | 0x55 | | `sound_range` × 1024 is the distance, in position units, from which its sounds are not heard. With 0 it is 16384 |
| owner | u8 | 0x56 | | 0 in the file. Number of the moby that made this one |
| ground_part | u8 | | 0x52 | Part of the ground below the moby. In the file it is 0 or 1. With 0 the game changes it to 0xFF, and the moby does not depend on a part. With 1 the game finds the part |
| hit_angle | u8 | | 0x51 | 0 in the file. The angle in which the moby flies after a hit. With 0 it flies away from Spyro |
| difficulty | u8 | | 0x53 | S3: see [Difficulty](#difficulty). S2: bits 0 to 6 = number of spirits that the defeated enemy gives to the [power-up gate](31-gates.md#power-up-gate-s2). Both: bit 7 = Sparx can go through |
| mode | u32 | | 0x54 | See [Draw modes](54-drawing.md#draw-modes-of-s2-and-s3) |

### Moby data

A block for each moby, in the section behind the mobys. Its layout depends on the class: see [Behavior of mobys](58-behavior.md),
[Dialogue](57-dialogue.md) and [Gems, containers and eggs](56-items.md). Free space for new mobys follows, 24 bytes
for each. Pointers in the data are in the list `pointers` of the [scene](22-scene.md#pointers).

### Groups

`u32 size, u32 count, u32 offsets[count]`, from the start of the section. A group is a list of `s16` moby numbers. The last one has bit 15 set.
A scene has at most 32 groups. All mobys of a group are active when one of them is active.

### Content

What the player gets from the moby. In a gem of S2 and S3 it is the value of the gem itself.

| S1 | S2, S3 | Description |
|---|---|---|
| 83, 84, 85, 86, 87 | 1, 2, 5, 10, 25 | A gem with the value 1, 2, 5, 10, 25 |
| 14 | 211 | An extra life |
| 16 | 16 | A butterfly. In S1 it is Sparx himself if he is lost |
| 34 | | A dragon egg |
| 0, 0xFF | 0, 0xFF | None. In S1 the moby then gives a life orb. In 2 of 100 cases it gives a life, and in 10 of 100 cases a butterfly if the health of Sparx is below 3 |

In S1 it is always the class of the new moby, and the game uses only bits 0 to 6. In S2 and S3 only the gem values have a common meaning.
The other numbers are for the code of the class.
More than one gem in a moby: see [Spawn point](56-items.md#spawn-point).

### Difficulty

S3 changes its difficulty to fit the player: 0 = easy, 1 = normal, 2 = hard. A moby exists only if bit `1 << difficulty` of the field is set.
Bit 7 is 1 if the moby does not stop Sparx on his way to a gem. See [Kind of an egg](56-items.md#kind-of-an-egg).

## Place and rotation

One turn is 256 units of an angle. `angles` are for the model axes z, x and y, in this order.

1. Turn the model position (x, y, z): first around z with angle 0, then around x with angle 1, then around y with angle 2.
2. Moby position + (z, −x, −y).

| Turn | Result |
|---|---|
| Around z | x cos − y sin, x sin + y cos, z |
| Around x | x, y cos − z sin, y sin + z cos |
| Around y | x cos − z sin, y, x sin + z cos |

So a model with the angles 0 looks in the direction of the x axis of the world, and angle 2 turns it counterclockwise as seen from above.

## Rules

### Collected mobys

The game stores a bit for each moby that was collected or defeated. The field `returns` shows what happens when the player enters the level again.

| S1 | S2 | S3 | Description |
|---|---|---|---|
| 0x7D | 0x7D | 0x7D | Collected mobys do not come back |
| 0x7E | 0x7E | 0x7E | The moby always comes back, but its content does not |
| 0 to 0x1F | | 1 to 0x20 | The mobys with the same number come back together, until all of them are collected |
| 0x7F | 0x7F | 0 | The moby comes back when the player enters the level again. When Spyro loses a life, it does not come back if it was defeated before the last checkpoint |
| | | 0x7F, 0xFF | The moby always comes back. The game does not store that it was defeated |

### Active mobys

The code and the animation of a moby run only while it is active. It is active if it was visible, if its distance to
Spyro is less than `active_range` × 1024 position units, or if `active_range` is negative. If `active_range` is 0, the moby is active only when it was visible.
If the moby is in a [group](#groups), the whole group is then active.

### Gems

| Subject | S1 | S2, S3 |
|---|---|---|
| Class | 83, 84, 85, 86, 87 for the values 1, 2, 5, 10, 25 | 1 for all |
| Part of the model | | 0, 1, 2, 3, 4 for the values 1, 2, 5, 10, 25 |
| Index of the color pair | `shine` = 1 to 5 | 1 to 5. In the file it is always 1. |

### Fly away (S1)

A moby that flies away after a hit does not go through walls: the game tests a sphere with the radius 500. It also tests a sphere against the other mobys.
`moby_radius` changes both tests. The code of some enemies sets it to 0xFF or 100.

| Value | Radius of the test against mobys | At a wall |
|---|---|---|
| 0 | 300 | The moby moves along the wall |
| 0xFE | 300 | The moby stops |
| 0xFF | No test | The moby stops |
| Others | `moby_radius` × 4 | The moby stops |

### Cells

The game sorts the mobys with a collision model in a grid of 32 × 32 cells. A cell has 8192 position units in x and y. The number of a cell is
`x / 8192 + 32 × (y / 8192)`, without the fractions. S1 has two grids: one for collision models with shapes, and one for those with triangles.
In S1, 1024 is added to the number if the model has triangles. Each cell has a list of mobys that `next` connects.

### Classes without a model

Some classes have no model in the level. Many are invisible markers. In S1, the gems are [shared models](50-models.md#shared-models).
