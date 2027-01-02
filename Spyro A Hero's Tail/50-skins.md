# Skins

A skin connects meshes with a skeleton, so that an [animation](51-animations.md) can move them. Characters, enemies and moving objects have one.
The records are in the table of skins of an [EDB](12-edb.md). The meshes are [entities](42-entities.md) in the same file.

- **Axes:** the same as in the meshes. See [Conventions](01-conventions.md#axes).
- **Bones:** a bone is a point that can move and turn. Its index in the skin is its number in all lists.

## Layout

### Skin (140 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | class | 200 |
| 0x04 | u32 | bone_count | |
| 0x08 | u32 | unknown_08 | 0, except in `test_bch.edb` |
| 0x0C | u32 | zero | 0 |
| 0x10 | f32[3] | box_min | Lowest corner of a box around the meshes. See Box. |
| 0x1C | f32 | zero | 0 |
| 0x20 | f32[3] | box_max | Highest corner |
| 0x2C | f32 | zero | 0 |
| 0x30 | u8[16] | code | Skins with the same code have the same skeleton. See Different skeletons. |
| 0x40 | s32 | positions | Relative offset of `BonePosition[bone_count]` |
| 0x44 | s32 | offsets | Relative offset of `BonePosition[bone_count]` |
| 0x48 | s32 | bones | Relative offset of `Bone[bone_count]` |
| 0x4C | s32 | unknown_4C | Relative offset of two u32 before the first list of bone numbers: 8 and 0 |
| 0x50 | u32[2] | zero | 0 |
| 0x58 | s32 | numbers | Relative offset of the bone numbers |
| 0x5C | s32 | numbers_2 | Relative offset of a copy of the bone numbers |
| 0x60 | u32 | shape_count | Same as `count` in the shape list |
| 0x64 | s32 | shapes | Relative offset of the shape list |
| 0x68 | u32 | deformed_count | Number of meshes with more than one bone |
| 0x6C | s32 | deformed | Relative offset of `SkinMesh[deformed_count]` |
| 0x70 | u32 | rigid_count | Number of meshes that each follow one bone |
| 0x74 | s32 | rigid | Relative offset of `SkinMesh[rigid_count]`. They follow directly after the deformed ones. |
| 0x78 | u32 | attached_count | Number of entities that are attached to a bone |
| 0x7C | s32 | attached | Relative offset of `SkinMesh[attached_count]`. They follow directly after the rigid ones. |
| 0x80 | u32 | weight_count | Number of weights that an animation has for the vertex sets |
| 0x84 | u32 | set_count | |
| 0x88 | s32 | sets | Relative offset of `SkinSets[set_count]` |

If a count is 0, the offset is that of other data.

### Bone (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | parent | Index of the parent. It is lower than that of the bone. −1 for bone 0. |
| 0x02 | u16 | last | Index of the last bone in the branch that starts at this bone. The branch is the range from the bone to `last`. |
| 0x04 | u32 | zero | 0 |

### BonePosition (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[3] | position | In `positions`: position in the model. In `offsets`: position relative to the parent. |
| 0x0C | f32 | w | 0 in `positions`, 1.0 in `offsets` |

These are the positions in the stored pose, in which no bone is turned.

### Bone numbers

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | bone | Index of a bone |
| 0x02 | u16 | number | Number that has the same meaning in different skeletons |

The list is in the order of `number`. It ends with 0xFFFFFFFF. Only some bones have a number, and many skins have an empty list.

### SkinMesh (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | parts | Relative offset of `count` relative offsets, each of a SkinPart. 0 in an attached entity. |
| 0x04 | u32 | count | Number of parts: 1 for a mesh, or the number of parts of a split entity. 0 in an attached entity. |
| 0x08 | s32 | bone | Attached entity: index of the bone. Otherwise −2 in deformed meshes and 0 in rigid meshes. |
| 0x0C | u32 | entity | Local hashcode of the entity |
| 0x10 | s32 | sets | Index of the SkinSets, or −1 if the mesh has no vertex sets |

### SkinPart (12 bytes)

One for each mesh of class 601.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | bone_count | Number of bones that move this mesh |
| 0x04 | s32 | bones | Relative offset of `bone_count` u8: the index of the bone in each slot |
| 0x08 | s32 | weights | Relative offset of `VertexWeights[vertex_count]`, at a multiple of 16 bytes. `vertex_count` is that of the mesh. |

### VertexWeights (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32[4] | weights | The largest one is first. See Weights. |

### SkinSets (16 bytes)

It controls the [vertex sets](43-meshes.md#vertex-sets-block-2) of a mesh.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | entity | Local hashcode of the entity. Same as in the SkinMesh. |
| 0x04 | u16 | unknown_04 | Lower than the number of meshes. Different in each record of a skin. |
| 0x06 | u16 | count | Number of vertex sets in each part |
| 0x08 | u16 | first_weight | Index of the weight of the first set. The other sets use the next ones. |
| 0x0A | u16 | type | See Types of vertex sets |
| 0x0C | s32 | frames | Type 1: relative offset of a u16 with the number of frames, then a u16 for each frame with the index of a set. Otherwise 0. |

### Shape list (12 + 8 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | total | Same as `count` |
| 0x01 | u8[3] | unknown_01 | 0, 1, 1 in all files |
| 0x04 | u8 | zero | 0 |
| 0x05 | u8 | count | Number of shapes |
| 0x06 | s16 | entries | Relative offset of the first entry. 6 in all files. |
| 0x08 | s32 | end | Relative offset of the end of the entries |
| 0x0C | ShapeEntry[count] | | |

### ShapeEntry (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | Same as in the shape |
| 0x04 | u16 | same | Number of entries after this one with the same hashcode |
| 0x06 | s16 | shape | Relative offset of the SkinShape |

### SkinShape (50 + count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Shape | | Same as [in an entity](42-entities.md#shape-48-bytes). The position is in the model, not relative to the bone. |
| 0x30 | u8 | bone | The bone that moves the shape |
| 0x31 | u8 | count | Number of bones in `chain` |
| 0x32 | u8[count] | chain | The bones from bone 0 to `bone` |

Zeros fill the space to a multiple of 4 bytes.

## Values

### Types of vertex sets

| Type | Description |
|---|---|
| 0 | A set has differences. The game multiplies each set with its weight and adds it to `vertices`. It ignores weights of 0.0001 and lower. |
| 1 | A set has positions. The weight is a frame number: the game mixes the set of this frame with that of the next one. No file uses this type. |

### Hashcodes of shapes

Nearly all shapes have a hashcode 1000xxxx. The game finds a shape with it, for example to put an effect on a part of the body (guess).

## Rules

### Weights

Each of the four values is a f32 with a different use of its lower bits.

| Bits | Contents |
|---|---|
| 0 to 5 | Slot: index in `bones` of the SkinPart |
| 6 | 1 if the weight is not used. Then the other bits are 0. |
| 7 to 31 | The upper bits of the f32. Set the bits 0 to 6 to 0 to get the weight. |

- The sum of the weights of a vertex is 1.0.
- The used weights come first, from the largest to the smallest.

### Position of a vertex

1. Add the vertex sets to the vertices of the mesh.
2. For each used weight, calculate `rotation × (vertex − position) + translation`. `position` is that of the bone in `positions`.
   `rotation` and `translation` are those of the bone at this moment.
3. Multiply each result with its weight, and add them.

In the stored pose, the result is the vertex itself. For this reason, the meshes of a skin together show the complete model without a calculation.

The rotation of a bone also turns all bones in its branch:

- `rotation = rotation of the parent × own rotation`
- `translation = translation of the parent + rotation of the parent × offset`. `offset` is that in `offsets`, or a value from the animation.

### Normals

The game turns the normal of a vertex only with the rotation of the first bone, the one with the largest weight.

### Attached entities

The vertices of an attached entity are relative to its bone. The game draws the entity with the matrix of the bone.
Only `pig.edb` has them: they are its eyes.

### Different skeletons

A skin can use the pose of a different skin. If the codes of the two skins are equal, each bone uses the bone with the same index.
Otherwise:

- A bone with a number uses the bone that has the same number in the other skeleton.
- A bone without such a partner uses the same one as its parent. Bone 0 then uses bone 0.

### Hidden meshes

The game can hide some meshes of a model. It selects a mesh with the hashcode of its entity, and an attached entity also with a hashcode 0E00xxxx,
where the lower 16 bits are the number of its bone.

### Box

In most skins, the box contains the boxes of all meshes. In some skins, parts of the meshes are outside.

### Alignment

`weights` and the two lists of positions start at a multiple of 16 bytes, the other structures at a multiple of 4. Zeros fill the space.

## Example

`c80_r4z.edb`, skin 0, a model with one bone. Offsets are from the start of the file.

```
D9E20  00 02 00 00 01 00 00 00    class 200, bone_count 1
      ...
D9E50  4C E2 87 C7 21 A8 82 D8 20 3F 81 C2 22 3B E5 02    code
D9E60  90 05 00 00            positions         0xD9E60 + 0x590 = 0xDA3F0
D9E64  9C 05 00 00            offsets           0xDA400
D9E68  68 05 00 00            bones             0xDA3D0
      ...
D9E88  00 00 00 00 84 05 00 00    deformed_count 0
D9E90  01 00 00 00 7C 05 00 00    rigid_count 1, at 0xD9E94 + 0x57C = 0xDA410
      ...
D9EAC  04 00 00 00            list of parts     part 0 at 0xD9EAC + 4 = 0xD9EB0
D9EB0  01 00 00 00            bone_count        1
D9EB4  08 00 00 00            bones             0xD9EBC
D9EB8  08 00 00 00            weights           0xD9EC0
D9EBC  00 00 00 00            slot 0 is bone 0
D9EC0  00 00 80 3F 40 00 00 00 40 00 00 00 40 00 00 00    vertex 0: weight 1.0 for slot 0, three unused
      ...
DA3D0  FF FF 00 00 00 00 00 00    bone 0: parent −1, last 0
DA3D8  08 00 00 00 00 00 00 00
DA3E0  FF FF FF FF FF FF FF FF    two empty lists of bone numbers
DA3F0  C6 BD F9 BB 12 4B 0A 3D B9 EF 71 3D 00 00 00 00    position −0.0076, 0.0338, 0.0591
      ...
DA410  9C FA FF FF            parts             0xDA410 − 0x564 = 0xD9EAC
DA414  01 00 00 00 00 00 00 00    count 1, bone 0
DA41C  00 00 00 82            entity            record 0
DA420  FF FF FF FF            sets              none
DA424  00 00 01 01 00 00 06 00 04 00 00 00    shape list without shapes
```

A weight with two bones, from `albatros.edb`: `0A 00 00 3F` is 0.5 for slot 0x0A, and `07 33 B3 3E` is 0.35 for slot 7.

## Unknown

See [Appendix D](D-unknown.md#skins).
