# Conventions

These rules are true for all pages of the reference. Other pages do not repeat them.

## Numbers and bytes

- All data is little-endian, except the header of [VAG files](70-sound.md#vag-file).
- An offset in a structure table is relative to the start of that structure. An offset in a CNK table of contents is
  relative to the start of the CNK file. Pages that use a different base say so.
- Offsets, addresses and sizes from the data are hexadecimal with `0x`. Counts and coordinates are decimal.
- These groups are hexadecimal without `0x`, in tables and in text:
  - file ids and class type ids, which are hashes (see [Filename hash](11-filename-hash.md)), for example `690F54E6`
  - flags, for example flag `10000` in `NumberKeys`
- Code addresses are addresses in the `SLUS_203.15` executable. [Appendix C](C-evidence.md) gives the formula to a file
  offset.

## Types

| Type | Size | Description |
|---|---|---|
| `u8`, `s8` | 1 | |
| `u16`, `s16` | 2 | |
| `u32`, `s32` | 4 | |
| `u64` | 8 | |
| `f32` | 4 | IEEE 754 single precision |
| `bool` | 1 | 1 if true, else 0 |
| `enum` | 4 | `s32` with named values |
| `vec2` | 8 | `f32[2]` |
| `vec3` | 12 | `f32[3]`, x then y then z |
| `vec4`, `quat` | 16 | `f32[4]` |
| `rgb` | 12 | `f32[3]`, red, green, blue. 1.0 = full intensity. |
| `argb` | 16 | `f32[4]`, stored red, green, blue, alpha (the name is from the game) |
| `mat4` | 64 | `f32[16]`, 4 rows of 4. See Matrices. |
| `string` | 4 + length | `u32` length, then the characters. There is no terminating zero. |
| `ref` | 4 | `u32` NodeID of a node in the same graph, or 0 if there is no node. See [Scene graph](20-scene-graph.md). |

In the scene graph, data is packed with no alignment. A field can start at any byte.

## Fixed-point and scaled values

| Value | Scale |
|---|---|
| Vertex normal, `s16` | 0x8000 = 1.0: the game divides the value by 32768. The largest value, 0x7FFF, is almost 1.0. |
| Vertex color, `u8` | 0xFF = 1.0 |
| Texture alpha, `u8` | 0x80 = 1.0. Values above 0x80 are also 1.0. |
| Angle, `f32` | Radians |
| Time, `f32` | Seconds |

## Space

- The world is right-handed, with +Y up.
- One unit is one centimeter (guess). The fog code multiplies its distances by 100.
- Vectors are row vectors: `p' = p · M`. Matrices are stored row by row. The translation is in row 3.
- The world matrix of a node is `local · world(parent)`.
- Texture coordinates have their origin at the first texel of the image data. Texture images are stored bottom row
  first. See [Textures](44-textures.md#rules).

## Names

- Names of classes, fields and enumeration values are from the game executable. The spelling is the game's spelling,
  also when it is wrong, for example `RecievesShadow`.
- `unknown_<offset>` is a field whose purpose is not known. The offset is in the structure, as two or more hexadecimal
  digits. In a list of values, the number is the index of the value or column, in decimal. [Appendix D](D-unknown.md) has a row for each of these fields.
- `zero` is a field that is 0 in all files.

## Evidence

- A fact with no tag is confirmed by the game code, or by a check of all CNK files.
- **(guess)** at the end of a sentence or cell marks a fact that is probable but not confirmed.
- "Not used" means that the game does not read the value. "0 in all files" means only that the data has no other value.
