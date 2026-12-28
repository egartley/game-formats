# Visibility

The visibility data tells which parts of the [ground](41-ground.md) and the [sky](43-sky.md) the game must draw for a position of the
camera. Without data for a position, the game tests all parts. In S1 and S2 it is in the [level data](21-level-data.md).
In S3 it is in subfile 2 of the [level](20-level.md), in the data of a sublevel, and in the level data of the credits levels.

## Layout of S1

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | Size of the section. It is 4 if there is no visibility data |
| 0x04 | u32 | sky_part | Offset of the second table from byte 4 of the section |
| 0x08 | u32 | count | Number of lists for the ground |
| 0x0C | u32[count] | offsets | Offset of each list for the ground from byte 4 of the section |
| | u32 | sky_count | Number of lists for the sky. This field is at `0x04 + sky_part` |
| | u32[sky_count] | sky_offsets | Offset of each list for the sky from the position of `sky_count` |

A list is a series of `u8` numbers of parts. 0xFF ends the list. The [collision triangle](60-collision.md) below the camera has the
number of the list.

## Layout of S2 and S3

`ground_visibility` and `sky_visibility` have the same form: `u32 size`, then the root of a tree. A size of 8 or less means that there is
no data.

The root is a cube with an edge of 0x40000 position units and a corner at 0. Each node divides its cube into 8 cubes. After 7
divisions, a cube has an edge of 0x800.

### Node

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | size | Size of this node, without its children |
| 0x01 | u8 | children | Bit `i` is set if child `i` exists. A node of the last level does not have this field |
| 0x02 | u16 | first_child | Offset of the first child from the start of this node. Only if `children` is not 0 |
| | u8[] | hide | Numbers of the parts that this node hides, each larger than the one before |
| | u8[] | show | Numbers of the parts that this node shows, up to the end of the node |

- `hide` starts at 0x04. It starts at 0x02 if `children` is 0, and at 0x01 in the last level.
- `hide` ends at 0xFF, or in front of a number that is not larger than the one before. 0xFF is not a part.
- The number of a child is `4 × X + 2 × Y + Z`. `X` is 1 if the child is in the upper half of x, else 0. `Y` and `Z` are the same for y and z.
- The existing children of a node follow each other in the order of their numbers. The next child is behind the `size` bytes of a child.

## Rules

- The search starts with no visible parts. In each node on the way, the game first removes those of `hide`, then adds those of
  `show`.
- The search ends in the last level or at a node where `children` is 0. If a necessary child does not exist, the game tests all parts.
