# Collision

The collision is the set of triangles that objects, Spyro and the camera touch. It is separate from the [ground](41-ground.md).
It is a section of the [level data](21-level-data.md). In a sublevel of Spyro 3, it is in the subfile of the sublevel.
In 7 levels of Spyro 3, the section in the level data is empty and the collision is in [subfile 2](20-level.md#models-of-spyro-3), in front of the models.

- **Coordinates:** one unit is a ground unit = 16 position units. A cell of the grid is a cube of 256 ground units.
- **Surface types:** a second section, `surfaces`, tells what the special triangles do. See Surface.

## Layout

The section starts with `u32 size`. A size of 4 means that there is no collision. All offsets are from byte 4 of the section, where this
header starts. The tables follow each other in the order of the offsets, filled to a multiple of 4 bytes.

### Header of Spyro 1 (28 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | triangle_count | |
| 0x04 | u32 | surface_count | |
| 0x08 | u32 | grid | Offset |
| 0x0C | u32 | lists | Offset |
| 0x10 | u32 | triangles | Offset of `Triangle[triangle_count]` |
| 0x14 | u32 | visibility_lists | Offset of `u8[triangle_count]`: number of a [visibility](45-visibility.md) list. 0xFF: none |
| 0x18 | u32 | triangle_surfaces | Offset of `u8[surface_count]`, see Surface byte |

### Header of Spyro 2 and Spyro 3 (36 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | triangle_count | |
| 0x04 | u32 | surface_count | |
| 0x08 | u32 | ground_part_count | |
| 0x0C | u32 | grid | Offset |
| 0x10 | u32 | lists | Offset |
| 0x14 | u32 | triangles | Offset of `Triangle[triangle_count]` |
| 0x18 | u32 | triangle_surfaces | Offset of `u8[surface_count]`, see Surface byte |
| 0x1C | u32 | ground_parts | Offset of `u8[ground_part_count]`: part of the ground at the triangle. 0xFE: none |
| 0x20 | u32 | moving | Offset of Moving part. 0: none. In Spyro 3 always 0 |

Item i of a table belongs to triangle i. Triangles behind the end of `triangle_surfaces` or `ground_parts` have the value 0xFF or 0xFE.

### Grid

Three levels of tables select a cell: first z, then y, then x. All tables have the same form:

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | count | |
| 0x02 | u16[count] | items | 0xFFFF: empty |

| Table | Index | Item |
|---|---|---|
| First, at `grid` | z >> 8 | Offset of the second table from `grid`, in bytes |
| Second | y >> 8 | Offset of the third table from `grid`, in bytes |
| Third | x >> 8 | Index of the first item in `lists` |

An index that is not below `count` is an empty cell.

### Lists

A `u16` for each triangle of a cell. Bits 0 to 14 are the number of the triangle. Bit 15 is set in the **first** item of a list, so a list
ends in front of the next item with bit 15. The last list, with only 0x8000, is not used by a cell. It ends the list before it.

### Triangle (12 bytes)

| Offset | Type | Bits | Contents |
|---|---|---|---|
| 0x00 | u32 | 0 to 13 | x of corner a |
| | | 14 to 22 | x of corner b − x of a, signed |
| | | 23 to 31 | x of corner c − x of a, signed |
| 0x04 | u32 | | y, same form as x |
| 0x08 | u32 | 0 to 13 | z of corner a |
| | | 14 | Water (Spyro 2 and 3), see Rules |
| | | 15 | Large (Spyro 2 and 3), see Rules |
| | | 16 to 23 | z of corner b − z of a, unsigned |
| | | 24 to 31 | z of corner c − z of a, unsigned |

Corner a is the lowest corner. The normal (c − a) × (b − a) points to the outside.

### Moving part (Spyro 2)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | |
| 0x04 | s32[3] | position | Current x, y, z in ground units. 0 in the files |
| 0x10 | Range[count] | | `u16 triangle_count, u16 first_triangle` |

To move the part, the game adds the difference to all triangles of the ranges. Only one part of a level can move in this way.

| Entry | Ranges | Triangles in the ranges | Use |
|---|---|---|---|
| 40 | 2 | 1610 of 12706 | Moves together with a group of [moving ground parts](21-level-data.md#moving-ground-parts) |
| 72 | 1 | 880 of 4024 | Moves together with a group of moving ground parts |
| 26 | 15 | 13225 of 13399 | Not used by the game |
| 48 | 133 | 10224 of 11992 | Not used by the game. The level has no moving ground parts |

Because of an error in the game, y and z of the last triangle of each range do not change.

### Surfaces

The section `surfaces` is a [List](21-level-data.md#list). Each offset leads to a surface: `u32 type`, then its data. A sublevel uses the
list of the level.

### Collision animation

The list `collision_anim` of the [scene](22-scene.md) has the form of an [Animation](42-ground-animation.md#animation), except for this:

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x04 | u16 | count | Number of triangles |
| 0x06 | u16 | first | First triangle |

A frame has 12 × `count` bytes. It has the form of `Triangle`, but the differences of z are signed. In Spyro 2 and Spyro 3, z has only
bits 0 to 12, and bit 13 is the water flag. The game writes the triangle with the lowest corner as corner a.

## Values

### Surface byte

| Bits | Contents |
|---|---|
| 0 to 5 | Index in `surfaces`. 0x3F: normal surface |
| 6 to 7 | Spyro 2 and 3: selects one of four sounds of the level, for example for a step. Spyro 1: 0 |

### Surface types of Spyro 1

| Type | Data | Description |
|---|---|---|
| 0 | u32 deadly, u32 sound | Hurts Spyro. If `deadly` is not 0, he loses all health. Water, lava and similar |
| 1, 2 | | In no file |
| 3 | u32[4] | No code uses it. Only in entry 39, all 0 |
| 4 | | Supercharge slope: Spyro gets very fast if he charges on it |
| 5 | | Barrier: makes an object of class 234 |
| 6 | u32 level, u32 portal | Portal. If `level` is above 0x40, the portal goes back to the home world |
| 7 | u32 index | Electric floor: hurts Spyro while its current is on. An Electro Gnorc (class 461) with the same number switches it on and off |

### Surface types of Spyro 2 and Spyro 3

| Type | Data | Description |
|---|---|---|
| 0 | u32 deadly | Hurts Spyro. If `deadly` is not 0, he loses all health |
| 1 | u32 | Hurts Spyro |
| 2 | | Supercharge slope. In the speedways: Spyro supercharges on it when he lands from a flight. Spyro 3, other levels: his charge becomes a supercharge. In entry 104 this works only after a flag of the level is set |
| 3 | u32 hits | 0 in the files. The game sets bits here when something touches the triangle. The bits tell what it was. |
| 4 | | Ice: Spyro slides. The game also draws the mirror image of Spyro and of gems below it |
| 5 | | Barrier: makes an object of class 716. Only in Spyro 2 |
| 6 | u32 portal | Portal |
| 7 | u32 | Hurts Spyro and throws him up. Spyro 2: entries 66 and 68. Spyro 3: only entry 156 |
| 8 | | Ladder: Spyro can climb on it. In Spyro 2 he must learn it first |
| 9 | Spyro 3: u32 kind | Ramp. Spyro 2: a supercharge over its end throws Spyro up. Spyro 3: for the skateboard, see below |
| 10 | | Slippery slope: Spyro slides down until 16 frames after he leaves it |
| 11 | u32 | Only in Spyro 3. In entry 136, a mammoth (class 62) attacks Spyro only while he is on it. No code uses it in the entries 124, 154 and 158 |
| 12 | u32 deadly | Only in Spyro 3, only in entry 156, where the value is 0. A ladder like type 8. If the value is not 0, it hurts Spyro while he climbs |

Kinds of a skateboard ramp (Spyro 3). Spyro must be faster than 0x800, and the button for the jump counts if it was pressed on the ramp:

| kind | Jump at the end of the ramp |
|---|---|
| 0 | Without the button: normal. With the button: the jump of kind 1 |
| 1 | Straight up, 0x800 faster: the game removes the speed towards the edge and moves Spyro a little back. So he comes down on the ramp again |
| 2 | Without the button: normal. With the button: 0xF00 faster upwards |
| 3 | No effect. Only in entry 120 |

## Rules

- A triangle is in the list of each cell that it can touch. A search tests only the lists of the cells near it.
- **Water:** The flag follows the texture of the ground: all triangles with a water texture have it. Most of them belong to parts of the
  ground with flag 1000. A part with this flag has only water. Some water is in parts without flag 1000, often together with other ground:
  it is a flat surface, and the collision is the same. Tests report the flag, so the caller can ignore the
  triangle or make a splash. Some tests ignore the triangle. In Spyro 1, the bit is always 0, but the code can ignore such triangles too.
- **Large:** Set if a component of (c − a) × (b − a) is 0x6000 or more. The game then divides the edges by 2, because the product must fit
  into 16 bits.
- Spyro 1 searches the highest triangle below the camera and uses its visibility list. A number that is not below the number of lists
  means that there is no list.
- Spyro 2 and Spyro 3 store the ground part below an object in the object. They draw the object only if that ground part is visible.
- The triangles of a collision animation contain random data in the level data. The game writes the first step before it uses them.
  Exception: in subfile 4 of entry 156 (Spyro 3) the first 188 triangles are never written, so their heights stay wrong. They belong to two
  large stone hands beside the path.
- Triangles with a surface type are in front of the others, because `surface_count` is a limit.
- In a few levels without a player, the index of a surface byte is not below the count of `surfaces`.

### Lowest height (Spyro 3)

A table in the executable, 0x800676E8, has an `s32[4]` for each [level index](11-wad.md#entry-numbers): the main level and its sublevels 1 to 3, in position units.

- If Spyro is below this height, he falls, the camera stays, and after 90 frames he loses a life. The height does not matter while he is under water,
  while a hit throws him back, or when he has no health.
- The same happens if his x or y is below 0x800. Below the height 0x400 he loses the life at once.
- 0: the level has no such height.
