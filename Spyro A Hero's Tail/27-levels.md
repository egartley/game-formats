# Levels of the game

The executable gives each level its name, its place in the game, the files that it needs and its picture for the map screen. The [map](20-maps.md) itself does not have this information.

Addresses on this page are in the executable, `SLUS_208.84`. The offset in the file is `address − 0x100000 + 0x1000`.

## Levels

There is no table of the levels. At the start, the code creates one object for each level, in the order of `index`. The saved game uses `index` for the state of a level.

- **Realm, number:** place in the game. The number 6 is the boss of a realm, 8 to 11 are the minigames with Spyro, Sparx, Sgt. Byrd and Blinky.
- **Map:** the map in the EDB. Without a hashcode, see [Map of a level](#map-of-a-level).
- **Files:** what the game loads for the level. For every level, it also loads the file of the level itself, the files of the character, and `pickups`, `butterfl`, `trina`, `gems`, `vase` (list at 0x426E00).

| Index | Realm | Number | Name | File | Map | Files |
|---|---|---|---|---|---|---|
| 0 | 1 | 11 | Completely Swamped | `mr1_blk` |  | `mr1_blk`, `pickups`, `gems` |
| 1 | 1 | 10 | Island Speedway | `mr1_sgt` |  | `mr1_sgt`, `pickups`, `gems` |
| 2 | 1 | 9 | Cavern Chaos | `mr1_spx` |  | `mr1_spx`, `pickups`, `gems`, `hornets`, `butterfl` |
| 3 | 1 | 8 | Critter Calamity | `mr1_spy` |  | `mr1_spy`, `pickups`, `gems`, `birdbomb`, `swampbat` |
| 4 | 2 | 11 | All Washed Up | `mr2_blk` |  | `mr2_blk`, `pickups`, `gems`, `trpspidr` |
| 5 | 2 | 10 | Cloudy Speedway | `mr2_sgt` |  | `mr2_sgt`, `pickups`, `gems` |
| 6 | 2 | 9 | Outlandish Inlet | `mr2_spx` |  | `mr2_spx`, `pickups`, `gems`, `hornets`, `butterfl` |
| 7 | 2 | 8 | Turtle Turmoil | `mr2_spy` |  | `mr2_spy`, `pickups`, `gems`, `snapcrab`, `vulture` |
| 8 | 3 | 11 | Snowed Under | `mr3_blk` |  | `mr3_blk`, `pickups`, `gems` |
| 9 | 3 | 10 | Iceberg Aerobatics | `mr3_sgt` |  | `mr3_sgt`, `pickups`, `gems` |
| 10 | 3 | 9 | Frosty Flight | `mr3_spx` |  | `mr3_spx`, `pickups`, `gems`, `hornets`, `butterfl` |
| 11 | 3 | 8 | Iced TNT | `mr3_spy` |  | `mr3_spy`, `pickups`, `gems` |
| 12 | 4 | 11 | Mined Out | `mr4_blk` |  | `mr4_blk`, `pickups`, `gems` |
| 13 | 4 | 10 | Lava Palaver | `mr4_sgt` |  | `mr4_sgt`, `pickups`, `gems` |
| 14 | 4 | 9 | Sparx Will Fly | `mr4_spx` |  | `mr4_spx`, `pickups`, `gems`, `hornets`, `butterfl`, `birdimp` |
| 15 | 4 | 8 | Storming the Beach | `mr4_spy` |  | `mr4_spy`, `pickups`, `gems`, `bowmanr4`, `warr4shd` |
| 17 | 2 | 2 | Sunken Ruins | `realm2b` |  | `realm2b`, `sparx`, `pickups` |
| 18 | 2 | 3 | Cloudy Domain | `realm2c` | 0500000C | `realm2c`, `pickups` |
| 19 | 2 | 3 | Cloudy Domain | `realm2c` | 0500000B | `realm2c`, `pickups` |
| 20 | 1 | 3 | Dragonfly Falls | `realm1c` |  |  |
| 21 | 1 | 2 | Crocovile Swamp | `realm1b` |  | `realm1b`, `sparx`, `pickups`, `switch`, `butterfl`, `critdrag` |
| 22 | 1 | 1 | Dragon Village | `realm1a` |  | `realm1a`, `sparx`, `pickups`, `gems`, `butterfl`, `switch` |
| 28 | 4 | 4 | Dark Mine | `realm4d` |  | `realm4d`, `sparx`, `pickups` |
| 29 | 3 | 1 | Frostbite Village | `realm3a` | 05000009 | `realm3a`, `sparx`, `pickups` |
| 30 | 1 | 6 | Gnasty's Cave | `realm1z` |  | `gnasty`, 08000001, `sheep`, `switch` |
| 31 | 3 | 3 | Ice Citadel | `realm3c` |  | `realm3c`, `sparx`, `pickups`, `gems` |
| 32 | 4 | 6 | Red's Lair | `realm4z` |  | `mechared`, `fleshred`, `switch`, `robo4sml` |
| 33 | 3 | 2 | Gloomy Glacier | `realm3b` |  | `realm3b`, `sparx`, `pickups` |
| 38 | 4 | 5 | Red's Laboratory | `realm4e` |  | `realm4e`, `sparx`, `pickups` |
| 39 | 3 | 6 | Red's Chamber | `realm3z` |  | `bossred`, 08000001, `c52_r3z`, `rabbit`, `critspin`, `spyronpc` |
| 42 | 4 | 1 | Stormy Beach | `realm4a` |  | `realm4a`, `sparx`, `pickups` |
| 43 | 2 | 1 | Coastal Remains | `realm2a` |  | `realm2a`, `sparx`, `pickups` |
| 58 | 4 | 2 | Molten Mount | `realm4b` |  | `realm4b`, `sparx`, `pickups` |
| 59 | 4 | 3 | Magma Falls Top | `realm4c` | 0500000B | `realm4c`, `sparx`, `pickups` |
| 60 | 4 | 3 | Magma Falls Top | `realm4c` | 0500000C | `realm4c`, `sparx`, `pickups` |
| 61 | 4 | 3 | Magma Falls Bottom | `realm4c` | 0500000D | `realm4c`, `sparx`, `pickups` |
| 62 | 2 | 6 | Watery Tomb | `realm2z` |  | `ineptune`, 08000001, `pickups` |

A hashcode 08xxxxxx after a file is a [section](12-edb.md#sections) of this file that the game also loads. The list of `realm1c` is empty.
The player is the ball gadget in the map 0500000B of `realm2c`, in the map 0500000C of `realm4c` and in `r1linkac`. The other map of `realm2c`, 0500000C, is the level on foot.

The name is the [text](72-text.md) at `0x426E30 + 4 × ((realm − 1) × 11 + number − 1)`. Only the map 0500000D of `realm4c` has its own text, 28000821.
The names of the realms are the four texts at 0x426E18: Dragon Kingdom, Lost Cities, Icy Wilderness, Volcanic Isle.

### Map of a level

A level without a hashcode in the column Map uses the first map of its file. Three levels have an intro map, 0500000A, and an objective:

| File | Objective |
|---|---|
| `realm1a` | 44000061 |
| `realm2a` | 440000E0 |
| `realm3a` | 4400011A |

- While the [objective](24-trigger-values.md#objectives-and-tasks) is not done, the game loads the map 0500000A.
- After that, it loads the first map of the file that is not 0500000A. In `realm2a`, this is the second map, 85000001.

Most minigames have two maps, 05000003 and 05000004, for "Easy" and "Hard". The harder one is 05000004 (guess).

### Other levels

These objects have no realm. The files with `link` in their name are the ways between two levels of a realm, and the game uses them all. `credits`, `shop` and `titles` are also parts of the game.
The others are tests, and the game has no normal way to them (guess).

| Index | File | Name in the executable | Files |
|---|---|---|---|
| 16 | `credits` | Credits | `credits`, `pickups`, `gems`, `drageld1`, `drgeldr2`, `drgeldr3`, `drgeldr4`, `c80_r4z` |
| 23 | `r1linkab` | Map_R1LinkAB |  |
| 24 | `r1linkac` | Map_R1LinkAC |  |
| 25 | `hogwarts` | Map_Example |  |
| 26 | `test_dp` | test_dp |  |
| 27 | `test_sc` | Map_MorphEnv |  |
| 34 | `playroom` | Playroom | `test_jp`, `sparx`, `pickups`, `chicken`, `butterfl`, `spyrofx` |
| 35 | `model` | Model Viewer | `model`, `sparx`, `pickups` |
| 36 | `test_tl` | test_tl | `test_tl`, `pickups`, `gems` |
| 37 | `test_pb` | test_pb | `test_pb`, `pickups`, `gems` |
| 40 | `test_mf` | Rock Golem (Boss1) | `test_mf`, `sparx`, `pickups` |
| 41 | `shop` | Shop | `shop`, `pickups`, `mnybags` |
| 44 | `r2linkab` | Map_R2LinkAB |  |
| 45 | `r2linkac` | Map_R2LinkAC |  |
| 46 | `test_js` | test_js | `test_js`, `chicken`, `butterfl`, `sparx`, `pickups` |
| 47 | `test_ka` | test_ka | `test_ka`, `pickups`, `mnybags` |
| 48 | `test_nb` | test_nb |  |
| 49 | `test_nb` | test_nb2 |  |
| 50 | `test_sj` | Test_sj | `test_sj`, `sparx`, `pickups`, `tstgrunt`, `01000015` |
| 51 | `01000020` | Platform Area | `01000020`, `sparx`, `pickups`, `tstgrunt`, `sentryax` |
| 52 | `test_bch` | TestBeach | `test_bch`, `sparx`, `pickups`, `tstgrunt`, `sentryax`, `sentrysw`, `crocvile`, `critdrag`, `switch` |
| 53 | `testball` | Ball Gadget Test Level (TestBall) | `testball`, `spyro`, `sparx`, `pickups` |
| 54 | `titles` | Titles | `titles` |
| 55 | `r4linkbc` | Map_R4LinkBC |  |
| 56 | `r4linkcd` | Map_R4LinkCD |  |
| 57 | `r4linkde` | Map_R4LinkDE |  |

The files 01000015 and 01000020 are not on the disc.

## Characters

The files that the game loads for the character of the player, and the [sound bank](75-sound.md#slots).

| Character | Name | Files | Bank |
|---|---|---|---|
| 1 | Spyro | `spyro`, `sparx`, `spyrofx`, `cannon`, `gadgets` | 1AE00025 |
| 2 | Hunter | `hunter`, `sparx`, `spyrofx` | 1AE00026 |
| 3 | Sparx | `sparx`, `spyrofx` | 1AE00025 |
| 4 | Blinky | `blinky`, `sparx`, `spyrofx` | 1AE0002A |
| 5 | Sgt. Byrd | `sgtbird`, `sparx`, `spyrofx` | 1AE00025 |
| 6 | ball gadget | `ballgdgt`, `gadgets` | 1AE00027 |
| 7 | Ember | `spyro`, `sparx`, `spyrofx`, `cannon`, `gadgets` | 1AE00025 |
| 8 | Flame | `spyro`, `sparx`, `spyrofx`, `cannon`, `gadgets` | 1AE00025 |

The characters 1, 7 and 8 have the speaker 56000001 in [trigger scripts](26-trigger-instructions.md#characters).

## Start points

A [start point](24-trigger-values.md#start-point-41000003) is a hashcode 4Axxxxxx. The same hashcode can be in each level. The level starts at 4A000000 if the code does not select a different one.
The table at 0x43F600 has the names of 11 start points, as pairs of a hashcode and the address of the name.

| Start point | Name |
|---|---|
| 4A000000 | START |
| 4A000001 to 4A000006 | Restart1 to Restart6 |
| 4A000101 to 4A000104 | Test1 to Test4 |
| 4A00000B | No name. The map screen shows it as a shop. |
| 4A000012 | No name. The map screen shows it with a different picture. |

The map screen uses the texture 060000A6 for 4A00000B and 060000A5 for 4A000012, both from `panel.edb`.

## Map screen

The table at 0x43EB68 has the areas of the map screen. The number of its entries is a u32 at 0x4FB288. Each level has one entry of each kind, and `realm4c` has one of each kind for two of its maps. The bosses and the minigames have none.

### Area (52 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | level | EDB file |
| 0x04 | u32 | map | Map in this file, or 0xFFFFFFFF for all |
| 0x08 | u32 | kind | 0: picture of the level. 1: the parts that the player has visited. The code also draws the kind 2, like 0, but no entry has it. |
| 0x0C | u32 | file | EDB with the texture: `minimaps.edb` for the kind 0, `panel.edb` for the kind 1 |
| 0x10 | u32 | texture | |
| 0x14 | f32 | x1 | Position in the level |
| 0x18 | f32 | z1 | |
| 0x1C | f32 | x2 | Position in the level |
| 0x20 | f32 | z2 | |
| 0x24 | f32[4] | | Kind 0: `u1`, `v1`, `u2`, `v2`. Kind 1: `size`, 0, `cell_x`, `cell_z`. |

**Kind 0.** (x1, z1) and (x2, z2) are two points in the level, and (u1, v1) and (u2, v2) are the same points in the picture. The units are half pixels, so a texture with 256 pixels has 512 units:

- `u = u1 + (x − x1) × (u2 − u1) / (x2 − x1)`
- `v = v1 + (z − z1) × (v2 − v1) / (z2 − z1)`

The picture covers everything outside the level. The level itself is transparent, and shows what the kind 1 draws behind it.

**Kind 1.** The area is divided into cells. The saved game has one bit for each cell. The game sets the bit when the player is in the cell, and then draws the texture at the center of the cell, from −`size` to +`size` in units of the screen.

- `columns = floor(|x2 − x1| / cell_x) + 1`, `rows = floor(|z1 − z2| / cell_z) + 1`
- `cell = columns × floor((z − z2) / cell_z) + floor((x − x1) / cell_x)`
- The bits of the areas follow each other in the order of the table: an area starts after `columns × rows` bits of each earlier area of the kind 1.
- The game never sets the bit of cell 0.

## Minigames

Each minigame gives the display a list of things to do. Minigames without a list have their own code.

### Goal (24 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | type | [Type](23-trigger-types.md) of the objects |
| 0x04 | u32 | subtype | The objects report it. It is not always a subtype of a trigger: 42000035 is a gate that gives time. |
| 0x08 | u32 | texture | In `panel.edb` |
| 0x0C | u32 | text | |
| 0x10 | u32 | flags | See the next table |
| 0x14 | s32 | value | Goal for the flags 10, 20 and 40 |

| Flag | Description |
|---|---|
| 1 | The display shows the number of things that are done. Without it, those that are left. |
| 10, 20, 40 | The goal is `value`, not the number of objects. The three flags count in different ways. |
| 4, 8, 80, 200, 400 | See [Appendix D](D-unknown.md#levels) |

The code of `mr1_spy`, `mr2_spy` and `mr4_spy` adds the flag 40, 10 or 20, and sets `value` to the `goal`, or `goal − 1` for the flag 40, from the [spreadsheet](71-value-sheets.md#minigames-14000023).

| File | Address | Goals |
|---|---|---|
| `mr1_blk` | 0x439E60 | Dark Shards (41000115 4200006A, flags 408) |
| `mr1_sgt` | 0x439E88 | Rings (41000092 42000001, flags 80), Time-Gates (41000092 42000035, flags 80), Targets (41000026 42000001, flags 0), Gnorcs (4100010D 42000001, flags 0), Vultures (41000045 42000001, flags 0) |
| `mr1_spy` | 0x439F28 | Supplies (4100007D 42000001, flags 209) |
| `mr2_blk` | 0x439F58 | Dark Shards (41000115 4200006A, flags 408) |
| `mr2_sgt` | 0x439F88 | Rings (41000092 42000001, flags 80), Time-Gates (41000092 42000035, flags 80), Turrets (41000122 42000060, flags 0), Balloon-a-rangs (41000197 42000001, flags 0), Vultures (41000045 42000001, flags 0) |
| `mr2_spy` | 0x43A028 | Turtles (410000B8 410000B7, flags D) |
| `mr3_blk` | 0x43A058 | Dark Shards (41000115 4200006A, flags 408) |
| `mr3_sgt` | 0x43A080 | Rings (41000092 42000001, flags 80), Time-Gates (41000092 42000035, flags 80), Yetis (4100016D 42000001, flags 0), Gem Thieves (41000016 42000001, flags 0), Albatrosses (41000045 42000001, flags 0) |
| `mr4_blk` | 0x43A130 | Dark Shards (41000115 4200006A, flags 408) |
| `mr4_sgt` | 0x43A158 | Rings (41000092 42000001, flags 80), Time-Gates (41000092 42000035, flags 80), Targets (41000026 42000001, flags 0), Gnorcs (4100010D 42000001, flags 0), Fire Birds (41000045 42000001, flags 0) |
| `mr4_spy` | 0x43A200 | Gnorcs (410000B8 42000001, flags D) |

The pause screen also explains power-ups: pairs of a text and a texture of `panel.edb`. The five at 0x43EB40 are for the Sparx minigames, the one at 0x4FB230, Blink Bomb, is for the Blinky minigames.

## Other tables

| Address | Entry | Contents |
|---|---|---|
| 0x4397D8 | u32 file, u32 map (0xFFFFFFFF), u32 texture | 18 pictures of levels in `panel.edb`, for the list of saved games |
| 0x43F4A8 | u32 file, u32 section | [Texts](72-text.md#groups) of a level, until 0xFFFFFFFF |
| 0x43F430 | u32 text, u32 bit, u32 address | Menu for the minigames in the gallery: four characters. The address leads to four pairs of a text and a file. |

## Example

The third area of the map screen, for `realm1b`, at 0x43EBD0.

```
43EBD0  39 00 00 01   level    `realm1b`
43EBD4  FF FF FF FF   map      all
43EBD8  01 00 00 00   kind     1: visited parts
43EBDC  28 00 00 01   file     `panel.edb`
43EBE0  A3 00 00 06   texture
43EBE4  00 00 F4 C2   x1       -122.0
43EBE8  00 00 39 44   z1       740.0
43EBEC  00 00 AA 43   x2       340.0
43EBF0  00 80 C7 43   z2       399.0
43EBF4  00 00 00 42   size     32.0
43EBF8  00 00 00 00
43EBFC  00 00 A0 41   cell_x   20.0
43EC00  00 00 A0 41   cell_z   20.0
```

columns = floor(462 / 20) + 1 = 24, and rows = floor(341 / 20) + 1 = 18. So this area has 432 bits.

## Unknown

See [Appendix D](D-unknown.md#levels).
