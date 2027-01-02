# File list

The file list is the index of the listed files. It gives the name, hashcode, size and location of each one.

- **Location:** `DATA/FILELIST.BIN` on the [disc](10-disc.md). The contents of the listed files are in `DATA/FILELIST.000`.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | version | 7. The game stops in an endless loop if the value is different. |
| 0x04 | u32 | file_size | Size of the file list in bytes |
| 0x08 | s32 | count | Number of entries |
| 0x0C | u16 | unknown_0C | 1 |
| 0x0E | u16 | last_data_file | Number of the last data file. The value is 0, thus the only data file is `FILELIST.000`. |
| 0x10 | u32 | name_table | [Relative offset](01-conventions.md#offsets) of the name table, or 0 if there are no names |
| 0x14 | Entry[count] | | |
| | u32[count] | names | Name table. Each value is the relative offset of a name. The order is the same as for the entries. |
| | u8[] | | Encrypted names, each with an encrypted zero byte at the end. See Names. |
| | u8[] | zero | 0, up to a multiple of 4 bytes |

### Entry (20 + 8 × location_count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | Size of the listed file in bytes. An EDB can be larger. See Size of an EDB. |
| 0x04 | u32 | hashcode | See Hashcodes |
| 0x08 | u32 | version | Version of the format. See Versions. |
| 0x0C | u32 | flags | For an EDB, the same as [in its header](12-edb.md#flags). 0 for other files. |
| 0x10 | u32 | location_count | Number of locations. 1 in all entries. |
| 0x14 | Location[location_count] | | The game keeps the first four. If there are fewer, it repeats the first one. |

### Location (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | offset | Offset in the data file, a multiple of 0x800 |
| 0x04 | u32 | data_file | Number of the data file. 0 in all entries. |

## Values

### Hashcodes

The highest byte gives the type of the listed file. The game ignores the highest bit in this test.

| Highest byte | Description |
|---|---|
| 0x01 | EDB |
| 0x21 | MUSX. See [Hashcodes of the files](75-sound.md#hashcodes-of-the-files). |
| 0x81 | File without its own hashcode: `0x81000000 + i`, where `i` is the index of the entry |
| 0xFF | Only `test_sg.edb`, with 0xFFFFFFFF. The game replaces it as described in Rules. |

A hashcode of type 0x81 can change when the file list changes. `titles.bin` has the index 322 and the hashcode 0x81000142.

### Versions

| Version | Files |
|---|---|
| 240 | EDB |
| 4 | MUSX |
| 0 | Other files |

## Rules

### Names

A name is the full path on the computer of the developers, such as `x:\spyro\binary\_bin_ps2\realm1c.edb`.
For the entry `i` and the byte `k` of its name, both counted from 0:

`character = (byte − i − k + 0x16) & 0xFF`

Stop after the character with the value 0. The comparison of names in the game ignores the difference between uppercase and lowercase.

### Size of an EDB

For an EDB, `size` is only the size of the base part. Its other [sections](12-edb.md#sections) follow directly in the data file.
The field `total_size` in the header of the EDB gives the size of all parts.

### Data file

- Each listed file starts at a multiple of 0x800. The listed files follow in the order of their entries, without free sectors.
- The bytes between the end of a listed file and the next sector are not always 0. They do not belong to a file.
- The name of a data file is the name of the file list with a different extension: the number with three digits.

### Loading

The game changes the entries in memory:

1. If the type is not 0x01 or 0x21, the hashcode becomes `0x81000000 + i`.
2. If the type is 0x01 and the version is not 240 or 0, the hashcode also becomes `0x81000000 + i`.
3. The game sets the highest bit of `flags`. It clears this bit if an EDB has a version that is not 240 or 0, or if a MUSX has a version
   that is not 4, 0 or 0xFFFFFFFF. A search ignores files without this bit.
4. It sorts the entries by hashcode, and then finds them with a binary search.

## Example

`DATA/FILELIST.BIN`. Offsets are from the start of the file.

```
0000  07 00 00 00               version         7
0004  C0 7C 00 00               file_size       31936
0008  AF 01 00 00               count           431
000C  01 00                     unknown_0C      1
000E  00 00                     last_data_file  0
0010  28 2F 00 00               name_table      0x0010 + 0x2F28 = 0x2F38
      entry 0
0014  00 40 35 00               size            0x354000
0018  3A 00 00 01               hashcode        0x0100003A
001C  F0 00 00 00               version         240
0020  0F 00 00 10               flags           0x1000000F
0024  01 00 00 00               location_count  1
0028  00 00 00 00               offset          0
002C  00 00 00 00               data_file       0
      ...
2F38  BC 06 00 00               names[0]        0x2F38 + 0x06BC = 0x35F4
      ...
35F4  62 25 48 60 5E ... 0E     name 0          "x:\sp...", then 0
```

The first byte is `(0x62 − 0 − 0 + 0x16) & 0xFF` = 0x78 = "x". The second is `(0x25 − 0 − 1 + 0x16) & 0xFF` = 0x3A = ":".

## Unknown

See [Appendix D](D-unknown.md#file-list).
