# WAD archive

`WAD.WAD` contains all levels, overlays, cutscenes and pictures. The entries are not compressed.

| Subpage | Subject |
|---|---|
| [12 Overlay](12-overlay.md) | Code entries, encryption |
| [13 Picture](13-picture.md) | Picture entries |

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | Pair[256] | entries | Entry n is at index n − 1 |
| 0x800 | u8[] | data | |

### Pair (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | offset | From the start of the WAD, a multiple of 0x800 |
| 0x04 | u32 | size | In bytes, a multiple of 0x800. 0 = the entry is empty. |

## Rules

- The entries that are not empty follow each other without a gap. The last one ends at the end of the file.
- An entry has no name and no type. The executable refers to entries by their position in the table.

### Entry numbers

`i` is the level index, `c` is the number of a cutscene from 0 to 20, `p` is the number of a loading picture from 0.

| Data | Spyro 1 | Spyro 2 | Spyro 3 |
|---|---|---|---|
| Level | 11 + 2 × i | 16 + 2 × i | 98 + 2 × i |
| Overlay of the level | 10 + 2 × i | 15 + 2 × i | 99 + 2 × i |
| Level container of a cutscene | | 74 + 2 × k | 7 + 3 × c |
| Overlay of a cutscene | | | 8 + 3 × c |
| Cutscene | | See below | 9 + 3 × c |
| Title | | 96 | 7 (cutscene 0) |
| Level container of the credits | 83 + n | 188 + n | 184 + n |
| Loading picture | | See [Picture](13-picture.md#raw-pictures) | 71 + p |

Cutscene 0 of Spyro 3 has no overlay. Cutscene 12 does not exist: its three entries are empty.

### Cutscenes of Spyro 2

Entry 97 is the cutscene of the title. A table in the executable at 0x80064914 (`u8` for each level index) has the number `v` of the others. 255: none.

- Levels: `97 + v` is the cutscene before the level, `98 + v` is the one after it. The game plays the first one at the first visit and when the
  player asks for it. It plays the second one when Spyro leaves the level and has completed it during this visit.
- Glimmer has `v` = 0. Entry 98 is the cutscene after it. It has no cutscene before it, because entry 97 is the title. If Spyro leaves Glimmer and was never in
  Summer Forest, the game plays the cutscene of level index 31 instead.
- The homeworlds and the levels of the bosses also have 0, but no cutscene of this kind.
- Level index 29 + k, `k` from 0 to 10: these levels only exist for their cutscene, `97 + v + language`. The values are 36, 41, 46 ... 86: each
  one has five entries. Only the entries for language 0 (English) and 1 (French) are not empty. They have the same length, camera, music and effects, but other
  voices and movements of the models. The language is always 0 in this version of the game, so it never plays the entries `98 + v`.

In Spyro 1 and 2 the overlay is in front of its level. In Spyro 3 it is behind its level.

In Spyro 1 the level index comes from the level number: `i = (number / 10 − 1) × 6 + number mod 10`. The first digit is the
homeworld from 1, and the second digit is the level in it. Level 0 of each homeworld is the homeworld itself.

In Spyro 2 and Spyro 3, a table in the executable (`u8` for each level index) has the level numbers. The first digit is again the homeworld.

| Game | Address of the table | Level numbers |
|---|---|---|
| Spyro 2 | 0x80064994 | 10 to 13, 21 to 23, 25, 26, 30 to 35, 41 to 46, 50 to 52, 55, 61, 62, 65, 66 |
| Spyro 3 | 0x80067014 | 10 to 18, 20 to 28, 30 to 38, 40 to 48, 50 |

[Appendix A](A-archives.md) lists the entries.

## Example

`WAD.WAD` of Spyro 1. Offsets are from the start of the file.

```
000  00 08 00 00  00 B0 01 00     entry 1     offset 0x800      size 0x1B000
008  00 B8 01 00  00 00 04 00     entry 2     offset 0x1B800    size 0x40000
...
048  00 28 7F 00  00 E0 00 00     entry 10    offset 0x7F2800   size 0xE000
050  00 08 80 00  00 30 38 00     entry 11    offset 0x800800   size 0x383000
```
