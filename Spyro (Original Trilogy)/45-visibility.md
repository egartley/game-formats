# Visibility

The visibility data tells which parts of the [ground](41-ground.md) and the [sky](43-sky.md) the game must draw for a position of the
camera. Without data for a position, the game tests all parts. It is in the [level data](21-level-data.md), in Spyro 3 also in the
models.

## Layout of Spyro 1

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | 4: no visibility data |
| 0x04 | u32 | sky_part | Offset of the second table from byte 4 of the section |
| 0x08 | u32 | count | |
| 0x0C | u32[count] | offsets | Lists for the ground, from byte 4 of the section |
| | u32 | sky_count | At 0x04 + `sky_part` |
| | u32[sky_count] | sky_offsets | Lists for the sky, from the position of `sky_count` |

A list is a series of `u8` numbers of parts. 0xFF ends the list. The [collision triangle](60-collision.md) below the camera has the
number of the list.

## Layout of Spyro 2 and Spyro 3

`ground_visibility` and `sky_visibility` have the same form: `u32 size`, then the root of a tree. A size of 8 or less means that there is
no data.

The root is a cube with an edge of 0x40000 position units and a corner at 0. Each node divides its cube into 8 cubes. After 7
divisions, a cube has an edge of 0x800.

### Node

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | size | Size of this node, without its children |
| 0x01 | u8 | children | Bit i is set if child i exists. Not in a node of the last level |
| 0x02 | u16 | first_child | Offset from this node. Only if `children` is not 0 |
| | u8[] | hide | Numbers of parts, each larger than the one before |
| | u8[] | show | Numbers of parts, up to `size` |

- The lists are at 0x04, at 0x02 if `children` is 0, and at 0x01 in the last level.
- `hide` ends at 0xFF, or in front of a number that is not larger than the one before. 0xFF is not a part.
- Child number = 4 × (upper half of x) + 2 × (upper half of y) + (upper half of z).
- The existing children of a node follow each other in the order of their numbers. The next child is at the start of a child + its `size`.

## Rules

- The search starts with no visible parts. In each node on the way, the game first removes those of `hide`, then adds those of
  `show`.
- The search ends at a node with `children` = 0 or in the last level. If a necessary child does not exist, the game tests all parts.
