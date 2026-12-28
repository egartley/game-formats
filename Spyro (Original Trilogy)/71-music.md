# Music and speech

The music of the levels and the recorded voices are in the [XA files](10-disc.md#xa-audio). A track is one channel of a range of sectors.
The tables are in the executable, in the overlays and in the scenes.

## Layout

| Table | S1 | S2 | S3 |
|---|---|---|---|
| Music tracks | Executable, 48 tracks | Executable, 38 tracks | Executable, 29 tracks |
| Music of each level | s32 for each level index | u8 for each level index | u8 for each level index |
| Speech | | [Scene](22-scene.md), section `speech` | Overlay, address at 0x0C of the overlay |

### Music track, S1

Each of the files `PETEXA0.STR` to `PETEXA5.STR` has 8 tracks. Track `t` is channel `t % 8` of the file with the number `t / 8`, without the fraction. It starts
at the start of the file. The table has only the length of each track (u32, in sectors).
A second table has the first sector of each file on the disc.

### Music track, S2 and S3 (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | sector | First sector in `SPEECH.STR` |
| 0x04 | u16 | length | Length in sectors |
| 0x06 | u16 | channel | Number of the XA channel |

### Speech, S2 (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | channel | Number of the XA channel |
| 0x02 | u16 | length | Length in sectors |
| 0x04 | u32 | sector | First sector in `SPEECH.STR` |

A [text](57-dialogue.md#commands) of a moby uses a record if its first command, at byte 1, is 0x28. Byte 2 is then the number of the record + 1.

### Speech, S3 (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | speaker | `speaker` of the [dialogue](57-dialogue.md) of the moby. 0xFF ends the table |
| 0x01 | u8 | text | Number of the text: `current` of the dialogue |
| 0x02 | s16 | channel | Number of the XA channel |
| 0x04 | u16 | length | Length in sectors |
| 0x06 | u16 | zero | Always 0 |
| 0x08 | u32 | sector | First sector in `SPEECH.STR` |

## Rules

- A music track uses every 8th sector: stereo, 37800 Hz. A speech track uses every 32nd sector: mono, 18900 Hz.
- The disc plays 150 sectors in one second. So a track with the length 1500 plays for 10 seconds.
- One more sector of the track is at first sector + `length`. The length does not count it. In about half of the tracks it is silent.
- `SPEECH.STR` starts with music and ends with speech. In between, the end of the last 7 music tracks and the first speech share a part of the file: each
  uses other sectors. All speech sectors belong to one record.
- Sectors between the last tracks that belong to no track are [filler](10-disc.md#xa-audio).
- In S1, the speech of the dragons is in the [dragon cutscenes](25-cutscene.md#dragon-cutscenes-s1).

## Example

Entry 16 of S2, first record of the section `speech`: channel 6, 2048 sectors (13.7 seconds), from sector 94038.

```
06 00 00 08  56 6F 01 00
```
