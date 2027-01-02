# Texts

All texts of the game are in `text.edb`. `gamestat.edb` has texts for developers. Other data refers to a text with its hashcode, 28xxxxxx or 22xxxxxx.
The [spreadsheet](70-spreadsheets.md) of kind 1 in the file points to the lists of texts.

- **Characters:** UTF-16, little-endian.
- **Languages:** each language has its own sections, and the game loads only the sections of the current language.

## Layout

### List of texts (8 + 16 × count bytes, then the strings)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | zero | 0 |
| 0x04 | u32 | count | |
| 0x08 | Text[count] | texts | In the order of the hashcodes |
| | String[count] | strings | In the same order, without space between them |

### Text (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | |
| 0x04 | s32 | text | Relative offset of the characters |
| 0x08 | s32 | settings | Relative offset of `speaker` |
| 0x0C | u32 | unknown_0C | 0xFFFFFFFF |

### String

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16[] | characters | Ends with two characters 0 |
| | | | Zeros up to a multiple of 4 |
| | u32 | speaker | Who says the text. 0 or 0xFFFFFFFF for nobody. See Speakers. |
| | u32 | flags | See Flags |

## Values

### Flags

The versions for other consoles and regions are in the same file. If no flag of a group is set, the text is for all of them.

| Flag | Group | Description |
|---|---|---|
| 1 | | With the function for help texts, the game gives the text box the size of the text, if the whole text fits. 2 and 4 would be other values of the same setting. |
| 100 | Console | Xbox (guess) |
| 200 | Console | PlayStation 2 |
| 400 | Console | GameCube (guess) |
| 800 | Console | A fourth platform (guess) |
| 1000 | Region | Not for this version: Europe, with British spelling (guess) |
| 2000 | Region | This version: America |

One text, 280000C8 ("Professor"), has the value 0x1900000. The game does not use these bits.

### Codes in a text

| Code | Description |
|---|---|
| `\n`, `\r` | New line. These are two characters: a backslash and a letter. The characters 0x0A and 0x0D have the same effect, but no text has them. |
| `~` and a letter | Picture of a button. See the next table. |
| `%i` and others | A number that the code inserts, as in the C function `printf` |
| `%Name%` | Only in `gamestat.edb`: a value for developers |

### Buttons

The pictures are textures of `panel.edb`. The table is in the executable at 0x43F658, with entries of 20 bytes: letter, texture, file, width and height.

| Letter | Texture | Size | Picture |
|---|---|---|---|
| A | 0600005D | 24 × 24 | Cross |
| B | 0600005C | 24 × 24 | Circle |
| X | 06000062 | 24 × 24 | Square |
| Y, E | 06000063 | 24 × 24 | Triangle |
| L | 0600005E | 26 × 20 | L1 |
| W | 0600005F | 26 × 20 | L2 |
| R | 06000060 | 26 × 20 | R1 |
| K | 06000061 | 26 × 20 | R2 |
| S | 06000080 | 26 × 14 | Rectangle without a name: SELECT (guess) |

### Languages

A section has the hashcode 08LLGGGG. The game calculates `LL` as 2 × language + 1.

| LL | Language number | Language |
|---|---|---|
| 01 | 0 | English |
| 05 | 2 | French |
| 07 | 3 | German |
| 09 | 4 | Italian |
| 0B | 5 | Spanish |
| 15 | 10 | Dutch. Not in `gamestat.edb`. |

Some texts of the other languages are still in English. Most texts of `gamestat.edb` are empty in other languages.

### Groups

`GGGG` is the group of texts. Group 0001 is always loaded. The game loads one other group for the current level, from the table at 0x43F4A8 in the executable
(pairs of a file and a section, until 0xFFFFFFFF).

| Group | Files |
|---|---|
| 0001 | All |
| 000A | `realm1a`, `realm1b`, `realm1c`, `realm1z` |
| 000B | `realm2a`, `realm2b`, `realm2c`, `realm2z` |
| 000C | `realm3a`, `realm3b`, `realm3c`, `realm3z` |
| 000D | `realm4a` to `realm4e`, `realm4z` |
| 0032 | Minigames: `mr1_spy` to `mr4_blk` |
| 003C | `credits` |

[Levels of the game](27-levels.md#levels) has the names of these files.

### Speakers

The table at 0x43E9D8 in the executable has pairs of a speaker and the text with the name, until 0.

| Speaker | Name | Speaker | Name |
|---|---|---|---|
| 56000001, 0F | Spyro | 56000018 | Red |
| 56000002, 0C | Hunter | 56000019 | Mecha Red |
| 56000003 | Ball Gadget | 5600001A | Elder Titan |
| 56000004, 0D | Blink | 5600001B | Elder Astor |
| 56000005 | Moneybags | 5600001E | Lily |
| 56000006 | Professor | 5600001F | Peggy |
| 56000007 | Elder Tomas | 56000020 | Phil |
| 56000008 | Elder Magnus | 56000021 | Turtle Mother |
| 56000009 | Yokel | 56000022 | Wally |
| 5600000A | Nanny | 56000023 | Mammoth |
| 5600000B | Fredneck | 56000024 | Bentley |
| 5600000E | Zoe | 56000025 | Otto |
| 56000010, 15 | Sgt. Byrd | 56000026 | Ice Princess |
| 56000011, 14 | Sparx | 56000027 | Teena |
| 56000012, 1C | Ember | 56000028 | Mergatroid |
| 56000013, 1D | Flame | 56000029 | Amp |
| 56000016 | Gnasty Gnorc | 5600002A | Aqua |
| 56000017 | Ineptune | 5600002B | Freezia |
| | | 5600002D | Trina, for help texts |

## Rules

- A list can have the same hashcode several times, one time for each console or region. The game takes the first one that fits.
- The search goes through the parts of the spreadsheet in their order, and skips sections that are not loaded.
- 28000000, 0 and 0xFFFFFFFF mean "no text".
- The lines of a text break as described in [Fonts](73-fonts.md#lines).

## Example

`text.edb`, first list. Offsets are from the start of the list.

```
0000  00 00 00 00   zero
0004  83 03 00 00   count           899
0008  00 00 01 22   hashcode        22010000
000C  2C 38 00 00   text            0x0C + 0x382C = 0x3838
0010  34 38 00 00   settings        0x10 + 0x3834 = 0x3844
0014  FF FF FF FF   unknown_0C
...
3838  59 00 65 00 73 00 00 00       "Yes"
3840  00 00 00 00   second 0, and zeros up to a multiple of 4
3844  FF FF FF FF   speaker         nobody
3848  00 00 00 00   flags           for all versions
```

## Unknown

See [Appendix D](D-unknown.md#spreadsheets-texts-and-fonts).
