# Meshes

A mesh node gives the shaders of a mesh and the position of its geometry in the MSH file of the graph. There are three mesh
classes. See [Base classes](21-base-classes.md) and
[Level assembly](23-level-assembly.md#msh-file-of-a-graph).

| Subpage | Subject |
|---|---|
| [MSH geometry](41-msh.md) | The VIF batches: positions, normals, colors, texture coordinates, strips |
| [Skinning](42-skinning.md) | `c6PS2ClusterMesh` and `c6PS2BlendShape`, the deformers of skinned and blend meshes |

## Layout

### c6PS2Mesh (c6Shape + 20 + 8 × NumberIndexLists bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | PrimitiveType | 5 (TriangleStrip) in all files |
| 0x04 | s32 | NumberVertices | See [Rules](#rules) |
| 0x08 | s32 | NumberTexCoords | Number of texture coordinate sets, 1 to 4. The batches contain only the first two. See [Rules](#rules). |
| 0x0C | s32 | NumberIndexLists | Number of shaders |
| 0x10 | s32 | MeshOffset | Byte offset of the first batch in the MSH file |
| 0x14 | u32[NumberIndexLists] | ShadersStrip | See [Shader strip](#shader-strip) |
| | ref[NumberIndexLists] | Shaders | [Shaders](47-shaders.md) |

Offsets are from the end of the `c6Shape` fields.

`c6PS2DeformedMesh` has the same fields. It is a skinned mesh.

### c6PS2BlendMesh (c6Shape + 24 + 8 × NumberIndexLists bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | PrimitiveType | 5 in all files |
| 0x04 | u32 | ShapeAmount | Number of blend targets. Equal to `NumberTargetMeshes` of the mesh's `c6PS2BlendShape` in all blend meshes. |
| 0x08 | s32 | NumberVertices | 32 × number of vertex groups. See [Rules](#rules). |
| 0x0C | s32 | NumberTexCoords | 1 in all files |
| 0x10 | s32 | NumberIndexLists | Number of shaders |
| 0x14 | s32 | MeshOffset | Byte offset of the first batch in the MSH file |
| 0x18 | u32[NumberIndexLists] | ShadersStrip | Counts vertex groups. See [Rules](#rules). |
| | ref[NumberIndexLists] | Shaders | [Shaders](47-shaders.md) |

### Shader strip

| Bits | Contents |
|---|---|
| 0–15 | Index of the first batch of the shader, from the first batch of the mesh |
| 16–31 | Number of batches of the shader |

## Values

### Mesh classes

| Class | Description |
|---|---|
| `c6PS2Mesh` | Rigid mesh |
| `c6PS2DeformedMesh` | Skinned mesh. Its vertices are in the bind pose. |
| `c6PS2BlendMesh` | Mesh with blend shapes, for example faces |

### Primitive type

Only the value that the files use is in this table. The full enumeration is in the executable (`c6PrimitiveTypeName`).

| Value | Description |
|---|---|
| 5 | TriangleStrip |

## Rules

- The batches of a mesh start at `MeshOffset` in the MSH file. The mesh has `Σ (ShadersStrip[i] >> 16)` batches, one
  after the other.
- Shader `i` draws the batches `first` to `first + count − 1` of the mesh, where `first = ShadersStrip[i] & 0xFFFF` and
  `count = ShadersStrip[i] >> 16`.
- In a `c6PS2BlendMesh`, `ShadersStrip` and the sum count groups of vertices. Each group has `ShapeAmount + 1` batches.
  See [Blend meshes](41-msh.md#blend-meshes).
- `MeshOffset` is the start of a batch in all meshes.
- In all `c6PS2Mesh` and `c6PS2DeformedMesh` nodes, `NumberVertices` is the sum of the UNPACK slot counts at VU address
  0x001 in the batches of the mesh. This number includes the slots that have no vertex. It is not the number of vertices.
- If `NumberTexCoords` is 2 or more, each batch has a [second set of texture coordinates](41-msh.md#second-set-of-texture-coordinates).
  No shader in the files uses it.
- The bounding box of a mesh node is the box of its vertices. For a blend mesh, it is the box of the base shape.
- Do not draw a mesh with `Visible` 0. See [Base classes](21-base-classes.md#rules).
- A mesh has no texture data. Its shaders give the textures.

## Example

The `c6PS2Mesh` fields of `UniversalShape` in `logos.mrb` (`LOGO.CNK`). [Base classes](21-base-classes.md#example)
shows the fields before these. Offsets are from the start of the file.

```
0382  05 00 00 00     PrimitiveType     5 (TriangleStrip)
0386  20 00 00 00     NumberVertices    32
038A  01 00 00 00     NumberTexCoords   1
038E  01 00 00 00     NumberIndexLists  1
0392  00 00 00 00     MeshOffset        0x0
0396  00 00 01 00     ShadersStrip[0]   1 batch, from batch 0
039A  a0 80 6c 4a     Shaders[0]        0x4A6C80A0   the c6PS2Shader "test_lambert3"
```

The mesh has one batch, at offset 0 of `690f54e6.msh`. [MSH geometry](41-msh.md#example) shows it.
