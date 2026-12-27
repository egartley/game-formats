# Cutscene

Spyro 2 and Spyro 3 have cutscenes in the [WAD](11-wad.md). A cutscene contains [models](50-models.md) and a series of chunks. A chunk has the
sound, the camera and the movements for two seconds. Spyro 1 has other formats for its cutscenes.

- **Tick:** 1/30 second.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | tick_count | Length |
| 0x04 | u32 | chunk_count | `tick_count / 60`, rounded up |
| 0x08 | u32 | model_count | |
| 0x0C | u32 | first_chunk | Same as `chunk_offsets[0]` |
| 0x10 | u32 | buffer_size | Not less than the largest chunk |
| 0x14 | u32[chunk_count] | chunk_offsets | Multiples of 0x800 |
| | u32[chunk_count] | chunk_sizes | Multiples of 0x800 |
| | u32 | models_end | Offset of the end of the models. The game uses the space behind them for the objects. |
| | u32[model_count] | model_offsets | In ascending order |
| | u8[] | models | [Static](52-static-models.md) and [animated](51-animated-models.md) models |
| | u8[] | chunks | |

All offsets are from the start of the cutscene.

### Chunk

A chunk has 60 ticks. All offsets are from the start of the chunk.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | sound | Offset of the sound. The sound starts behind this header. |
| 0x04 | u32 | sound_size | 0x6270. Less in the last chunk of some cutscenes |
| 0x08 | u32 | camera | |
| 0x0C | u32[model_count] | models | Offset of the data of each model |
| | u8[] | | Sound: blocks of 16 bytes as the sound hardware uses them, one channel, 22050 Hz |
| | Camera[60] | | 12 bytes for each tick |

`Camera` is `u16 position[3]` (position units / 4) and `s16 angles[3]`.

The data of an animated model starts with a word for each frame: the place of the model. Bits 20 to 29 are x, 10 to 19 y, 0 to 9 z, all in 256 position
units. Then follow the streams, the steps and the header of an animation. The data of a static model is not used.

### Animated models of a cutscene

Animation i of a model belongs to chunk i. If the model has fewer animations, it is not visible in the other chunks. There are these differences from
[other models](51-animated-models.md#animation-of-spyro-2-and-spyro-3):

| Field | Base |
|---|---|
| Offset of the animation, `steps`, `streams` | Start of the chunk |
| `faces`, `color_table`, `patch_table` | Start of the model |
| `low_faces`, `low_colors`, `collision` | The game does not use them |

Behind the colors are 4 × `colors` bytes without a use. They are old data from the memory of the tool that made the file: most of it is a copy of
the streams and steps of an animation in the same file. The faces start behind these bytes.

## Rules

- The first model starts directly behind `model_offsets`.
- The chunks follow each other without a gap. The last one ends at the end of the entry.

## Example

Entry 97 of Spyro 2. Offsets are from the start of the entry.

```
00  2A 03 00 00     tick_count          810
04  0E 00 00 00     chunk_count         14
08  09 00 00 00     model_count         9
0C  00 48 00 00     first_chunk         0x4800
10  00 10 01 00     buffer_size         0x11000
14  00 48 00 00     chunk_offsets[0]    0x4800
18  00 D0 00 00     chunk_offsets[1]    0xD000
...
4C  00 88 00 00     chunk_sizes[0]      0x8800
...
84  DC 3D 00 00     models_end          0x3DDC
88  AC 00 00 00     model_offsets[0]    0xAC
8C  24 1B 00 00     model_offsets[1]    0x1B24
```

## Dragon cutscenes (Spyro 1)

Subfiles 4 to 9 of a [level](20-level.md) are the scenes with the dragons that Spyro frees.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | unknown_00 | 0 in all files. Not used |
| 0x04 | Pair | sound | |
| 0x0C | Pair | model_1 | [Animated model](51-animated-models.md) |
| 0x14 | Pair | model_2 | Animated model |
| 0x1C | Pair | camera | 24 bytes for each step: `s32 position[3], s32 angles[3]`. One turn is 4096. |

A `Pair` is an offset from the start of the subfile and a size.
