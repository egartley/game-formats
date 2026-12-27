# Sounds

The short sounds of a level: effects of objects, steps, voices of enemies. Music and speech are in the [XA files](10-disc.md).

- **Location:** the list is the last section of the [level data](21-level-data.md). The samples are behind the VRAM image in
  [subfile 0](20-level.md#vram-image).

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | u32 | size | |
| 0x004 | u8[256] | numbers | Index in `sounds` for each sound number of the game code. 0xFF: none (Spyro 1: 0) |
| 0x104 | u32 | count | |
| 0x108 | Sound[count] | sounds | |

Models have indexes of `sounds`, not sound numbers.

### Sound of Spyro 1 (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | offset | Start of the samples |
| 0x04 | u32 | loop | 1: the sound repeats |
| 0x08 | u16 | volume | 50 in all files. No effect: the game always starts a sound with a volume from its code |
| 0x0A | u16 | pitch | 0x1000 = 44100 Hz |
| 0x0C | u16 | steps | 0: always the same pitch |
| 0x0E | u16 | step | The game adds `step` × a random number below `steps` |
| 0x10 | s32 | way | 0: around `pitch`. 1: up from `pitch`. 2: down from `pitch` |

### Sound of Spyro 2 and Spyro 3 (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | offset | Start of the samples |
| 0x04 | u16 | volume_far | Volume at `far` and behind it |
| 0x06 | u16 | volume_near | Volume up to `near` |
| 0x08 | u16 | near | Distance in 4 position units |
| 0x0A | u16 | far | Distance in 4 position units. Between the two, the volume changes linearly. Same as `near`: silent if it has a place |
| 0x0C | u16 | pitch_low | 0x1000 = 44100 Hz |
| 0x0E | u16 | pitch_high | The pitch is a random number between the two |
| 0x10 | u8 | loop | 1: the sound repeats |
| 0x11 | u8 | priority | If all 24 channels are busy, a sound with a higher priority replaces one with a lower priority |
| 0x12 | u16 | unknown_12 | 0 in most files. The game does not read it. |

### Samples

The samples are in the format of the sound hardware (ADPCM): blocks of 16 bytes with 28 samples of one channel.

| Offset | Type | Description |
|---|---|---|
| 0x00 | u8 | Bits 0 to 3: shift. Bits 4 to 7: filter, 0 to 4 |
| 0x01 | u8 | Flags: 1 = last block, 2 = repeat, 4 = start of the repeated part |
| 0x02 | u8[14] | 4 bits for each sample, the low bits first |

`offset` is from the start of the samples of the level. In Spyro 2 these start 0x6000 bytes behind the VRAM image, because the
[picture of the pause menu](20-level.md#picture-of-the-pause-menu-spyro-2) is between them.

### Sounds of the epilogue

Entry 12 of Spyro 2 is a sound list with its samples.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | u32 | samples | Start of the samples, 0x144 |
| 0x004 | u8[256] | numbers | 0 in this file |
| 0x104 | u32 | count | 3 |
| 0x108 | Sound[count] | sounds | |

| Sound | Length | Use |
|---|---|---|
| 0 | 0.7 s | The code of the epilogue does not start it |
| 1 | 0.6 s | A page turns |
| 2 | 42.7 s, repeats | Music |

## Rules

- A sound ends at the first block with flag 1. If `loop` is 1, this block also has flag 2.
- Two sounds of the list can have the same samples.
- Exception: entry 96 of Spyro 2 does not have the first 0x6000 bytes.
