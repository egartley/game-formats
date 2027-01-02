# EDB

An EDB contains the data of a level, an object or a screen: entities, textures, animations, maps and other types.
It has a header, one table for each type of data, and one or more sections with the data itself.

- **Location:** the files of type 0x01 in the [file list](11-file-list.md). Their extension is `.edb`.
- **Alignment:** sections start at a multiple of 0x800, the size of a sector.

| Subpage | Subject |
|---|---|
| [EDB records](13-edb-records.md) | Fields of the records in each table, detail levels of entities |

## Layout

Offsets of data are absolute: they count from the start of the EDB. Offsets of tables are [relative offsets](01-conventions.md#offsets).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[4] | magic | `MOEG` |
| 0x04 | u32 | hashcode | Same as in the file list |
| 0x08 | u32 | version | 240 |
| 0x0C | u32 | flags | Same as in the file list. See Flags. |
| 0x10 | u32 | time | Time when the file was made, in seconds since the start of 1970 (guess) |
| 0x14 | u32 | total_size | Size of the EDB |
| 0x18 | u32 | base_size | Size of the base part: the header, the tables and the first section |
| 0x1C | u32[6] | zero | 0 |
| 0x34 | u32 | debug_start | Start of the debug data (guess). Equal to `total_size`, because the debug data is not on the disc. |
| 0x38 | u32 | debug_end | End of the debug data (guess) |
| 0x3C | u32[6] | zero | 0. The game keeps addresses and counts here. |
| 0x54 | ArrayHeader | sections | Table of sections |
| 0x5C | ArrayHeader[14] | tables | One for each type of record. See Tables. |
| 0xCC | s32 | animated_count | Number of animated textures |
| 0xD0 | s32 | animated_textures | Relative offset of a list of u16 indexes in the table of textures. The game updates these textures in each frame. |
| 0xD4 | | | Tables, each found through its ArrayHeader |
| | u8[] | zero | 0, up to the first section |
| | | | Sections |

### ArrayHeader (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | count | Number of records |
| 0x02 | s16 | hash_count | Where to search for a global hashcode. See Hash tables. |
| 0x04 | s32 | records | Relative offset of the first record. The value is also set if `count` is 0. |

### Section (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | See Section hashcodes |
| 0x04 | u32 | start | Offset of the section |
| 0x08 | u32 | end | End of the section |
| 0x0C | u32 | runtime | 0. The game stores an address here. |

### Start of a section (16 bytes)

Each section starts with this structure. The data of the records follows.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | keep_end | End of the part that stays in memory. Equal to `end` in all sections. |
| 0x04 | u32 | types | Types of data in the section. See Tables, column Mask. |
| 0x08 | s32 | needs | Relative offset of a SectionList with the sections that this one needs. 0 in all sections. |
| 0x0C | s32 | needed_by | Relative offset of a SectionList with the sections that need this one. 0 in all sections. |

### SectionList (2 + 2 × count bytes)

No file uses this structure.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | count | Number of sections |
| 0x02 | u16[count] | sections | Indexes in the table of sections |

### Common part of a record (16 bytes)

All records start with these fields, except the records of the table of sections. Some types have more fields: see [EDB records](13-edb-records.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | See Hashcodes |
| 0x04 | u16 | section | Index of the section that contains the data. The game uses the bit 0x8000 as a flag in memory. It is 0 in all files. |
| 0x06 | u16 | debug_index | Index in the debug data. It has no effect, because the debug data is not on the disc. |
| 0x08 | u32 | offset | Offset of the data |
| 0x0C | u32 | runtime | 0. The game stores the address of the data here. |

## Values

### Tables

The type is the highest byte of a hashcode, without its highest bit. The mask is the bit in `types` of a section.

| Header | Record | Size | Type | Mask |
|---|---|---|---|---|
| 0x54 | Section | 0x10 | 0x08 | |
| 0x5C | Reference | 0x10 | 0x00 | 1000 |
| 0x64 | Entity | 0x14 | 0x02 | 1 |
| 0x6C | Animation | 0x20 | 0x03 | 10 |
| 0x74 | Skin | 0x1C | 0x0D | 20 |
| 0x7C | Script | 0x10 | 0x04 | 8 |
| 0x84 | Map | 0x10 | 0x05 | 2 |
| 0x8C | Animation mode | 0x14 | 0x09 | 80 |
| 0x94 | Animation set | 0x14 | 0x0A | 100 |
| 0x9C | Particle | 0x10 | 0x11 | 40 |
| 0xA4 | Swoosh | 0x10 | 0x19 | 800 |
| 0xAC | Spreadsheet | 0x14 | 0x14 | 200 |
| 0xB4 | Font | 0x10 | 0x07 | 400 |
| 0xBC | Without a known name. No file uses it. | 0x10 | 0x24 | 2000 |
| 0xC4 | Texture | 0x1C | 0x06 | 4 |

The mask of a section also has the bits of the data that references point to: 1 for an entity, 2 for a zone entity of a map, 200 for a spreadsheet.

### Flags

| Flag | Description |
|---|---|
| 1 | The EDB has animations |
| 2 | The EDB has entities |
| 4 | The EDB has maps |
| 8 | The EDB has scripts |
| 10, 20 | See [Appendix D](D-unknown.md#edb) |
| 40 | The EDB has fonts |
| 80 | The game loads the sections in the `needs` lists automatically. Not set in any file. |
| 10000000 | Set in all files |

### Hashcodes

| Hashcode | Description |
|---|---|
| Highest bit is 0, highest byte is not 0 | Global: other files and the code can use it to find the record |
| Highest bit is 1 | Local: the lower 24 bits are the index of the record in its table |
| 0 | References have no hashcode. They are found by index. |

- Global records are first in a table, in ascending order of their hashcode. The local records follow.
- A global hashcode can occur more than once in a table.

### Section hashcodes

| Hashcode | Description |
|---|---|
| 0x08000000 | First section |
| `0x08000000 + n` | Other section of a level or an object |
| `0x08020000 + n` | Sub-file group |
| `0x08000000 + (language << 16) + group` | Only in `text.edb` and `gamestat.edb`: [texts](72-text.md#languages) of one group in one language |
| 0x23 in the highest byte | Zone of a map that the game loads separately. No file uses it. |

## Rules

### Sections

- The table of sections is in ascending order of hashcode. The first section ends at `base_size`, and each other section starts where the previous one ends.
  The last section ends at `total_size`.
- The game loads the base part first. It loads another section when something needs it, and can remove it again.

### Hash tables

`hash_count` gives the method to find a global hashcode:

| `hash_count` | Method |
|---|---|
| Positive | Compare with the field `hashcode` of the first `hash_count` records |
| Negative | `−hash_count` values of u32 are directly before the first record. Value `i` is the hashcode of record `i`, or 0xFFFFFFFF if this record is local. |
| 0 | The table has no global records |

A parser can ignore `hash_count`, because the records have the same information.

### Finding a record

1. If the highest byte of the hashcode is 0, or its highest bit is 1, the lower 24 bits are the index. It is valid if it is less than `count`.
2. If not, search the global hashcodes as in Hash tables. The game uses a binary search if there are 4 or more.

### Address of the data

A section can be at any address in memory. The address of the data of a record is
`address of the section + offset − start`, with `start` from the table of sections.

### Objects

The data of most types is an object of the game engine. The first u32 in the data is its class:

| Class | Name in the game | Table |
|---|---|---|
| 0x102 | `EXGeoAnim` | Animations |
| 0x200 | `EXGeoAnimSkin` | Skins |
| 0x300 | `EXGeoScript` | Scripts |
| 0x500 | `EXGeoMap` | Maps |
| 0x601 | `EXGeoEntity` | Entities |
| 0x603 | `EXGeoSplitEntity` | Entities, references |
| 0x606 | `EXGeoInstanceEntity` | Entities |
| 0x608 | `EXGeoMapZoneEntity` | References |
| 0x700 | `EXGeoParticle` | Particles |

- [Entities](42-entities.md) describes the classes 0x601 to 0x608.
- When the game loads a section, it replaces the class with the address of a method table.
- The code also has the classes 0x000, 0x100, 0x201, 0x600, 0x607 and 0x800. No record in a file has them.
- The data of textures, animation modes, animation sets, swooshes, spreadsheets and fonts does not start with a class.

## Example

`chesthd.edb`. Offsets are from the start of the file.

```
0000  4D 4F 45 47            magic            "MOEG"
0004  4B 00 00 01            hashcode         0x0100004B
0008  F0 00 00 00            version          240
000C  0A 00 00 10            flags            0x1000000A: entities and scripts
0010  5E DC 31 41            time             1093786718
0014  00 90 01 00            total_size       0x19000
0018  00 90 01 00            base_size        0x19000
      ...
0054  01 00 01 00            sections         count 1, hash_count 1
0058  40 02 00 00                             0x58 + 0x240 = 0x298
      ...
0064  05 00 FC FF            entities         count 5, hash_count −4
0068  B0 00 00 00                             0x68 + 0xB0 = 0x118
      ...
0108  18 00 00 02            hash table       0x02000018
010C  66 00 00 02                             0x02000066
0110  67 00 00 02                             0x02000067
0114  33 02 00 02                             0x02000233
0118  18 00 00 02            entity 0         hashcode 0x02000018
011C  00 00                                   section 0
011E  03 00                                   debug_index 3
0120  60 13 00 00                             offset 0x1360
0124  00 00 00 00                             runtime 0
0128  00 00 00 00                             no detail levels
      ...
0800  00 90 01 00            start of section 0: keep_end 0x19000
0804  4D 00 00 00                             types 0x4D: entities, textures, scripts, particles
0808  00 00 00 00 00 00 00 00                 no section lists
0810  01 06 00 00            data of entity 1, class 0x601
```

## Unknown

See [Appendix D](D-unknown.md#edb).
