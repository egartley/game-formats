# BZZ archive

A BZZ file contains compressed members. The disc has 41 BZZ files.

Credit for reverse-engineering the format:

- [https://problemkaputt.de/psx-spx.htm#cdromfilecompressionbzz](https://problemkaputt.de/psx-spx.htm#cdromfilecompressionbzz)
- [https://github.com/Yavin7/python-bzz](https://github.com/Yavin7/python-bzz)

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | u32 | version | 1 in all files |
| 0x004 | u32 | reservation | Distance in memory from the start of member 1 to the work area of member 4, in bytes |
| 0x008 | u32 | count | Number of members |
| 0x00C | Member[count] | members | Member table |
| | | | Zeros up to 0x7FC |
| 0x7FC | s32 | checksum | Sum of the bytes 0x000 to 0x7FB, each read as s8 |
| 0x800 | | | Member data, in table order |

### Member (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | type | See Member types |
| 0x04 | u32 | packed_size | Compressed size in bytes |
| 0x08 | u32 | padded_size | `packed_size`, rounded up to a multiple of 0x800 |

## Values

### Member types

| Type | Contents | Language setting |
|---|---|---|
| 1 | Level script | |
| 3 | Sound samples, text, textures | |
| 4 | Sound bank header, models, animations, collision, other level data | |
| 5 | French speech | 1 |
| 6 | English speech | 0 |
| 7 | German speech | 2 |
| 8 | Spanish speech | 3 |
| 9 | Italian speech | 4 |
| A | Speech in an unknown language | 5 |
| B | Same data as type 6 | 6 |

### Member order

| Order | Files |
|---|---|
| 1, 3, 4 | 21 |
| 1, 3, 6, 5, 7, 8, 9, A, B, 4 | 20 |

## Rules

- Each member is one [LZSS](12-lzss.md) stream. Zeros fill the space after it.
- The game does not load an archive if the checksum is incorrect.
- The game loads only the speech member of the current language setting.
- `MGBB01.BZZ` has 0x6000 zero bytes after the last member.

## Example

`LEVEL/WV/WVDT01.BZZ`:

```
000  01 00 00 00                            version      1
004  40 0D 03 00                            reservation  0x30D40
008  0A 00 00 00                            count        10
00C  01 00 00 00  70 BB 00 00  00 C0 00 00  type 1, packed 0xBB70,  padded 0xC000
018  03 00 00 00  EC 82 0A 00  00 88 0A 00  type 3, packed 0xA82EC, padded 0xA8800
...
7FC  45 FE FF FF                            checksum     -443
800  0B 00 77 C2 ...                        member 1, LZSS stream
C800                                        member 3
```

## Unknown

See [Appendix D](D-unknown.md#bzz-archive).
