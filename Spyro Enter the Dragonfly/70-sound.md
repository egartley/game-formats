# Sound files

A CNK contains its sounds as SPU2 ADPCM, the standard sound compression of the PS2. Each sound has an ID.

| Subpage | Subject |
|---|---|
| [Sound lists](71-sound-lists.md) | The text files that connect an ID to a file, volume, rate and flags; dialog and language |
| [Use of sounds](72-sound-users.md) | Which files and events play a sound; voices of scripts |
| [Volume of sounds](73-sound-volume.md) | Volume settings, distance, left and right |

| File | Contents | Use |
|---|---|---|
| `.ilv` | Music, stereo | The game streams it from the disc |
| `.vag` | One voice or effect, mono | The game streams the voices. It plays the effects from the SPU file, not from here. |
| `.spu` | All effects of the CNK | The game loads it into sound memory with the level |
| `.spi` | Index of the `.spu` file | The game finds each effect with it |

- **Location:** members of the [CNK](10-cnk.md). The names of the SPI and SPU files are the name of the CNK with the extension `.spi` or
  `.spu`, for example `l_1_dd.spi`.

## Layout

### VAG file

The header is the standard VAG header. Its numbers are big-endian, unlike all other files of the game.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | char[4] | magic | `VAGp`, or 0 |
| 0x04 | u32 | version | 4 or 0x20. 0 if `magic` is 0. |
| 0x08 | u32 | zero | 0 |
| 0x0C | u32 | size | Size of `blocks` in bytes |
| 0x10 | u32 | rate | Sample rate in Hz: 11025, 22050 or 44100 |
| 0x14 | u8[12] | zero | 0 |
| 0x20 | char[16] | name | Name of the source file. Empty if `magic` is 0. |
| 0x30 | Block[size / 16] | blocks | The first block is silent: 16 bytes of 0 |

### ILV file

An ILV file has no header. The sound lists give its rate, 44100 Hz.

| Type | Name | Description |
|---|---|---|
| ChunkPair[] | pairs | `file size / 0x40000`, rounded down |
| u8[rest / 2] | last_first | Last part of the first channel. `rest` = `file size mod 0x40000`. |
| u8[rest / 2] | last_second | Last part of the second channel |

A ChunkPair (0x40000 bytes) has 0x20000 bytes of the first channel, then 0x20000 bytes of the second channel. Join the parts of
a channel. The result is a list of blocks. The first block of each channel is silent.

The first channel is the left one.

### SPI file

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | magic | 0xA20C9521 |
| 0x04 | u16 | version | 6 |
| 0x06 | u16 | count | Number of entries |
| 0x08 | Entry[count] | entries | The entries of the index |

### Entry (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | ID of the sound |
| 0x04 | u32 | offset | Offset in the SPU file |
| 0x08 | u32 | size | Size in bytes |

The index also has entries for streamed sounds, with the offset 0. The game does not use them. Their `size` is `file size − 0x30`, also for
ILV files. For voices, it is the size of one of the languages.

### SPU file

The effects one after the other, with no header and no space between them. Each one is equal to `blocks` of its VAG file.

### Block (16 bytes)

A block contains 28 samples.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | header | Bits 0–3: the shift, 0 to 12. Bits 4–7: the filter, 0 to 4. See [Filters](#filters). |
| 0x01 | u8 | flags | See [Block flags](#block-flags) |
| 0x02 | u8[14] | samples | Two 4-bit signed samples in each byte, the low bits first |

## Values

### Block flags

| Flag | Description |
|---|---|
| 1 | End. The SPU2 plays this block. Then it goes to the loop start if flag 2 is set, or stops if it is not. |
| 2 | Repeat. At the end block, the sound continues at the loop start. |
| 4 | Loop start. The SPU2 stores the address of this block. |

The files use these combinations:

| Sound | Flags of the blocks |
|---|---|
| Plays one time | 0, then 1 in the last block with sound. One more block follows, with the flags 7 or 0. Do not play it. |
| Loops | 0 in the silent block, 6 in the next block, 2 in the others, 3 in the last block. The loop is the full sound, without the silent block. |

In an ILV file, up to three blocks of 0 can follow the block with the flags 7.

### Filters

The coefficients for [Decoding](#decoding).

| Filter | c1 | c2 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 60 | 0 |
| 2 | 115 | −52 |
| 3 | 98 | −55 |
| 4 | 122 | −60 |

## Rules

- A sound plays from the SPU file if `stream` is 0 in its [sound list](71-sound-lists.md#layout). If not, it plays from its own file.
- The game reads only the first 0x4000 bytes of an SPI file, which is 1364 entries. All files are smaller.

### Decoding

Decode each channel separately. `s1` is the previous sample and `s2` the one before it. Both start at 0 and continue from block
to block. For each 4-bit sample `n` (−8 to 7):

```
s = (n × 4096 >> shift) + ((s1 × c1 + s2 × c2 + 32) >> 6)
s = clamp(s, −32768, 32767)
```

`>>` is an arithmetic shift. `s` is the 16-bit output sample.

## Example

`THE_HUB`, `mm27.vag`. Offsets are from the start of the file.

```
00  56 41 47 70     magic     VAGp
04  00 00 00 04     version   0x4
08  00 00 00 00     zero
0C  00 00 72 70     size      29296 (file size 29344)
10  00 00 2B 11     rate      11025
14  00 00 00 ...     zero
20  6D 6D 32 37 2E 57 41 56 ...  name  mm27.WAV
30  00 00 00 00 ...  silent block
40  07 00 20 22 01 01 21 F0 02 00 0F E2 01 2E 4E 53
      header: shift 7, filter 0. flags: 0. samples: 0, 64, 64, 64, 32, 0, ...
```

The start of the SPI file of `L_1_DD`:

```
00  21 95 0C A2     magic     0xA20C9521
04  06 00           version   6
06  87 00           count     135
08  01 00 00 00     id        1 (music, streamed)
0C  00 00 00 00     offset    0
10  50 0C CF 00     size      0xCF0C50
14  05 00 00 00     id        5
18  00 00 00 00     offset    0
1C  B0 43 00 00     size      0x43B0
```

