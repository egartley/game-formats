# Gates, portals and breakable parts

Mobys that let Spyro into another place, give him a power or break a part of the level. The page describes their [moby data](55-mobys.md#moby-data).

## Layout

### Power-up gate, S2

The classes 460 to 467: two pyramids that give Spyro a power for a short time. The classes are different only in their look.
Each defeated enemy with a value in `difficulty` gives its spirits to the gate. The gate opens when there are enough of them.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | path_count | Number of paths |
| 0x04 | u32[path_count] | paths | Offsets of the [paths](58-behavior.md#path) of the spirits. If the `value` of the last point is −1, the path ends at the gate, and the game puts this point there. Else the spirit goes on along path `value` & 0xFF from point `value` >> 8. |
| 0x58 | u32 | time | Duration of the power, in 1/60 second. The kinds 1 and 5 use it in another way, see below |
| 0x5C | u32 | pause | 0 in the file. The gate is off for this time, in 1/60 second. Only kind 1 sets it: 1 second |
| 0x60 | u32 | kind | Number of the power. See the next table |
| 0x64 | u32 | needed | Number of spirits. The game shows it at the gate |

The bytes between the paths and 0x58 are 0. With `kind` 5, `time` is the start speed of the jump upward, or 0 for the usual speed 0x1900.
With `kind` 1, the game writes to `time` how often Spyro came through the gate again without leaving the supercharge.

The `content` of the moby is the class of the picture in the gate.

| kind | content | Power | Levels |
|---|---|---|---|
| 0 | 11 | Invincibility: nothing hurts Spyro, also not lava | Skelos Badlands, Shady Oasis |
| 1 | 12 | Supercharge | Idol Springs, Hurricos, Fracture Hills, Robotica Farms |
| 2 | 13 | Superfly | Glimmer, Crystal Glacier, Magma Cone, Metropolis |
| 3 | 15 | Superflame | Aquaria Towers, Sunny Beach, Zephyr, Scorch |
| 4 | | The game puts a moby of class 14 in the mouth of Spyro | None |
| 5 | 19 | One high jump, at once | Colossus, Breeze Harbor, Mystic Marsh |
| 7 | 20 | Superfreeze | Cloud Temples |
| 10 | 15 | Superflame without a time limit | Dragon Shores |

### Power-up gate, S3

Class 460. It is always open: there are no spirits.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | time | Duration of the power, in 1/60 second |
| 0x04 | u32 | pause | 0 in the file. The gate is off for this time, in 1/60 second. Only kind 1 sets it: 1 second |
| 0x08 | u32 | kind | Number of the power. See the next table |

| kind | Power | Levels |
|---|---|---|
| 0 | Invincibility: nothing hurts Spyro | Evening Lake Home, Lost Fleet |
| 1 | Supercharge | None |
| 2 | Superfly | Sunrise Spring Home, Cloud Spires, Crystal Islands |
| 3 | Superfire | Midday Garden Home, Bamboo Terrace, Charmed Ridge |
| 10 | Superfire without a time limit | None |
| 11 | The powers of 2 and 3 together | Fireworks Factory, Super Bonus Round |

On the difficulty easy, `kind` 2 is 2 seconds longer until Spyro has egg 2 (the third egg) of the level.

### Portal, S3

Class 988, a moby of its own. The [portal](44-portals.md) of the level data has the view.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | level | [Level number](11-wad.md#entry-numbers) |
| 0x04 | s32 | both_sides | 1 if the name of the level and the number of eggs also show when the camera is behind the portal, else 0 |
| 0x08 | s32 | eggs | Number of eggs that open it, or 0 if it needs none |
| 0x0C | s32 | price | Number of the price of Moneybags, or −1 if there is none |
| 0x10 | s32 | animation | [Ground animation](42-ground-animation.md) that starts when it opens, or −1 if there is none |

### Gate of a sublevel, S3

Class 1022. There is one on each side of the way.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Box | enter | Spyro goes to the other sublevel here |
| 0x18 | Box | zone | In this box the game loads the other sublevel. It stops when Spyro is more than 0x400 outside |
| 0x30 | s32 | other_gate | Number of the moby that is the gate in the other sublevel |
| 0x34 | s32 | to | Number of the other sublevel, or 0 for the main part |
| 0x38 | s32 | enter_height | Height of box `enter` |
| 0x3C | s32 | zone_height | Height of box `zone` |
| 0x40 | s32 | from | Number of its own sublevel |
| 0x44 | s32 | state | State of Spyro after the change. 1 if it is state 7, else 0 for state 3 (he falls). It is 1 only in the gates of Cloud Spires that lead to sublevel 2 |
| 0x48 | s32 | flag | Number of a byte in the block at 0x80071570, which is part of the saved game. If it is 0, Spyro comes out in front of the playable character at the gate, who then talks to him. −1 if there is no such byte. Only gates that lead back to the main part have one |

### Breakable part of the level, S3 (0x28 bytes)

Class 999. It waits until Spyro hits a breakable [surface](60-collision.md). Then it makes the pieces and shows the broken part.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | surface | Number of the breakable surface |
| 0x04 | s32 | animation | [Ground animation](42-ground-animation.md) that shows the broken part |
| 0x08 | s32 | hits | The attacks that break it, bits as in [`hits`](56-items.md#hits) of the moby. −1 if every attack breaks it |
| 0x0C | s16 | class | Class of the pieces, or −1 if there are none |
| 0x0E | s16 | count | Number of the pieces, for `kind` 0 and 1 |
| 0x10 | s32 | kind | How the game makes the pieces. See the next table |
| 0x14 | s32 | points | Offset of the points: s32[3] for each piece |
| 0x18 | s32 | way | 1 if the part breaks when Spyro falls on it in state 0xF. With 0 and 2 it breaks by a hit. It is not 0 only in entry 118 |
| 0x1C | s32 | path | Offset of a path, for `kind` 2 |
| 0x20 | s32 | sound | Number of the common sound, or −1 if there is none |
| 0x24 | s32 | after_egg | 1 if it is already broken when the level starts and Spyro has egg 0 (the first egg) of the level, else 0 |

| `kind` | Pieces |
|---|---|
| 0 | Fragments that fly away |
| 1 | Mobys at `points` |
| 2 | One moby for each point of `path` |
