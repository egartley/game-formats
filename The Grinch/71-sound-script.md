# Sound script

Group 00 of the [level script](20-script.md) loads the [sound banks](70-sound-bank.md) and gives a number to each sound.

## Layout

| Op | Operand | Description |
|---|---|---|
| 01 | u32 offset, u32 size | Header of the effects bank, member 4 |
| 02 | u32 offset, u32 size | Samples of the effects bank, member 3 |
| 4B | 7 × (u32 offset, u32 size) | Header of the speech bank for each language setting, speech member |
| 4C | 7 × (u32 offset, u32 size) | Samples of the speech bank for each language setting, speech member |
| 43 | u32 mask, u32 mode, u32 depth | Reverb. Mode 0x100 in all files = off. |
| 04 | Sound | One op for each sound |

The [language settings](11-bzz.md#member-types) are in the order 0 to 6.

### Sound (op 04, 12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | number | Scripts use this number |
| 0x02 | u8 | program | Program in the bank |
| 0x03 | u8 | tone | Tone of the program |
| 0x04 | u16 | flags | See Sound flags |
| 0x06 | u16 | volume | Volume, or a time with flags 4 and 8 |
| 0x08 | u16 | value | For flags 80 and 8000 |
| 0x0A | u16 | range | For flag 4000 |

## Values

### Sound flags

| Flag | Description | Sounds |
|---|---|---|
| 1 | Always mono | 2 |
| 2 | Same volume at all distances, maximum `volume` | 381 |
| 4 | Repeat after `volume` ticks | 0 |
| 8 | Repeat after `volume` seconds | 0 |
| 10 | Stop when the object is removed | 43 |
| 20 | Change the volume with the distance in each tick | 117 |
| 40 | Random changes of pitch | 3 |
| 80 | Silent with a probability of `value` / 256 | 39 |
| 100 | Comes from the reference node of the object | 8 |
| 200 | Minimum volume `volume` | 13 |
| 400 | The tone is in the speech bank | 207 |
| 800 | Do not play when the sound is too far away | 39 |
| 1000 | Unknown | 439 |
| 2000 | Unknown | 0 |
| 4000 | Use `range`. If not set: range 0x1000. | 61 |
| 8000 | Level variable number `value` changes the pitch in semitones | 1 |

## Rules

- If two sounds have the same number, the game uses the first one.
- The files have 1878 sounds, and 1877 without the duplicate. 7 of them have no tone or no sample.

## Example

First sound of `WVDT01`:

```
04  30 00  00  00  02 10  7D 00  00 00  00 00
    number 0x30, program 0, tone 0, flags 1002, volume 125, value 0, range 0
```

## Unknown

See [Appendix D](D-unknown.md#sound).
