# Music and streams

Music and streams are long sounds. The game reads them from the disc while they play. Both have a list of markers with the end and the loop.
The header and the hashcodes are in [Sound](75-sound.md).

## Layout

### Music

One file for each piece.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Header | | See [Sound](75-sound.md#header-32-bytes) |
| 0x20 | u32 | markers | 0x800, offset of the MarkerList |
| 0x24 | u32 | markers_size | |
| 0x28 | u32 | data | 0x1000, offset of the ADPCM data |
| 0x2C | u32 | data_size | A multiple of 256 |

- **Rate:** 32000 samples per second, stereo.
- **Data:** 128 bytes of the left side, then 128 bytes of the right side, and so on. Each side is its own ADPCM stream.

### Streams

`eng__streamdata.sfx` contains all streams.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Header | | See [Sound](75-sound.md#header-32-bytes) |
| 0x20 | u32 | table | 0x800, offset of the table |
| 0x24 | u32 | table_size | `4 × number of streams` |
| 0x28 | u32 | data | Offset of the first Stream |
| 0x2C | u32 | data_size | |

The table is a u32 for each stream: its offset from `data`. The game accepts 0xFFFFFFFF for a stream that does not exist. No file uses it.

### Stream

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | markers_size | |
| 0x04 | u32 | start | Offset of the ADPCM data, from `data` of the file. It is 0x1000 after the start of the Stream. |
| 0x08 | u32 | size | Size of the ADPCM data |
| 0x0C | MarkerList | | Not more than 172 bytes, because the game reads only 184 bytes here |

- **Rate:** 22050 samples per second, mono.
- **Space:** the bytes after the MarkerList and after the data are 0. Each Stream starts at a multiple of 0x800.

### MarkerList

Offsets count from the start of the list.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | start_count | |
| 0x04 | u32 | marker_count | |
| 0x08 | u32 | starts | 20, offset of the start markers |
| 0x0C | u32 | markers | Offset of the markers |
| 0x10 | u32 | volume | 100, in percent |
| 0x14 | StartMarker[start_count] | | |
| | Marker[marker_count] | | In ascending order of `position` |

### StartMarker (24 bytes)

A point where the sound can start. The hashcode of music contains its index.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | number | Same as the index |
| 0x04 | u32 | position | |
| 0x08 | u32 | type | 10 |
| 0x0C | u32 | loop_start | 0 |
| 0x10 | u32 | loop_marker | 0 |
| 0x14 | u32 | marker | Index of the Marker at this position |

### Marker (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | number | Number of the start marker before it, or −1 in the end marker |
| 0x04 | u32 | position | Bytes from the start of the ADPCM data. In music, both sides count. |
| 0x08 | u32 | type | See Marker types |
| 0x0C | u32 | loop_start | Only in type 6: position where the sound continues |
| 0x10 | u32 | loop_marker | Only in type 6: index of the marker at this position |

## Values

### Marker types

| Value | Description |
|---|---|
| 5, 9 | End. The files use only 9. |
| 6, 7 | Jump to `loop_start`. The files use only 6. |
| 10 | Start |

## Rules

- The game rounds the positions down to a multiple of 256.
- A sound without a loop has the markers 10 and 9. A sound with a loop has 10, 10, 6, 10: start of the file, start of the loop, jump, and a start marker after the loop that is never reached.
- To convert a position to seconds: `position / 32 × 28 / 32000` for music, `position / 16 × 28 / 22050` for a stream.
- The flags of the ADPCM blocks have no meaning for the loop: the game changes them. In the files, two blocks near the end have the flags 1 and 7, all others 0.
- The console plays one piece of music, and a second one during a change. It plays at most five streams.

### Speech

Scripts play most texts together with a stream: a [text command](31-script-commands.md#text-type-c) and a sound command start at the same frame.
The text is what the speaker says. No other data connects the two.

### Change of music

Maps and scripts start music with two times in units of 0.1 seconds: one to fade in the new music, one to fade out the old music. They are limited to 0.1 to 10 seconds.

- Without flag 10000, the old music fades out first. Then the new music starts and fades in.
- With flag 10000, both fades happen at the same time.
- If the same music already plays, nothing changes.

## Example

`_mus_mfx_challenge_lost.sfx`. Offsets are from the start of the file.

```
0020  00 08 00 00       markers         0x800
0024  54 00 00 00       markers_size    84
0028  00 10 00 00       data            0x1000
002C  00 66 02 00       data_size       157184

0800  01 00 00 00       start_count     1
0804  02 00 00 00       marker_count    2
0808  14 00 00 00       starts          0x14
080C  2C 00 00 00       markers         0x2C
0810  64 00 00 00       volume          100

0814  00 00 00 00       number          0
0818  00 00 00 00       position        0
081C  0A 00 00 00       type            10: start
0820  00 00 00 00 ...   loop_start, loop_marker, marker: 0

082C  00 00 00 00       number          0
0830  00 00 00 00       position        0
0834  0A 00 00 00       type            10: start
0838  00 00 00 00 ...   loop_start, loop_marker: 0

0840  FF FF FF FF       number          −1
0844  82 64 02 00       position        156802: after 4.288 seconds
0848  09 00 00 00       type            9: end
084C  00 00 00 00 ...   loop_start, loop_marker: 0
```

## Unknown

See [Appendix D](D-unknown.md#sound).
