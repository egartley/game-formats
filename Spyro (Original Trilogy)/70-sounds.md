# Sounds

The sounds of a level are short: effects of mobys, steps, voices of enemies. Music and speech are in the [XA files](10-disc.md).

- **Location:** The list is the last section of the [level data](21-level-data.md). The samples are behind the VRAM image in
  [subfile 0](20-level.md#vram-image).

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | u32 | size | Size of the section, in bytes |
| 0x004 | u8[256] | numbers | Index in `sounds` for each sound number of the game code. If the level does not have the sound, it is 0xFF in S2 and S3, and 0 in S1 |
| 0x104 | u32 | count | Number of sounds |
| 0x108 | Sound[count] | sounds | One record of 20 bytes for each sound. See below |

A model has indexes of `sounds`, not sound numbers.

### Sound of S1 (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | offset | Start of the samples |
| 0x04 | u32 | loop | 1 if the sound repeats, else 0 |
| 0x08 | u16 | volume | 50 in all files. No effect: the game always starts a sound with a volume from its code |
| 0x0A | u16 | pitch | Sample rate. 0x1000 is 44100 Hz |
| 0x0C | u16 | steps | Number of different pitches, or 0 if the pitch is always `pitch` |
| 0x0E | u16 | step | Difference between two pitches. The game selects a random number from 0 to `steps` − 1 and multiplies it by `step` |
| 0x10 | s32 | way | How the game uses the product. See the next table |

| `way` | Pitch |
|---|---|
| 0 | Around `pitch`: `pitch − step × (steps >> 1) + product` |
| 1 | Up from `pitch`: `pitch + product`. In no file |
| 2 | Down from `pitch`: `pitch − product` |

### Sound of S2 and S3 (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | offset | Start of the samples |
| 0x04 | u16 | volume_far | Volume at `far` and behind it |
| 0x06 | u16 | volume_near | Volume up to `near` |
| 0x08 | u16 | near | Distance, in units of 4 position units |
| 0x0A | u16 | far | Distance, in units of 4 position units. Between `near` and `far` the volume changes linearly. If the two are the same, a sound with a place is silent, but this is in no file |
| 0x0C | u16 | pitch_low | Lowest sample rate. 0x1000 is 44100 Hz |
| 0x0E | u16 | pitch_high | Highest sample rate. The game selects a random number between the two |
| 0x10 | u8 | loop | 1 if the sound repeats, else 0 |
| 0x11 | u8 | priority | If all 24 channels are busy, a sound with a higher priority replaces one with a lower priority |
| 0x12 | u16 | unknown_12 | 0 in most sounds. The game does not read it |

### Samples

The samples are in the format of the sound hardware (ADPCM): blocks of 16 bytes with 28 samples of one channel.

| Offset | Type | Description |
|---|---|---|
| 0x00 | u8 | Bits 0 to 3 are the shift. Bits 4 to 7 are the number of the filter, 0 to 4 |
| 0x01 | u8 | Flags. See the next table |
| 0x02 | u8[14] | 4 bits for each sample, the low bits first |

| Flag | Description |
|---|---|
| 1 | This is the last block |
| 2 | In the last block: the sound repeats |
| 4 | The repeated part starts here |

`offset` is from the start of the samples of the level. In S2 these start 0x6000 bytes behind the VRAM image, because the
[picture of the pause menu](20-level.md#picture-of-the-pause-menu-s2) is between them.

### Sounds of the epilogue

Entry 12 of S2 is a sound list with its samples.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | u32 | samples | Start of the samples, 0x144 |
| 0x004 | u8[256] | numbers | 0 in this file |
| 0x104 | u32 | count | Number of sounds, 3 |
| 0x108 | Sound[count] | sounds | One record for each sound, in the form of S2 |

| Sound | Length | Use |
|---|---|---|
| 0 | 0.7 seconds | The code of the epilogue does not start it |
| 1 | 0.6 seconds | A page turns |
| 2 | 42.7 seconds, repeats | Music |

## Rules

- A sound ends at the first block with flag 1. If `loop` is 1, this block also has flag 2.
- Two sounds of the list can have the same samples.
- Exception: entry 96 of S2 does not have the first 0x6000 bytes.
