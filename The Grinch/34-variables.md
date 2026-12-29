# Variables

[Behavior lists](30-behavior.md) use two sets of variables, saved bits, and object references.

## Sets

| Name | Size | Lifetime |
|---|---|---|
| `L[n]` | 512 bytes | The game clears them when it loads a level |
| `G[n]` | Bytes. If `n` is even and less than 49: u16. | Saved data |
| Saved bit `n` | 1512 bits, in the bytes G[412] to G[600] | Saved data |

- Saved bit `n` is bit `n mod 8` of `G[412 + n / 8]`.
- A u16 in `G[n]` uses the bytes `n` and `n + 1`. Bit operations and copies between variables use only one byte.

## Saved variables

Only the known variables are in these tables. Areas are in this order: Whoville, Whoforest, dump, Wholake.

### Player and settings

| Variable | Contents |
|---|---|
| G[0] | u16: number of rotten eggs |
| G[2] | u16: number of all gifts, maximum 3000 |
| G[4], G[6], G[8], G[10] | u16: number of gifts in each area, maximum 500, 750, 750, 1000 |
| G[12] | u16: number of the cutscene to play |
| G[50] | 1 while a demo plays |
| G[51] | Level number for action 62. 64 at the start of a new game. |
| G[52] | Cheats. Bit 1: open all areas. Bit 2: 200 eggs. Bit 4: all gadgets. Bit 20: all moves. |
| G[54] | 3 after the game loads saved data |
| G[57] | Selected save slot, 1 to 6 |
| G[59] | [Language setting](11-bzz.md#member-types) |
| G[60] | Bit 2: a second controller is connected |
| G[61] | Button configuration, 0 to 3 |
| G[63] | Sound volume, 0 to 0x80 |
| G[64] | Music volume, 0 to 0x50 |
| G[65] | Bit 1: vibration is on |
| G[66] | Sound output: 0 is stereo, 1 is mono |
| G[70] | If it is not 0, the [controller test](31-commands.md#controller-test-op-58) is false for the players, and black bars are at the top and bottom of the screen. Rules write 1 to start this and 0xFFF0 to end it: the bars then move out, and the variable counts up to 0. |
| G[73] | Bits 1 and 2: player 1 and player 2 have no health. Bit 4: a projectile that the player shoots in the look-around view flies in the direction of the camera. |
| G[74] | Current area: 0 is Mount Crumpit, 2 Whoville, 4 Whoforest, 8 the dump, 0x10 Wholake |
| G[75] | Bit 4: player 2 is the active player at the start of the level. Bit 10: small game for two players. Bit 40: repeat of this game (guess). |
| G[76], G[77] | Health of player 1 and player 2 at the start of the next level |
| G[79] | Entrance at which the player arrives in a level. Logic objects test it and move the player. |
| G[82] | Open areas. Bit 4: Whoforest. Bit 8: dump. Bit 10: Wholake. Bit 20: the missions for the sleigh parts. Whoville is always open. |

### Gadgets and moves

| Variable | Contents |
|---|---|
| G[84] | Gadgets in the selection. Bit number `n` − 1 is for gadget `n` of G[86]. |
| G[85] | Bit 20: the player can use the binoculars. Bit 40: the player can use the marine mobile. |
| G[86] | Selected gadget: 1 is the slime shooter, 2 the rotten egg launcher, 3 the rocket spring, 4 the octopus climbing device, 5 the grinch copter |
| G[87] | If it is not 0, the player does a special action. With all values except 9, the look-around view cannot start. |
| G[88] | Gadget model in the hands of the player: 0 is no model, 1 the slime shooter, 2 the rotten egg launcher |
| G[89] | 1 while the player cannot use gadgets |
| G[90] | Phase of the use of a gadget: 3 is for the rocket spring, 5 for the grinch copter (guess) |
| G[91] | Countdown in seconds. The game shows it and subtracts 1 each second. |
| G[92] | 4 while the player wears a costume or uses a vehicle (guess). The player then cannot use the bad breath. |
| G[99] | Moves that the player learned, see the next table |
| G[100] | Gadgets that the player built. Bit 1: binoculars. Bit 2: rotten egg launcher. Bit 4: rocket spring. Bit 8: slime shooter. Bit 10: octopus climbing device. Bit 20: marine mobile. Bit 40: grinch copter. |
| G[137] | Number of gadgets in the selection |
| G[149] | Number of hearts of stone, 0 to 4. Each heart increases the maximum health. |
| G[156] to G[162] | Number of blueprint parts, see below |

| Bit of G[99] | Move | Button |
|---|---|---|
| 1 | Bad breath | Square |
| 2 | Pancake | Cross during a jump |
| 4 | Hold an object to push it | Triangle |
| 8 | Change to Max | Select |
| 10 | Sneak | Triangle and a direction |
| 20 | Max moves with the controller | Directions, cross |

| Variable | Blueprint | Parts |
|---|---|---|
| G[156] | Binoculars | 4 |
| G[157] | Rotten egg launcher | 4 |
| G[158] | Slime shooter | 9 |
| G[159] | Grinch copter | 16 |
| G[160] | Rocket spring | 9 |
| G[161] | Octopus climbing device | 9 |
| G[162] | Marine mobile | 16 |

### Missions

| Variable | Contents |
|---|---|
| G[83] | Items that the player found and that the screen must show. The game clears each bit when it shows the item. Bit 2: sleigh part. Bit 8: blueprint part. Bit 40: heart of stone. |
| G[102], G[103] | Completed missions, see the next table |
| G[104] to G[107] | Keys and other objects that the player found in each area (guess) |
| G[143] | Mail that the player shuffled, maximum 5 |
| G[144] | Gifts that the player collected in the sleigh ride of `WRSX01` |
| G[147], G[148] | Two numbers on the screen in the small games and the sleigh ride. 0xFF hides a number. |
| G[152] to G[155] | Number of completed missions in each area. The door to the next area opens at 3. |
| G[163], G[164], G[165] | Best result in `MGBB01`, `MGCR01`, `MGPR01`. For `MGBB01` it is a score, for the others a time. |
| G[179] | 1 when G[2] is 3000 or more, the sum of G[152] to G[155] is 22 or more, and bit 80 of G[103] is set |
| G[183] | Result of [action 88](33-actions.md#progress-action-88), the progress of the player in % |

| Variable | Bit | Mission | Level |
|---|---|---|---|
| G[102] | 1 | Shuffle the mail | `WVPO01` |
| G[102] | 2 | Statue of the mayor | `WVCH01` |
| G[102] | 4 | Clock of the countdown to Christmas | `WVCT01` |
| G[102] | 8 | Glue in the snow cannon | `WFCA01` |
| G[102] | 10 | Skis of the mayor | `WFCC01` |
| G[102] | 20 | Fireworks in the cake | `WFFC01` |
| G[102] | 40 | Rats in the house of the mayor | `WDCA01` |
| G[102] | 80 | Stinky gas | `WDCA01` |
| G[103] | 1 | Shave the guardian | `WDSG01` |
| G[103] | 2 | Short circuit in the power plant | `WDIPP01` |
| G[103] | 4 | Feed robot parts to the computer | `WDCA01` |
| G[103] | 8 | Tie the bed of the mayor to the motorboat | `CCWLMC` |
| G[103] | 10 | Marine mobile | `WLUW01` |
| G[103] | 40 | Steal all gifts | `WRSX01` |
| G[103] | 80 | Santa | `CCEND2` |

These variables count the parts of a mission. The maximum is 10.

| Variable | Counts |
|---|---|
| G[109] | Snowmen |
| G[110] | Posters of the mayor |
| G[111] | Houses with eggs |
| G[112] | Christmas trees |
| G[113] | Fireworks in the cake |
| G[114] | Beehives in cabins |
| G[115] | Food from birds |
| G[116] | Robot parts |
| G[117] | Stinky gas |
| G[141] | Thistles in shorts |
| G[142] | Tents |
| G[150] | Canoes |
| G[166] | Rats |

These variables keep the progress in one level:

| Level | Variables |
|---|---|
| `WVCH01` | G[178] |
| `WVCT01` | G[129], G[130], G[131], G[170] |
| `WFCA01` | G[132], G[133] |
| `WDIPP01` | G[135] |
| `WDOPP01` | G[184] |
| `WDSG01` | G[145] |
| `WLSC02` | G[138] |
| `WLMC01` | G[139], G[140] |
| `WLUW01` | G[146]: number of parts, 0 to 5 |

## Level variables

Most level variables have a different meaning in each level. Only variables that the code of the game uses, or that have the same meaning in all levels, are in this table.

| Variable | Contents |
|---|---|
| L[9] | If it is not 0, a menu is open and the game is paused |
| L[18] | Number of the menu text on the screen |
| L[26] to L[29] | Values of the options menu: stereo or mono, music volume, sound volume, vibration |
| L[39] | Result of the last command for the memory card |
| L[41] | Command for the memory card: 4 is new game, 5 load, 6 save. The game sets it to 0 after the command. |
| L[52] | If it is not 0, action 45 reads the save slots again and sets it to 0 |
| L[55] | Bit 1: ignore the controller for the players |
| L[96], L[98] | Meter for an action: value from 0 to 0x80, and flags. Bit 1 of L[98] shows the meter. |
| L[101] | 1 during a cutscene |
| L[109] to L[118] | 1 if the line of this mission in the menu has a check mark |
| L[140] | Blueprint image that the menu shows: [index](10-disc.md#images) of the image, or 0xFF for no image |
| L[144] to L[149] | Progress in % of save slots 1 to 6. Action 45 writes them. |
| L[150] to L[155] | Area of save slots 1 to 6, as G[74]. Action 45 writes them. |
| L[510], L[511] | Private bytes of each object. The game exchanges them while the lists of the object run. |

## Object references

An object reference is a u32. The low 16 bits are the id. The flags change how the game finds the object.

| Id | Object |
|---|---|
| 0, 1, 8, 0E, 10 | Active player |
| 9, 0F | Other player |
| 2 | Player 1. Not found while bit 1 of G[73] is set. |
| 3 | Player 2. Not found while bit 2 of G[73] is set. |
| 4 | Nearest player |
| 5 | Farthest player |
| 6, 7 | As 4 and 5, but without y |
| 0A | The player that this object selected with [flag 40 of op 57](31-commands.md#object-test-op-57). If there is none, the active player, which is then selected. |
| 0B | Last object that touched this object |
| 0C | This object |
| 0D | Remembered object |
| Other | First object with this id |

If there is only one player, 0A and 4 to 7 give the active player. After [flag 200000 of op 56](31-commands.md#without-flag-80000000), the id of the stored object finds this object first, until the list ends.

| Flag | Meaning |
|---|---|
| 00008000 | The nearest object with the id |
| 20000000 | All objects with the id |
| 40000000 | A child with the id. Id 0: any child. Id 0A: a player. |
| 80000000 | The parent, if it has the id. Id 0: the parent with any id. Id 0A: only if the parent is a player. |
