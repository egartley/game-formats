# MSH geometry

An MSH file contains the geometry of all meshes of one graph. It is a stream of VIF codes that the game sends to the
PS2 vector unit VU1. The stream is a list of batches. See [Meshes](40-meshes.md) for
the mesh nodes that point into it.

## Layout

### VIF code (4 bytes)

| Bits | Contents |
|---|---|
| 0–15 | `imm`: immediate value |
| 16–23 | `num`: count |
| 24–30 | `cmd`: command |
| 31 | Interrupt flag |

The payload of a command follows the code. Only the commands in this table have a payload.

| cmd | Name | Payload size |
|---|---|---|
| 0x20 | STMASK | 4 bytes |
| 0x30, 0x31 | STROW, STCOL | 16 bytes |
| 0x4A | MPG | `num` × 8 bytes; `num` 0 = 256 |
| 0x50, 0x51 | DIRECT, DIRECTHL | `imm` × 16 bytes; `imm` 0 = 65536 |
| 0x60 to 0x7F | UNPACK | See [UNPACK](#unpack) |

All other commands, such as NOP (0x00), FLUSH (0x11), MSCAL (0x14), MSCALF (0x15) and MSCNT (0x17), have no payload.

### UNPACK

| Field | Calculation |
|---|---|
| Components | `((cmd >> 2) & 3) + 1` |
| Bits per component | 32, 16, 8 or 5, for `cmd & 3` = 0, 1, 2 or 3 |
| Count `n` | `num`; 0 = 256 |
| Payload size | `ceil(bits × components × n / 32) × 4` bytes |
| VU address | `imm & 0x3FF` |
| Unsigned | Bit 14 of `imm` |
| Relative to TOPS | Bit 15 of `imm` |
| Masked | Bit 4 of `cmd` |

The name of a format is the components and the bits, for example V3-32 (three 32-bit components) or S-8 (one 8-bit
component).

## Values

### Batch contents

A batch writes its vertex data to fixed VU addresses. The address gives the meaning of the data.

| VU address | Format | Contents |
|---|---|---|
| 0x0C1 | S-8 | Strip block. See [Strip block](#strip-block). |
| 0x001 | V3-32 | Position, in the local space of the mesh node |
| 0x021 | V3-16 signed | Normal. 0x8000 = 1.0. Blend meshes: V3-32. |
| 0x041 | V4-8 unsigned | Color RGBA. 0xFF = 1.0. Blend meshes: V4-32, 1.0 = full. |
| 0x061 | V2-32 | Texture coordinates `(s, t)`. See [Textures](44-textures.md#pixels). |
| 0x3B8 | V4-32 | Skinning data of `c6PS2DeformedMesh` batches. See [Skinning data](#skinning-data). |
| 0x2B8 | V3-32 | Blend target of `c6PS2BlendMesh` batches. See [Blend target](#blend-target). |

- The UNPACK count is usually 32. Use only the first `V` entries, where `V` is the vertex count of the strip block. The
  other entries are not vertex data.
- An STMASK code comes before some of the UNPACKs. Its mask protects the words of the slot that the UNPACK must not write.

| Mask | UNPACK |
|---|---|
| 0x40404040 | Positions, normals, blend target |
| 0x54545454 | Strip block |
| 0x50505050 | Texture coordinates |
| 0x0F0F0F0F | Second set of texture coordinates |

### Second set of texture coordinates

Each batch of a mesh with `NumberTexCoords` 2 or more has a second UNPACK to address 0x061, with mask 0x0F0F0F0F. It
writes the second set to the last two words of the slots. No shader in the files uses this set. Thus a reader can ignore
it.

| `NumberTexCoords` | Contents of the second set |
|---|---|
| 2 | Texture coordinates in some batches, fill bytes in the others |
| 3, 4 | Fill bytes |

### Strip block

| Byte | Contents |
|---|---|
| 0 | `V`: number of vertices in the batch |
| 1 to `k` | Length of each of the `k` strips × 3 |
| `k` + 1 | 0, the end of the list |

The factor 3 is the output stride of the VU program.

### Skinning data

The UNPACK to 0x3B8 has 64 entries and is not relative to TOPS. It has two blocks of 32 entries. Entry `v` of each
block belongs to vertex `v` of the batch.

| Entry | VU address | Type | Contents |
|---|---|---|---|
| 0–31 | 0x3B8 | u32[4] | Matrix address of each of the 4 influences = 4 × matrix slot. The words are integers, although the format is V4-32. |
| 32–63 | 0x3D8 | f32[4] | Weight of each of the 4 influences |

- Matrix slot 0 is the identity. Slot `j + 1` is joint `j` of the cluster mesh. See
  [Skinning](42-skinning.md#rules).
- If a vertex has less than 4 influences, the others have address 0 and weight 0.
- The sum of the weights of a vertex is 1. A small rounding error is possible.

### Blend target

The UNPACK to 0x2B8 has 64 entries and is not relative to TOPS. It has the differences between one target and the base
shape. Entry `v` of each block belongs to vertex `v` of the group.

| Entry | VU address | Type | Contents |
|---|---|---|---|
| 0–31 | 0x2B8 | vec3 | Position of the target − position of the base |
| 32–63 | 0x2D8 | vec3 | Normal of the target − normal of the base |

### Batch end

A batch ends with one of these commands. The address in `imm` of MSCAL and MSCALF is always 0, because the game loads the VU
program of the shader at address 0 before the batches.

| Command | Batch |
|---|---|
| MSCAL (0x14) | First batch of each shader of a `c6PS2Mesh` |
| MSCALF (0x15) | First batch of each shader of a `c6PS2DeformedMesh`, first batch of each group of a `c6PS2BlendMesh` |
| MSCNT (0x17) | All other batches |

## Rules

### Batches

- A batch is the codes up to and including the next MSCAL, MSCALF or MSCNT.
- The next batch starts directly after it. The codes between the UNPACKs are NOP, FLUSH, FLUSHE and STMASK.
- If a batch has two UNPACKs to address 0x061, the first one has the texture coordinates of the mesh.

### Triangles

- The vertices of a batch are in strip order. Strip `k` uses the next `len_k` vertices.
- In a strip that starts at vertex `a`, triangle `i` (from 0 to `len − 3`) is `(a+i, a+i+1, a+i+2)` if `i` is even
  and `(a+i, a+i+2, a+i+1)` if `i` is odd.
- This order gives counterclockwise front faces. The winding agrees with the vertex normals in almost all of the
  triangles. The others are degenerate or flipped.
- A strip never continues into the next batch.

### Blend meshes

- A `c6PS2BlendMesh` uses `ShapeAmount + 1` batches for each group of 32 vertices, in this order:

| Batch | Contents | End |
|---|---|---|
| 0 | Positions, normals (V3-32), and blend target 0 | MSCALF |
| 1 to `ShapeAmount − 1` | Blend target 1, 2, ... | MSCNT |
| `ShapeAmount` | Strip block, colors (V4-32), texture coordinates | MSCNT |

- `ShadersStrip` of the mesh counts the groups, not these batches.
- The base positions and normals are the shape with all weights 0. See [Skinning](42-skinning.md#rules).

## Example

`690f54e6.msh` in `LOGO.CNK`, the MSH file of `logos.mrb`. This is the one batch of `UniversalShape`. Offsets are from
the start of the file.

```
000  00 00 00 00   (× 5)    NOP
014  00 00 00 20            STMASK
018  40 40 40 40              mask 0x40404040
01C  01 80 20 78            UNPACK V3-32, num 32, addr 0x001, relative     positions
020  1b 15 1c 45 eb 30 f8 c4 36 57 4f c5    (2497.32, −1985.53, −3317.45)
02C  1b 15 1c 45 eb 30 f8 44 36 57 4f c5    (2497.32, 1985.53, −3317.45)
038  ...                                    (−2497.32, −1985.53, −3317.45), (−2497.32, 1985.53, −3317.45)
1AC  21 80 20 79            UNPACK V3-16, num 32, addr 0x021, relative     normals
1B0  00 00 00 00 ff 7f      (0, 0, 32767) = (0, 0, 1.0), the same for all 4 vertices
27C  c1 80 10 72            UNPACK S-8, num 16, addr 0x0C1, relative      strip block
280  04 0c 00               V = 4; one strip of 0x0C / 3 = 4 vertices; end
2AC  41 c0 20 6e            UNPACK V4-8, num 32, addr 0x041, unsigned, relative  colors
2B0  00 00 00 ff            (0, 0, 0, 255), the same for all 4 vertices
33C  61 80 20 74            UNPACK V2-32, num 32, addr 0x061, relative    texture coordinates
340  ...                    (1.1218, −0.1218), (1.1218, 1.1218), (−0.1218, −0.1218), (−0.1218, 1.1218)
44C  00 00 00 14            MSCAL                                          end of batch
```

The batch has 4 vertices in one strip: two triangles, (0, 1, 2) and (1, 3, 2). The positions are the corners of the
bounding box of the mesh node. The colors are black, so the lights color this mesh. See
[Lighting and fog](48-lighting.md#vertex-color).
