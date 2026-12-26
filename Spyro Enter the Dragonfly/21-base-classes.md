# Base classes

All node classes derive from `c6Base`. Classes with a place in the transform tree derive from `c6HierarchyBase`.
Drawable classes derive from `c6Shape`. See [Scene graph](20-scene-graph.md) for the class list. Each graph also has one
`c6GeneralAttributes` node.

## Layout

### c6Base (16 + length bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | NodeID | Identifier for references in the same graph |
| 0x04 | string | NodeName | The name of the Maya node |
| | f32 | StartTime | Seconds. See Rules. |
| | f32 | EndTime | Seconds |

### c6HierarchyBase (c6Base + 48 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | vec3 | BoundingBoxMin | See Rules |
| 0x0C | vec3 | BoundingBoxMax | |
| 0x18 | vec3 | BoundingSphereCentroid | |
| 0x24 | f32 | BoundingSphereRadius | |
| 0x28 | u32 | RenderMask | Draw phases of the node. See [Shaders](47-shaders.md#draw-order). |
| 0x2C | u32 | Visible | 0 = do not draw. 1 = draw. |

Offsets are from the end of the `c6Base` fields.

### c6Shape (c6HierarchyBase + 12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | CullMode | See Cull mode |
| 0x04 | bool | VisibleInReflections | |
| 0x05 | bool | VisibleInRefractions | |
| 0x06 | bool | CastsShadow | |
| 0x07 | bool | RecievesShadow | |
| 0x08 | enum | ReceivesShadowType | 0 None, 1 Planar, 2 Conformal |

Offsets are from the end of the `c6HierarchyBase` fields.

### c6GeneralAttributes (c6Base + 9 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | bool | OcclusionMap | False in all files |
| 0x01 | bool | PVS | False in all files |
| 0x02 | bool | VertexLightingActive | False in all files |
| 0x03 | bool | DynamicLightingActive | False in all files |
| 0x04 | bool | ShadowMappingActive | True in all files |
| 0x05 | u16 | ViewerResolutionX | 640 in all files |
| 0x07 | u16 | ViewerResolutionY | 480 in all files |

Offsets are from the end of the `c6Base` fields.

## Values

### Cull mode

| Value | Description |
|---|---|
| 0 | None |
| 1 | CullBackFace |
| 2 | CullFrontFace. No visible mesh uses it. |

Front faces are counterclockwise. See [MSH geometry](41-msh.md#triangles).

### Render mask

| Class | RenderMask |
|---|---|
| Meshes, `c6PS2Water` | 4 in all files |
| `c6ParticleShape` | 2 in all files |
| All other classes | `FFFFFFFF` in all files |

## Rules

- `StartTime` and `EndTime` give the time range of the node's animation.
- The bounding box and sphere are in the local space of the node.
- The bounding values of `c6Transform`, `c6FullTransform`, `c6Joint`, `c6Light`, `c6Emitter`, `c6Field`,
  `c6SpecularEnvNode`, `c6EnvironmentFog`, `c6NurbsCurve` and `c6Constraint` nodes are fill bytes (`CD CD CD CD`) in all
  files. Do not use them.
- The bounding values of meshes and `c6StaticTransform` nodes are correct. For a mesh, the box contains the vertices of
  the mesh.
- Meshes with `Visible` 0 are helper shapes, such as bounding and collision shapes (`bbcShape`,
  `csph_Shape1`, `DAMAGE_POINTShape`). Do not draw them.
- `Visible` is 0 on all `c6CollisionMesh` nodes, and on some transform nodes.
- If `Visible` of a transform is 0, the engine does not draw its child nodes. A mesh is drawn only if its own `Visible`
  and the `Visible` of all its parents are 1.
- A curve can drive `Visible` of a transform. The value of the curve replaces the value in the node, also before the first
  key. See [Animation](50-animation.md).
- Each graph has exactly one `c6GeneralAttributes` node. It is the last node in the graph.

## Example

The `c6PS2Mesh` node `UniversalShape` in `logos.mrb` (`LOGO.CNK`) starts at file offset 0x324. Offsets are from the
start of the file.

```
0324  bf 99 63 a2                            NodeType               A26399BF   c6PS2Mesh
0328  40 02 5f dd                            NodeID                 0xDD5F0240
032C  0e 00 00 00 55 6e 69 76 ...            NodeName               "UniversalShape"
033E  00 00 80 41                            StartTime              16.0
0342  44 44 80 41                            EndTime                16.0333
0346  1b 15 1c c5 eb 30 f8 c4 36 57 4f c5    BoundingBoxMin         (−2497.32, −1985.53, −3317.45)
0352  1b 15 1c 45 eb 30 f8 44 36 57 4f c5    BoundingBoxMax         (2497.32, 1985.53, −3317.45)
035E  00 00 00 00 00 00 00 00 36 57 4f c5    BoundingSphereCentroid (0, 0, −3317.45)
036A  17 67 47 45                            BoundingSphereRadius   3190.44
036E  04 00 00 00                            RenderMask             4
0372  01 00 00 00                            Visible                1
0376  01 00 00 00                            CullMode               1 (CullBackFace)
037A  01 01 01 00                            VisibleInReflections, VisibleInRefractions, CastsShadow: true;
                                             RecievesShadow: false
037E  01 00 00 00                            ReceivesShadowType     1 (Planar)
0382  ...                                    c6PS2Mesh fields, see Meshes
```

[Meshes](40-meshes.md#example) continues this node.
