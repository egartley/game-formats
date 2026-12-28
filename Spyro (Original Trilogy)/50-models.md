# Models

A model is the shape of a [moby](55-mobys.md). Models are in [levels](20-level.md), sublevels, [cutscenes](25-cutscene.md) and in one
shared WAD entry.

| Subpage | Subject |
|---|---|
| [51 Animated models](51-animated-models.md) | Models with animations: vertices, faces, playback |
| [52 Static models](52-static-models.md) | Models without animations: gems, letters, vases |
| [53 Spyro](53-spyro.md) | The model of the character Spyro |
| [54 Drawing](54-drawing.md) | Detail levels, shine, reflections, tints |

## Kinds

The first word of a model shows its kind.

| First word | Kind | S1 | S2 and S3 |
|---|---|---|---|
| 0 or more | Animated | Number of animations | Number of animations |
| Negative | Static | Bytes, the last is 0xFF | −1 × number of parts |

## Where the models are

| Place | S1 | S2 | S3 |
|---|---|---|---|
| Models of a level | [Subfile 2](20-level.md) | Subfile 2 | Subfile 2 |
| Models of a sublevel | | | [Subfiles 4, 6, 8](20-level.md#sublevel) |
| Shared models | Entry 9: Spyro, gems, dragon egg, key, letters, digits | Entry 1: only Spyro | Entry 1: only Spyro |
| Cutscenes | [Subfiles 4 to 9](25-cutscene.md#dragon-cutscenes-s1) | [Cutscene entries](25-cutscene.md) | Cutscene entries |

### Shared models

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | u32 | size | Size of the entry without padding |
| 0x004 | Item[64] | | For each model `u32 offset, u32 class`. The offset is from the start of the entry. An offset of 0 ends the list. |
| 0x800 | u8[] | models | The models |

In S2 and S3, the list has only one item: Spyro, class 0.

## Rules

- **Axes:** x is to the right, y is **down**, z is to the front of the model. The feet are near y = 0. The axes are right-handed.
- **Units:** A position in a model, after all shifts of its format, is in position units (1/16 ground unit).
- **Place in the world:** See [Mobys](55-mobys.md#place-and-rotation).
- **Colors:** A color is `u8 red, u8 green, u8 blue, u8 unused`. Pixel of a face with a texture = texel × color / 128, with a maximum of 255.
- **Texture words:** Three words, as the graphics hardware uses them:
  `u0, v0, u16 clut`, `u1, v1, u16 page`, `u2, v2, u3, v3`. The corners 0 to 3 are `a`, `b`, `c`, `d`. `clut` and `page` have the form of a
  [texture reference](40-textures.md#reference-8-bytes). The texture is in the VRAM image of the level.
- The same model has other texture words in each level, because its texture is at another place in the VRAM.

## Collision model

A moby uses the collision model that its current frame selects. It has triangles, or shapes, or both.

### Header

| Field | S1 | S2 and S3 | Description |
|---|---|---|---|
| radius | u16 at 0 | u8 at 0, × 32 | Sphere around the moby. The game tests this first. |
| shape_vertices | | u8 at 1 | Bits 0 to 6: number of vertices that the shapes use. Bit 7 is 1 if the shapes turn with the moby |
| vertices | u16 at 2 | u8 at 2 | Number of vertices that the triangles use. In S2 and S3 only bits 0 to 6: they are 0 if there are no triangles, and bit 7 is 1 if shapes follow the triangles |
| triangle_words | | u8 at 3 | Size of the triangles in words |
| triangles or shapes | from 4 | from 4 | The lists below |

In S1, bit 31 of the offset of the collision model is set if it has shapes and clear if it has triangles.

### Triangle (u32)

Bits 24 to 29, 16 to 21 and 8 to 13 are the numbers of three vertices. A word with bit 31 set ends the list.
The vertices are the first vertices of the current frame of the model. In almost all of these frames, their positions do not depend on other vertices.

The collision code reads each vertex as a complete position. In a few animations of S2 and S3 the first vertices depend on others,
and the shape would be wrong. Most of them are the pieces of a broken moby, with one frame each.

A new moby starts with the collision model of its animation 0. The code that makes a piece usually sets the `collision` field of the
[moby](55-mobys.md) to 0: then the game ignores the moby in collision tests. These mobys keep a wrong shape:

| Game | Class | Animation | Moby |
|---|---|---|---|
| S2 | 33 | Those of the pieces | Pieces of the stone slab |
| S3 | 297 | 6 | The defeated vulture that flies away (Agent 9's Lab) |
| S3 | 445 | 1 | A moby of the Sorceress in Super Bonus Round |
| S3 | 753 | 16 | The Sorceress, last animation |

The code of the game never selects these animations with a wrong shape: S2 classes 659 (2 to 4) and 688 (18 to 20), S3 classes 40 and 140 (1),
324 (7), 746 (2 to 6), 747 (4 to 6) and 757 (1 to 3).

### Shape

A shape starts with this word. Then it has the parameters of its type, and last `u32 mask`.

| Bits | Description |
|---|---|
| 0 | 1 for the last shape |
| 1 | 1 if the shape is not solid: movement does not stop at it |
| 2 | 1 if the game does not mark the moby as hit |
| 8 to 15 | Type of the shape, see the next table |
| 16 to 31 | Radius in position units |

| Shape | Type (S1) | Type (S2, S3) | Parameters |
|---|---|---|---|
| Sphere at the moby | 0 | 0 | S1 has no parameters. S2, S3: `s16 y, s16 x, s32 z`, not turned with the moby |
| Sphere with an offset | 1 | 1 | S1: `s16 zero, s16 z`, the first is 0 in all files. S2, S3: `s16 y, s16 x, s32 z`, turned with the moby |
| Sphere at a vertex | 3 | 2 | `u16 vertex, s16 vertex_2`. S2, S3: if `vertex_2` is not negative, the center is between the two |
| Cylinder | 2 | 3 | `s16 bottom, s16 top, s16 lower_end, s16 upper_end, u32 end_radius` |

The cylinder is vertical. Above and below it is a part of a sphere with the radius `end_radius`. Its center is at the height
`upper_end` or `lower_end`. The game gives the `mask` of each touched shape to the code that made the test.
