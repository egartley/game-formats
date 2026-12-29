# Disc

## Files

| File | Contents |
|---|---|
| `SYSTEM.CNF` | Start file of the PlayStation. It starts `SLUS_011.97`. |
| `SLUS_011.97` | Executable (PS-X EXE) |
| `LEVEL/*/*.BZZ` | Levels. [BZZ archives](11-bzz.md). |
| `LEVEL/*/CC/*.BZZ` | Cutscene stages (guess) |
| `CC/*.BZZ` | Introduction, end and credits |
| `TITLE/*.BZZ` | Title screen, language selection |
| `LOADING/*.BZZ` | Three screens that the game shows one after the other when it starts |
| `TIM/*.TIM` | [Images](#images) of blueprints, and one floor texture |
| `XA/MUSIC.XA` | [Music](#music) |
| `XA/SPEECHES.XA` | [Speech and streamed animations](51-streams.md) |
| `DUMMY.DAT` | 33516000 zero bytes |

[Appendix A](A-archives.md) gives the contents of each archive.

### Level codes

The name of a level file is an area code, then a level code. The area names are from the texts in the game.

| Code | Area |
|---|---|
| MC | Mount Crumpit |
| WV | Whoville |
| WF | Whoforest |
| WD | The Dump |
| WL | Wholake |
| WR | Rides (guess) |
| MG | Minigames |
| CC | Cutscenes |

## Executable

| Property | Value |
|---|---|
| Load address | 0x80010300 |
| Start address | 0x80010308 |
| Size of the code and data | 0x7F800 |
| Header | 0x800 bytes |

## Level numbers

The game does not use file names. The executable has a table of 70 files at 0x800839E4.
Each entry is `u32 first_sector, u32 size`. The level number is the index in this table.
The numbers that are not in the next table have no file: their entry has only zeros.

| Number | File | First sector | Size |
|---|---|---|---|
| 0 | `TITLE/TITLE.BZZ` | 174 | 397312 |
| 2 | `TITLE/LANGUAGE.BZZ` | 17462 | 120832 |
| 5 | `LEVEL/MC/MCCAVE01.BZZ` | 371 | 1667072 |
| 6 | `LEVEL/MC/MCCOMP01.BZZ` | 1185 | 196608 |
| 7 | `LEVEL/WV/WVDT01.BZZ` | 14698 | 1939456 |
| 8 | `LEVEL/WV/WVCH01.BZZ` | 13372 | 1470464 |
| 9 | `LEVEL/WV/WVCT01.BZZ` | 14090 | 1245184 |
| 10 | `LEVEL/WV/WVPO01.BZZ` | 15645 | 1484800 |
| 11 | `LEVEL/WF/WFCA01.BZZ` | 5222 | 2074624 |
| 12 | `LEVEL/WF/WFCC01.BZZ` | 6235 | 2084864 |
| 13 | `LEVEL/WF/WFFC01.BZZ` | 7253 | 1529856 |
| 14 | `LEVEL/WD/WDCA01.BZZ` | 2050 | 1728512 |
| 15 | `LEVEL/WD/WDIPP01.BZZ` | 2894 | 1503232 |
| 16 | `LEVEL/WD/WDOPP01.BZZ` | 3628 | 1546240 |
| 17 | `LEVEL/WD/WDSG01.BZZ` | 4383 | 1714176 |
| 18 | `LEVEL/WL/WLSC01.BZZ` | 10032 | 1603584 |
| 19 | `LEVEL/WL/WLSC02.BZZ` | 10815 | 1406976 |
| 20 | `LEVEL/WL/WLCC01.BZZ` | 8375 | 1595392 |
| 22 | `LEVEL/WL/WLMC01.BZZ` | 9154 | 1798144 |
| 23 | `LEVEL/WL/WLUW01.BZZ` | 11502 | 1255424 |
| 24 | `LEVEL/WR/WRBIKE01.BZZ` | 12261 | 1017856 |
| 25 | `LEVEL/WR/WRSX01.BZZ` | 12758 | 1253376 |
| 26 | `LEVEL/MG/MGPR01.BZZ` | 1756 | 598016 |
| 27 | `LEVEL/MG/MGBB01.BZZ` | 1283 | 550912 |
| 28 | `LEVEL/MG/MGCR01.BZZ` | 1552 | 417792 |
| 29 | `LEVEL/MC/CC/CCMCCAVE.BZZ` | 16614 | 1212416 |
| 33 | `LEVEL/WV/CC/CCWVCT.BZZ` | 16371 | 159744 |
| 34 | `LEVEL/WV/CC/CCWVPO.BZZ` | 16449 | 337920 |
| 35 | `LEVEL/WF/CC/CCWFCA.BZZ` | 8001 | 444416 |
| 37 | `LEVEL/WF/CC/CCWFFC.BZZ` | 8218 | 319488 |
| 46 | `LEVEL/WL/CC/CCWLMC.BZZ` | 17521 | 221184 |
| 47 | `LEVEL/WL/CC/CCWLUW.BZZ` | 12116 | 294912 |
| 53 | `LOADING/SCREEN01.BZZ` | 24 | 57344 |
| 54 | `LOADING/SCREEN02.BZZ` | 52 | 86016 |
| 55 | `LOADING/SCREEN03.BZZ` | 94 | 59392 |
| 62 | `CC/CCEND2.BZZ` | 33996 | 622592 |
| 63 | `CC/CCEND3.BZZ` | 34300 | 290816 |
| 64 | `CC/CCINTRO2.BZZ` | 34442 | 296960 |
| 65 | `CC/CCINTRO3.BZZ` | 34587 | 352256 |
| 66 | `CC/CCINTRO4.BZZ` | 34759 | 278528 |
| 67 | `CC/CREDITS.BZZ` | 34895 | 106496 |
| 68 | `XA/MUSIC.XA` | 163163 | 133637888 |
| 69 | `XA/SPEECHES.XA` | 34947 | 299512576 |

- [Behavior lists](30-behavior.md) use the level number to go to a level (op 56 with flag 1000, action 77).
- The sizes of the XA files are for 2336 bytes in each sector.

## Images

The TIM files are standard TIM images.

| File | Size in pixels | Colors |
|---|---|---|
| `FLOOR` | 64 × 64 | 256 |
| `BI`, `BPRINT`, `GC`, `LS`, `MM`, `OCD`, `REL`, `RS`, `SG` | 192 × 96 | 16 |

The images of 192 × 96 are blueprints. All images use the same position (64, 0) in video memory.
A second table at 0x80083C1C gives the place of 8 images on the disc. Its entries have the same form as in the table of files.
`FLOOR` and `LS` are not in this table.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| File | `BI` | `REL` | `RS` | `SG` | `OCD` | `MM` | `GC` | `BPRINT` |

## Music

`XA/MUSIC.XA` contains 24 tracks in 6 groups. The sectors of the four tracks of a group alternate, and each track has its own XA audio channel.

- Track numbers start at 2. Action 7E uses these numbers.
- `group = (track − 2) / 4`, rounded down. `channel = (track − 2) mod 4`.
- Two tables of u16 in the executable give the lengths:

| Table | Index | Unit |
|---|---|---|
| 0x80085790 | `group + 2` | Sectors |
| 0x800857A0 | `track` | 4 sectors |

- The first sector of a group is the sum of the lengths of all groups before it.
- The game plays 75 sectors in each second.

| Track | Group | Channel | First sector of the group | Sectors | Seconds |
|---|---|---|---|---|---|
| 2 | 0 | 0 | 0 | 6724 | 90 |
| 3 | 0 | 1 | 0 | 4964 | 66 |
| 4 | 0 | 2 | 0 | 9444 | 126 |
| 5 | 0 | 3 | 0 | 4200 | 56 |
| 6 | 1 | 0 | 9484 | 4840 | 65 |
| 7 | 1 | 1 | 9484 | 9060 | 121 |
| 8 | 1 | 2 | 9484 | 9484 | 126 |
| 9 | 1 | 3 | 9484 | 2192 | 29 |
| 10 | 2 | 0 | 19008 | 2368 | 32 |
| 11 | 2 | 1 | 19008 | 9344 | 125 |
| 12 | 2 | 2 | 19008 | 4900 | 65 |
| 13 | 2 | 3 | 19008 | 5236 | 70 |
| 14 | 3 | 0 | 28392 | 6104 | 81 |
| 15 | 3 | 1 | 28392 | 8736 | 116 |
| 16 | 3 | 2 | 28392 | 4636 | 62 |
| 17 | 3 | 3 | 28392 | 5864 | 78 |
| 18 | 4 | 0 | 37168 | 7116 | 95 |
| 19 | 4 | 1 | 37168 | 7356 | 98 |
| 20 | 4 | 2 | 37168 | 4144 | 55 |
| 21 | 4 | 3 | 37168 | 3868 | 52 |
| 22 | 5 | 0 | 44564 | 10504 | 140 |
| 23 | 5 | 1 | 44564 | 12604 | 168 |
| 24 | 5 | 2 | 44564 | 12604 | 168 |
| 25 | 5 | 3 | 44564 | 12604 | 168 |

## Unknown

See [Appendix D](D-unknown.md#disc).
