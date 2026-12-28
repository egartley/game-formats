# WAD archive

`WAD.WAD` contains all levels, overlays, cutscenes and pictures. The entries are not compressed.

| Subpage | Subject |
|---|---|
| [12 Overlay](12-overlay.md) | Code entries, encryption |
| [13 Picture](13-picture.md) | Picture entries |

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | Pair[256] | entries | Offset and size of each entry. Entry `n` is at index `n − 1`. |
| 0x800 | u8[] | data | Contents of the entries |

### Pair (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | offset | Position of the entry from the start of the WAD, in bytes. A multiple of 0x800. |
| 0x04 | u32 | size | Size of the entry in bytes, a multiple of 0x800. If the size is 0, the entry is empty and `offset` has no meaning. |

## Rules

- The entries that are not empty follow each other without a gap. The last one ends at the end of the file.
- An entry has no name and no type. The executable refers to entries by their position in the table.

### Entry numbers

The formulas use these numbers:

| Variable | Contents |
|---|---|
| `i` | Level index: 0 to 34 in S1, 0 to 28 in S2, 0 to 36 in S3 |
| `k` | S2: number of a cutscene between the worlds, 0 to 10 |
| `c` | S3: number of a cutscene, 0 to 20 |
| `n` | Number of a credits level: 0 to 19 in S1, 0 to 9 in S2, 0 to 11 in S3 |
| `p` | S3: number of a loading picture, 0 to 25. Entry 88 (17) is empty |

| Data | S1 | S2 | S3 |
|---|---|---|---|
| Level | `11 + 2 × i` | `16 + 2 × i` | `98 + 2 × i` |
| Overlay of the level | `10 + 2 × i` | `15 + 2 × i` | `99 + 2 × i` |
| Level container of a cutscene | | `74 + 2 × k` | `7 + 3 × c` |
| Overlay of a cutscene | | | `8 + 3 × c` |
| Cutscene | | See Cutscenes of S2 | `9 + 3 × c` |
| Level container of the title | 4 to 7, also for the intro and the endings | 96 | 7 (cutscene 0) |
| Level container of the credits | `83 + n` | `188 + n` | `184 + n` |
| Loading picture | | See [Picture](13-picture.md#raw-pictures) | `71 + p`, and 178 |

Cutscene 0 of S3 has no overlay. Cutscene 12 does not exist: its three entries are empty.

### Cutscenes of S2

Entry 97 is the cutscene of the title. A table in the executable at 0x80064914 (`u8` for each level index) has the number `v` of the others. It is 255 if the level has no cutscene.

- Levels: `97 + v` is the cutscene before the level, `98 + v` is the one after it. The game plays the first one at the first visit and when the
  player asks for it. It plays the second one when Spyro leaves the level and has completed it during this visit.
- Glimmer has `v` = 0. Entry 98 is the cutscene after it. It has no cutscene before it, because entry 97 is the title. If Spyro leaves Glimmer and was never in
  Summer Forest, the game plays the cutscene of level index 31 instead.
- The homeworlds and the levels of the bosses also have 0, but no cutscene of this kind.
- The level indexes `29 + k` only exist for the cutscenes between the worlds. Their cutscene is entry `97 + v + language`, with `v = 36 + 5 × k`. So each
  one has five entries. Only the entries for language 0 (English) and 1 (French) are not empty. They have the same length, camera, music and effects, but other
  voices and movements of the models. The language is always 0 in this version of the game, so it never plays the entries `98 + v`.

In S1 and S2 the overlay is in front of its level. In S3 it is behind its level.

In S1 the level index comes from the level number: `i = (number / 10 − 1) × 6 + number mod 10`. The first digit is the
homeworld from 1, and the second digit is the level in it. Level 0 of each homeworld is the homeworld itself.

In S2 and S3, a table in the executable (`u8` for each level index) has the level numbers. The first digit is again the homeworld.

| Game | Address of the table | Level numbers |
|---|---|---|
| S2 | 0x80064994 | 10 to 13, 21 to 23, 25, 26, 30 to 35, 41 to 46, 50 to 52, 55, 61, 62, 65, 66 |
| S3 | 0x80067014 | 10 to 18, 20 to 28, 30 to 38, 40 to 48, 50 |

[Appendix A](A-archives.md) lists the entries.

## Example

`WAD.WAD` of S1. Offsets are from the start of the file.

```
000  00 08 00 00  00 B0 01 00     entry 1     offset 0x800      size 0x1B000
008  00 B8 01 00  00 00 04 00     entry 2     offset 0x1B800    size 0x40000
...
048  00 28 7F 00  00 E0 00 00     entry 10    offset 0x7F2800   size 0xE000
050  00 08 80 00  00 30 38 00     entry 11    offset 0x800800   size 0x383000
```
