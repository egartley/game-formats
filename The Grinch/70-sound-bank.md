# Sound bank

A sound bank contains short sounds. It has a header and a block of samples.
The archives have 171 banks: 31 for effects, 140 for speech.

[Sound script](71-sound-script.md) describes how scripts play the sounds.

| Bank | Header | Samples |
|---|---|---|
| Effects | Member 4 | Member 3 |
| Speech | Speech member | Speech member |

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | u32 | tones | Offset of the tones. Always 0x108. |
| 0x004 | u32 | samples | Offset of the sample table |
| 0x008 | u16[128] | programs | For each program: position of its first tone, in bytes from `tones` |
| 0x108 | Tone[] | | Tones, up to the sample table |
| | u32[] | | Sample table, up to the end of the header: offset of each sample in the sample block |

A sample ends where the next one starts.

### Tone (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | priority | 0 in all files |
| 0x01 | u8 | flags | 4 = reverb. 0 in all files. |
| 0x02 | u16 | volume | |
| 0x04 | u16 | pan | Not used |
| 0x06 | u16 | unknown_06 | Not used |
| 0x08 | u16 | pitch | 0x1000 = 44100 Hz |
| 0x0A | u16 | adsr_1 | Value for the sound processor (SPU) |
| 0x0C | u16 | adsr_2 | Value for the SPU |
| 0x0E | s16 | sample | Sample number, −1 = none |

## Rules

- The samples are standard SPU ADPCM. The psx-spx documentation describes this format.
- Each sample starts with an empty block.
- The flags in the ADPCM blocks give the start and the end of a loop. 149 of 2906 samples have a loop.

## Example

Effects bank of `WVDT01`, member 4, offset 0:

```
000  08 01 00 00              tones at 0x108
004  88 06 00 00              sample table at 0x688
008  00 00  A0 00  A0 01      program 0: tone 0, program 1: tone 10, program 2: tone 26
108  00  00                   tone 0: priority 0, no reverb
10A  64 00                    volume 100
10C  40 00  5D 03             not used
110  00 04                    pitch 0x400 = 11025 Hz
112  FF 80  C0 1F             ADSR
116  00 00                    sample 0
```
