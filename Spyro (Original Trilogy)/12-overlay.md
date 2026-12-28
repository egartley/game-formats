# Overlay

An overlay contains MIPS code and data. The game loads the overlay behind the executable, always to the same address.
The entry is an image of the memory without a header. The [WAD](11-wad.md#entry-numbers) page gives the entry numbers.

| Game | Load address |
|---|---|
| S1 | 0x8007AA38 |
| S2 | 0x8006D264 |
| S3 | 0x800742D0 |

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | Number of the overlay. It is different in each overlay of a game. |
| 0x04 | u8[] | | Data and code. The order depends on the overlay. |

Many overlays have a table of addresses of functions or data after `id`.

### S3 level overlay

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | Number of the overlay |
| 0x04 | u32 | end | Address in memory of the end of the encrypted part. It is also the key. |
| 0x08 | u32[] | | Addresses of functions and data |

## Rules

The level overlays of S3 are encrypted. The other overlays are not.

1. Start at offset 0x1000. The bytes before it are not encrypted.
2. Replace each `u32` `word` by `word XOR end`.
3. Stop at offset `end − 0x800742D0`. The rest of the entry is 0.

The game does this only for levels, and only if the word at 0x08 is not 0. It is not 0 in any level overlay. The overlays of the cutscenes also have
a word there that is not 0, but they are not encrypted.

The game tests the code of most level overlays of S3, and of entries 2 and 70. See [Copy protection](14-protection.md).

## Example

Entry 99 of S3. Offsets are from the start of the entry.

```
0000   0C 00 00 00     id        0x0C
0004   D4 C8 08 80     end       0x8008C8D4, offset 0x18604
...
1000   D4 C8 08 80     0x8008C8D4 XOR end = 0x00000000
1004   D0 C8 2A 06     0x062AC8D0 XOR end = 0x86220004   lh $v0, 4($s1)
1008   BC C8 AC A7     0xA7ACC8BC XOR end = 0x27A40068   addiu $a0, $sp, 0x68
```
