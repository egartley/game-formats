# Skinning

Deformer nodes change the vertices of a mesh at run time. A `c6PS2ClusterMesh` skins a `c6PS2DeformedMesh` to joints.
A `c6PS2BlendShape` blends the targets of a `c6PS2BlendMesh`. See [Meshes](40-meshes.md) and
[Transforms](22-transforms.md).

## Layout

### c6DeformerNode (c6Base + 10 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | ref | OriginalMesh | The mesh that the deformer changes |
| 0x04 | u16 | ProcessOrder | 0 in all files |
| 0x06 | u32 | VerticesAmount | 0 in all `c6PS2ClusterMesh` nodes. Fill bytes (`CD`) in all `c6PS2BlendShape` nodes. |

Offsets are from the end of the `c6Base` fields. No node has this class. It is the parent of `c6PS2ClusterMesh` and `c6PS2BlendShape`.

### c6PS2ClusterMesh (c6DeformerNode + 68 + 68 × NumberTransforms bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | NumberTransforms | Number of joints |
| 0x04 | mat4[NumberTransforms] | BindMatrices | One matrix for each joint: from the bind pose to the space of the joint |
| | mat4 | Matrix | The engine multiplies by its inverse. Identity in all files. |
| | ref[NumberTransforms] | TransformIDArray | The joints. All are `c6Joint` nodes of the same graph. |

### c6PS2BlendShape (c6DeformerNode + 4 + 4 × NumberTargetMeshes bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | NumberTargetMeshes | Number of blend targets |
| 0x04 | f32[NumberTargetMeshes] | WeightArray | Weight of each target |

## Rules

- The `OriginalMesh` of each `c6PS2ClusterMesh` node is a `c6PS2DeformedMesh`. Each deformed mesh has one
  cluster mesh.
- The `OriginalMesh` of each `c6PS2BlendShape` node is a `c6PS2BlendMesh`.
- The world matrix of each deformed mesh is the identity. Its vertices are in the bind pose.
- The engine makes a list of matrices for each cluster mesh. Slot 0 is the identity. Slot `j + 1` is
  `BindMatrices[j] · world(joint j) · inverse(Matrix)`. No vertex uses slot 0 with a weight.
- Each vertex has up to 4 influences. The matrix slots `s` and the weights `w` are in the batches of the deformed mesh.
  See [Skinning data](41-msh.md#skinning-data).
- Position: `p' = Σ w[i] · (p · slot[s[i]])`, with `p` = (x, y, z, 1).
- Normal: the same sum with `n` = (x, y, z, 0). The result is normalized.
- Blend shape: `position = base + Σ WeightArray[i] · target[i]`, with the position differences of target `i`. The normal
  uses the same sum with the normal differences. See [Blend target](41-msh.md#blend-target).
- Curves drive the weights of a blend shape: attribute id 9, with the target as the index. The curves come from a clip
  or from a connection (`OutputIndex` = the target). See [Animation](50-animation.md#driven-attributes).
