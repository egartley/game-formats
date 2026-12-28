# Level

A level is a container of subfiles. The [WAD](11-wad.md) contains levels for places in the game, and with the same container
for the title, cutscenes and credits.

| Subpage | Subject |
|---|---|
| [21 Level data](21-level-data.md) | Sections of subfile 1: textures, ground, collision, sky, portals, sounds |
| [22 Scene](22-scene.md) | Sections of subfile 3: start position, ground animations, mobys |

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | Pair[] | subfiles | Offset and size of each subfile, see Subfiles |
| | s32[64] | model_offsets | Offset of each model from the start of the level |
| | s16[64] | model_classes | Class of the model at the same index |
| 0x800 | u8[] | data | The subfiles |

`Pair` is an offset from the start of the level and a size, as in the [WAD](11-wad.md#pair-8-bytes).

| Field | S1 | S2 | S3 |
|---|---|---|---|
| Number of pairs | 10 | 4 | 18 |
| Offset of `model_offsets` | 0x50 | 0x40 | 0xA0 |
| Offset of `model_classes` | 0x150 | 0x140 | 0x1A0 |

### Subfiles

| Index | Contents |
|---|---|
| 0 | VRAM image, then sound |
| 1 | [Level data](21-level-data.md) |
| 2 | [Models](50-models.md) |
| 3 | [Scene](22-scene.md) |
| 4 to 9 | S1: [dragon cutscenes](25-cutscene.md#dragon-cutscenes-s1). S3: sublevels, see Sublevel. |
| 10, 11 | S3: 0 in all files |
| 12 to 17 | S3: one [character](27-characters.md) each |

### Models of S3

In S3, subfile 2 of a level that is not a credits level has more data than the models.

| Type | Name | Description |
|---|---|---|
| u32 | size | Number of bytes from the start of this field to the end of the models |
| Section | ground_visibility | See [Visibility](45-visibility.md) |
| Section | sky_visibility | See [Visibility](45-visibility.md) |
| s32 | marker | −2. Only in 7 levels, see below |
| Section | collision | [Collision](60-collision.md) of the level. Only after `marker` |
| u8[] | models | `model_offsets` points here |
| Image | image | At the offset `size` |

A `Section` starts with its size in bytes, as in [Level data](21-level-data.md).

The entries 106, 120, 138, 140, 156, 160 and 170 have `marker` and `collision`. In these levels, the section `collision` of the level data is
empty (size 4). In all other levels, the models start directly behind `sky_visibility`.

### Image (20 bytes + pixels)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | x | x of the image in the VRAM |
| 0x04 | u32 | y | y of the image in the VRAM |
| 0x08 | u32 | width | Width in values of 16 bits |
| 0x0C | u32 | height | Height in rows |
| 0x10 | s32 | pixels | Offset of the pixels from this field |

The game replaces a part of the VRAM with this image when the player enters the level or sublevel. If there is no image, the first four fields are 0 and
`pixels` is −1. The game tests `width` and `height`.

### Sublevel

A sublevel of S3 has two subfiles: 4 and 5, 6 and 7, or 8 and 9. The second is a [scene](22-scene.md). The first has these parts:

| Type | Name | Description |
|---|---|---|
| Section | models | The offsets in `model_offsets` are from byte 4 of the subfile |
| s32[64] | model_offsets | Offset of each model |
| s16[64] | model_classes | Class of the model at the same index |
| Section | ground | As in [Level data](21-level-data.md) |
| Section | ground_visibility | See [Visibility](45-visibility.md) |
| Section | sky_visibility | See [Visibility](45-visibility.md) |
| Section | effects | See [Effects](21-level-data.md#effects) |
| Section | collision | See [Collision](60-collision.md) |
| Image | image | See Image |

The textures, sky, portals and sounds are those of the level.

## Rules

- The subfiles cover the level from 0x800 to its end without a gap. Subfile 0 is always first.
- A subfile with the size 0 is empty. Exception: in the entries 84 to 92 and 94 to 102 of S1 (credits), the size of subfile 0 is 0, but
  its data is there. It ends at the offset of subfile 1.
- Index 0 of the model tables is the [animations of Spyro](53-spyro.md#animations-in-a-level). Exceptions: it is a model in the entries 4 to 7 and 93 of S1, 188 of S2 and 184 of S3. The list of models ends at the first offset from index 1 that is 0 or negative.
- In S2 and S3, the last offset of the list is the end of the models, not a model. Its class is 0.
- In entry 71 of S1, subfile 2 starts with 200000 bytes that are 0. The models start behind them. No offset points to these bytes.

### VRAM image

- In all levels except those of the credits, the first 0x80000 bytes of subfile 0 are the right half of the VRAM (x = 512 to 1023), 512 values in each row.
- In the credits levels, the image has 0x60000 bytes: x = 512 to 1023, y = 0 to 383.
- The rest of subfile 0 is sound data, except the picture of the pause menu in S2. In S1, the game copies the sound data to sound memory at 0x1010.
- The samples have the form of [Sounds](70-sounds.md#samples).
- In S2, the game copies the picture of the pause menu to sound memory at 0x7A000 and the sound data to 0x1010.

### Picture of the pause menu (S2)

The 0x6000 bytes behind the VRAM image are a picture of 192 × 64 values of 16 bits, not sound. It has the frames and icons of the menu, the word "Guidebook",
the name of the level and an icon that is different in each level. Most parts have 4 bits for each pixel.

- The game keeps the picture in the sound memory. When the player pauses the game or comes back from
  a page of the guidebook, the game copies it to the VRAM at x = 512, y = 128. At the end of the pause, the game restores this part of the VRAM.
- It is all 0 in the levels that only exist for a cutscene. The credits levels and entry 96 do not have it.

## Example

Entry 98 of S3. Offsets are from the start of the level.

```
00  00 08 00 00  00 70 0C 00     subfile 0     offset 0x800      size 0xC7000
08  00 78 0C 00  00 B0 08 00     subfile 1     offset 0xC7800    size 0x8B000
10  00 28 15 00  00 48 07 00     subfile 2     offset 0x152800   size 0x74800
18  00 70 1C 00  00 C8 00 00     subfile 3     offset 0x1C7000   size 0xC800
...
60  00 38 1D 00  00 98 00 00     subfile 12    offset 0x1D3800   size 0x9800
```
