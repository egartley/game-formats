# Travel scenes

S2 and S3 show a travel scene while Spyro travels between two levels and the next level loads. It shows the sky, and the gems that he collected.

## Layout

### S2

Entry 6 has 22 scenes of 0xA000 bytes. All offsets are from the start of the scene, except `gem` and `letters`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | gem | Offset of the gem from byte 0x14. [Static model](52-static-models.md), class 1 |
| 0x04 | u32 | letters | Offset of the letters from byte 0x14. Static model, class 311, with 14 parts: △ T O A L K B D E C H I P R. In the levels it has only the first 6. |
| 0x08 | u32 | sky | Offset of the [sky](43-sky.md) without the size: background, count, offsets, parts |

In front of each model are 20 bytes: 20, 20, 0, 20, 0. The game skips them. The two models are the same in all scenes. In S3, only the gem has these bytes.

The text "△ TO TALK" above a character uses the first 6 letters. This version of the game does not use the other 8.
The 13 letters are exactly those of TO TALK, PARLER, HABLAR, REDE and CHIEDI.

### S3

Entry 97 has 28 scenes of 0xC000 bytes. All offsets are from the start of the scene, except `gem`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | gem | Offset of the gem from byte 0x14. [Static model](52-static-models.md), class 1 |
| 0x04 | u32 | model_514 | Offset of the balloon. [Animated model](51-animated-models.md), class 514 |
| 0x08 | u32 | model_516 | Offset of the rocket. Animated model, class 516 |
| 0x0C | u32 | model_651 | Offset of the flying machine. Animated model, class 651 |
| 0x10 | u32 | sky | Offset of the [sky](43-sky.md) without the size: background, count, offsets, parts |

Only the scenes 0, 7, 14 and 21 have the three animated models. In the others, all these offsets are the same as `sky`.

## Values

### Scenes of S2

| [Level index](11-wad.md) | Scene |
|---|---|
| 1 to 7 | 0 to 6 |
| 10 to 19 | 7 to 16 |
| 22 to 26 | 17 to 21 |
| Others: homeworlds, bosses, Dragon Shores | 0 |

### Scenes of S3

| [Level number](11-wad.md) | Scene |
|---|---|
| 10 to 16 | 0 to 6 |
| 20 to 26 | 7 to 13 |
| 30 to 36 | 14 to 20 |
| 40 to 46 | 21 to 27 |
| Others | 0 |

## Rules

- The sky is the same as in the level with that number or index.
- From a homeworld, the game uses the scene of the level that Spyro goes to. From another level, it uses the scene of the level that he leaves.
  Exception: level 50 of S3 counts as another level.
- The gem of S2 and the models of S3 are the same as in the levels, except for the first two bytes of `sounds` of the gem.
