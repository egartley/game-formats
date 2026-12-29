# Sound script

Group 00 of the [level script](20-script.md) loads the [sound banks](70-sound-bank.md) and gives a number to each sound.

## Layout

| Op | Operand | Description |
|---|---|---|
| 01 | u32 offset, u32 size | Header of the effects bank, member 4 |
| 02 | u32 offset, u32 size | Samples of the effects bank, member 3 |
| 4B | 7 × (u32 offset, u32 size) | Header of the speech bank for each language setting, speech member |
| 4C | 7 × (u32 offset, u32 size) | Samples of the speech bank for each language setting, speech member |
| 43 | u32 mask, u32 mode, u32 depth | Reverb. The mode is 0x100 in all files: reverb is off. |
| 04 | Sound | One op for each sound |

The [language settings](11-bzz.md#member-types) are in the order 0 to 6.

### Sound (op 04, 12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | number | Scripts use this number |
| 0x02 | u8 | program | Program in the bank |
| 0x03 | u8 | tone | Tone of the program |
| 0x04 | u16 | flags | See [Sound flags](#sound-flags) |
| 0x06 | u16 | volume | For flags 2 and 200: volume. For flags 4 and 8: time. |
| 0x08 | u16 | value | For flags 40, 80 and 8000 |
| 0x0A | u16 | range | For flag 4000 |

## Values

### Sound flags

| Flag | Description |
|---|---|
| 1 | Always mono |
| 2 | Same volume at all distances, maximum `volume` |
| 4 | Repeat after `volume` ticks. No file uses it. |
| 8 | Repeat after `volume` seconds. No file uses it. |
| 10 | Stop when the object is removed |
| 20 | Change the volume with the distance in each tick. If not set: only at the start, and when the player changes the volume setting. |
| 40 | Random changes of pitch, from 0 to `value` semitones. See [Pitch](#pitch). |
| 80 | Silent with a probability of `value` / 256 |
| 100 | Comes from the reference node of the object |
| 200 | Minimum volume `volume` |
| 400 | The tone is in the speech bank |
| 800 | Do not play when the sound is too far away |
| 1000 | The game does not read it |
| 2000 | No effect. No file uses it. |
| 4000 | Use `range`. If not set: range 0x1000. |
| 8000 | `L[value]` changes the pitch, in semitones. See [Pitch](#pitch). |

## Rules

### Volume

- The volume decreases in proportion to the distance from the camera. It is 0 at the range.
- The direction from the camera gives the volume of the left and right channels.
- For a mono sound, the two channels get the larger of the two volumes. The player can set all sounds to mono.

### Pitch

Flags 40 and 8000 give a number of semitones. If it is 0, the tone keeps its `pitch`.
If not, the pitch is this number of semitones below the next power of two that is more than `pitch`.
For a tone with `pitch` 0x400, 12 semitones give 0x400 and 1 semitone gives 0x78D.

### Other rules

- A maximum of 24 sounds can play at the same time.
- If two sounds have the same number, the game uses the first one.
- Some sounds have no tone or no sample.

## Example

First sound of `WVDT01`:

```
04  30 00  00  00  02 10  7D 00  00 00  00 00
    number 0x30, program 0, tone 0, flags 1002, volume 125, value 0, range 0
```

## Unknown

See [Appendix D](D-unknown.md#sound).
