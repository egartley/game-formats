# Collision

The collision is the set of triangles that mobys, Spyro and the camera touch. It is separate from the [ground](41-ground.md).
It is a section of the [level data](21-level-data.md). In a sublevel of S3, it is in the subfile of the sublevel.
In 7 levels of S3, the section in the level data is empty and the collision is in [subfile 2](20-level.md#models-of-s3), in front of the models.

- **Coordinates:** one unit is a ground unit = 16 position units. A cell of the grid is a cube of 256 ground units.
- **Surface types:** a second section, `surfaces`, tells what the special triangles do. See [Surfaces](#surfaces).

## Layout

The section starts with `u32 size`. A size of 4 means that there is no collision. All offsets are from byte 4 of the section, where this
header starts. The tables follow each other in the order of the offsets, filled to a multiple of 4 bytes.

### Header of S1 (28 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | triangle_count | Number of triangles |
| 0x04 | u32 | surface_count | Number of bytes in `triangle_surfaces` |
| 0x08 | u32 | grid | Offset of the first table of the [grid](#grid) |
| 0x0C | u32 | lists | Offset of the [lists](#lists) |
| 0x10 | u32 | triangles | Offset of `Triangle[triangle_count]` |
| 0x14 | u32 | visibility_lists | Offset of `u8[triangle_count]`: number of a [visibility](45-visibility.md) list, or 0xFF if there is none |
| 0x18 | u32 | triangle_surfaces | Offset of `u8[surface_count]`. See [Surface byte](#surface-byte) |

### Header of S2 and S3 (36 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | triangle_count | Number of triangles |
| 0x04 | u32 | surface_count | Number of bytes in `triangle_surfaces` |
| 0x08 | u32 | ground_part_count | Number of bytes in `ground_parts` |
| 0x0C | u32 | grid | Offset of the first table of the [grid](#grid) |
| 0x10 | u32 | lists | Offset of the [lists](#lists) |
| 0x14 | u32 | triangles | Offset of `Triangle[triangle_count]` |
| 0x18 | u32 | triangle_surfaces | Offset of `u8[surface_count]`. See [Surface byte](#surface-byte) |
| 0x1C | u32 | ground_parts | Offset of `u8[ground_part_count]`: number of the ground part at the triangle, or 0xFE if there is none |
| 0x20 | u32 | moving | Offset of the [moving part](#moving-part-s2), or 0 if there is none. In S3 it is always 0 |

Item `i` of a table belongs to triangle `i`. A triangle behind the end of `triangle_surfaces` has the value 0xFF, and behind the end of `ground_parts` 0xFE.

### Grid

Three levels of tables select a cell: first z, then y, then x. All tables have the same form:

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | count | Number of items |
| 0x02 | u16[count] | items | See the next table. 0xFFFF if there is nothing |

| Table | Index | Item |
|---|---|---|
| First, at `grid` | `z >> 8` | Offset of the second table from `grid`, in bytes |
| Second | `y >> 8` | Offset of the third table from `grid`, in bytes |
| Third | `x >> 8` | Index of the first item in `lists` |

An index that is not below `count` is an empty cell.

### Lists

A `u16` for each triangle of a cell. Bits 0 to 14 are the number of the triangle. Bit 15 is set in the **first** item of a list, so a list
ends in front of the next item with bit 15. The last list has only the item 0x8000. No cell leads to it: it only ends the list before it.

### Triangle (12 bytes)

| Offset | Type | Bits | Contents |
|---|---|---|---|
| 0x00 | u32 | 0 to 13 | x of corner `a` |
| | | 14 to 22 | x of corner `b` − x of corner `a`, signed |
| | | 23 to 31 | x of corner `c` − x of corner `a`, signed |
| 0x04 | u32 | | y, in the same form as x |
| 0x08 | u32 | 0 to 13 | z of corner `a` |
| | | 14 | S2 and S3: 1 if the triangle is water, else 0. See [Rules](#rules) |
| | | 15 | S2 and S3: 1 if the triangle is large, else 0. See [Rules](#rules) |
| | | 16 to 23 | z of corner `b` − z of corner `a`, unsigned |
| | | 24 to 31 | z of corner `c` − z of corner `a`, unsigned |

Corner `a` is the lowest corner. The normal `(c − a) × (b − a)` points to the outside.

### Moving part (S2)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | Number of ranges |
| 0x04 | s32[3] | position | Current x, y, z in ground units. 0 in the files |
| 0x10 | Range[count] | ranges | `u16 triangle_count, u16 first_triangle` |

To move the part, the game adds the difference between the new and the old position to all triangles of the ranges. Only one part of a level can move in this way.

| Entry | Ranges | Triangles in the ranges | Use |
|---|---|---|---|
| 40 | 2 | 1610 of 12706 | Moves together with a group of [moving ground parts](21-level-data.md#moving-ground-parts-28-bytes) |
| 72 | 1 | 880 of 4024 | Moves together with a group of moving ground parts |
| 26 | 15 | 13225 of 13399 | No code moves it |
| 48 | 133 | 10224 of 11992 | No code moves it. The level has no moving ground parts |

Because of an error in the game, y and z of the last triangle of each range do not change. When z changes, the game also clears the water flag of the triangle.

### Surfaces

The section `surfaces` is a [List](21-level-data.md#list). Each offset leads to a surface: `u32 type`, then its data. A sublevel uses the
list of the level.

### Collision animation

The list `collision` of the [scene](22-scene.md#animation-lists) has the form of an [Animation](42-ground-animation.md#animation), except for this:

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x04 | u16 | count | Number of triangles |
| 0x06 | u16 | first | First triangle |

A frame has 12 × `count` bytes. It has the form of `Triangle`, but the differences of z are signed. In S2 and S3, z has only
bits 0 to 12, and bit 13 is the water flag. The game writes the triangle with the lowest corner as corner `a`.

## Values

### Surface byte

| Bits | Contents |
|---|---|
| 0 to 5 | Index in `surfaces`, or 0x3F for a normal surface |
| 6 to 7 | S2 and S3: select one of four sounds of the level, for example for a step. In S1 they are 0 |

### Surface types of S1

| Type | Data | Description |
|---|---|---|
| 0 | u32 deadly, u32 sound | Hurts Spyro. If `deadly` is not 0, he loses all health. Water, lava and similar |
| 1, 2 | | In no file, but the game has code for them |
| 3 | u32[4] | Only in entry 39, where all values are 0. The game has no code for it |
| 4 | | Supercharge slope: Spyro gets very fast if he charges on it |
| 5 | | Barrier: makes a moby of class 234 |
| 6 | u32 level, u32 portal | Portal. If `level` is above 0x40, the portal goes back to the homeworld |
| 7 | u32 index | Electric floor: hurts Spyro while its current is on. An Electro Gnorc (class 461) with the same number switches it on and off |

### Surface types of S2 and S3

| Type | Data | Description |
|---|---|---|
| 0 | u32 deadly | Hurts Spyro. If `deadly` is not 0, he loses all health |
| 1 | u32 | Hurts Spyro. The game does not read the value |
| 2 | | Supercharge slope. In the speedways, Spyro supercharges on it when he lands from a flight. In other levels of S3 his charge becomes a supercharge. In entry 104 this works only after Spyro has egg 2 (the third egg) of the level |
| 3 | u32 hits | 0 in the files. The game sets bits here when something touches the triangle. The bits tell what it was, as in [`hits`](56-items.md#hits) of a moby |
| 4 | | Ice: Spyro slides. The game also draws the mirror image of Spyro and of gems below it |
| 5 | | Barrier: makes a moby of class 716. S3 has the code, but no file has the type |
| 6 | u32 portal | Portal |
| 7 | u32 | S2: hurts Spyro and throws him up. Only in the entries 66 and 68. S3: only in entry 156, where the value is 0 and the triangle has no effect. With another value it hurts Spyro there, but does not throw him up |
| 8 | | Ladder: Spyro can climb on it. In S2 he must learn it first |
| 9 | S3: u32 kind | Ramp: a supercharge over its end throws Spyro up. S3: also for the skateboard. See the next table |
| 10 | | Slippery slope: Spyro slides down until 16/60 second after he leaves it |
| 11 | u32 | Only in S3. In entry 136, a mammoth (class 62) attacks Spyro only while he is on it. In the entries 124, 154 and 158 no code reads it |
| 12 | u32 deadly | Only in S3, only in entry 156, where the value is 0. A ladder like type 8. If the value is not 0, it hurts Spyro while he climbs |

Kinds of a skateboard ramp (S3). Spyro must be faster than 0x800, and the button for the jump counts if it was pressed on the ramp:

| kind | Jump at the end of the ramp |
|---|---|
| 0 | A normal jump without the button. With the button it is the jump of kind 1 |
| 1 | Straight up, 0x800 faster: the game removes the speed toward the edge and moves Spyro a little back. So he comes down on the ramp again |
| 2 | A normal jump without the button. With the button Spyro is 0xF00 faster upward |
| 3 | No effect. Only in entry 120 |

## Rules

- A triangle is in the list of each cell that it can touch. A search tests only the lists of the cells near it.
- **Water:** The flag follows the texture of the ground: all triangles with a water texture have it. Most of them belong to parts of the
  ground with flag 1000. In such a part all triangles have the water flag, except some that move or have a [collision animation](#collision-animation). Some water is in parts without flag 1000, often together with other ground:
  it is a flat surface, and the collision is the same. Tests report the flag, so the caller can ignore the
  triangle or make a splash. Some tests ignore the triangle. In S1, the bit is always 0, but the code can ignore such triangles too.
- **Large:** The flag is 1 if a component of `(c − a) × (b − a)` is 0x6000 or more. The game then divides the edges by 2, because the product must fit
  into 16 bits.
- S1 searches the highest triangle below the camera and uses its visibility list. A number that is not below the number of lists
  means that there is no list.
- S2 and S3 store the ground part below a moby in the moby. They draw the moby only if that ground part is visible.
- The triangles of a collision animation contain random data in the level data. The game writes the first step before it uses them.
  Exception: in subfile 4 of entry 156 (S3) the first 188 triangles are never written, so their heights stay wrong. They belong to two
  large stone hands beside the path.
- Triangles with a surface type are in front of the others, because `surface_count` is a limit.
- In a few levels without a player, the index of a surface byte is not below the count of `surfaces`.

### Lowest height (S3)

A table in the executable, 0x800676E8, has an `s32[4]` for each [level index](11-wad.md#entry-numbers): the main level and its sublevels 1 to 3, in position units.

- If Spyro is below this height, he falls, the camera stays, and after 90 steps (3 seconds) he loses a life. The height does not matter while he is under water,
  while a hit throws him back, or when he has no health.
- The same happens if his x or y is below 0x800. Below the height 0x400 he loses the life at once.
- The value is 0 if the level has no such height.
