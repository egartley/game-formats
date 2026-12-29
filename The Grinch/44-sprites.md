# Sprites

A sprite [resource](22-resources.md) (kind 17) is a set of flat pictures. Shadows, particles, text, marks on the ground and [animated textures](40-textures.md#animated-textures) use sprites.

[Particles](45-particles.md) describes the effects that use sprites.

## Layout

A sprite is an [object model](43-object-model.md) whose polygon block contains only pictures.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | | | Header of an object model with one empty vertex group |
| 0x0C | u32 | count | Number of pictures |
| 0x10 | | | Header of a polygon block. `wide_quads` = `count`. |
| 0x1C | Picture[count] | pictures | The last picture is first |

### Picture (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | number | `count` to 1 |
| 0x02 | u8 | flags | 1 or 9. Bit 3: semi-transparent. All pictures with a blend mode other than 0 have it. |
| 0x03 | u8 | command | 0x64, the GPU command for a rectangle |
| 0x04 | u16 | unknown_04 | 0 in most pictures. The others have one value for each archive. The code that draws sprites does not read it. |
| 0x06 | u16 | tpage | As in a [texture entry](41-polygons.md#texture-entry-12-bytes) |
| 0x08 | u8[2] | uv | u, v of the top left corner |
| 0x0A | u16 | clut | As in a texture entry |
| 0x0C | u16 | width | In pixels. An empty picture has 0. |
| 0x0E | u16 | height | In pixels |

- A picture is always one whole [texture image](40-textures.md).
- An object in the level shows the picture with the center of its bottom edge at the position of the object.
- In many archives, one sprite has the blueprints: 1 picture with a size and 7 empty pictures. The archive has 8 images of 192 × 96 for it, all at the same position in video memory.

### Sprite animation

A sprite animation is a resource of op 3E. The op gives the number of frames. The size is a multiple of 4 bytes.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | picture | Picture, counted from 0 in the order of the file |
| 0x01 | u8 | duration | Ticks |

The animation uses the sprite of the same object.

## Example

First sprite of `WVDT01`, member 4. Offsets are from the start of the sprite at 0x5D668.

```
00C  03 00 00 00                3 pictures
01C  03 00  09 64  00 00        picture 3
022  35 00                      tpage: x 320, y 256, blend mode 1, 4 bits
024  00 E0                      uv 0, 224
026  85 78                      clut 80, 482
028  20 00  18 00               32 x 24 pixels
```

First sprite animation: 10 frames, `00 06  01 04  02 04 ...` = picture 0 for 6 ticks, picture 1 for 4 ticks, picture 2 for 4 ticks.

## Unknown

See [Appendix D](D-unknown.md#graphics).
