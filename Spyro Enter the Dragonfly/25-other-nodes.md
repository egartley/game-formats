# Other nodes

This page gives the layout of the scene graph classes that the other pages do not describe. Some of these classes
occur in no file, but the game can load them. See [Scene graph](20-scene-graph.md) and
[Base classes](21-base-classes.md).

In each table, offsets are from the end of the fields of the parent class.

## Layout

### c6Camera (c6HierarchyBase + 40 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32 | HorizontalFOV | Horizontal field of view, degrees |
| 0x04 | f32 | VerticalFOV | Vertical field of view, degrees: `HorizontalFOV / AspectRatio` |
| 0x08 | f32 | AspectRatio | Ratio of the two fields of view |
| 0x0C | f32 | XMin | `-XMax` |
| 0x10 | f32 | XMax | `tan(HorizontalFOV / 2)` |
| 0x14 | f32 | YMin | `-YMax` |
| 0x18 | f32 | YMax | `tan(VerticalFOV / 2)` |
| 0x1C | f32 | ZNear | z of the near plane. Negative in all files, because the camera looks along −z. |
| 0x20 | f32 | ZFar | z of the far plane. Negative in all files. |
| 0x24 | ref | FilterTexture | 0 in all files |

The game creates each camera as a `Spyro_Camera`. When a camera changes, the game calculates `VerticalFOV` and the values from `XMin` to
`YMax` again. The camera of the player does not use the values of a file: its `HorizontalFOV` is 70 and its `AspectRatio` is 1.23.

### c6NurbsCurve (c6HierarchyBase)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | Form | 1 or 3. Probably the values of Maya: 1 is an open curve, 3 is a periodic curve (guess). |
| 0x04 | s32 | TotalKnots | Number of knots: `TotalControl + Degree - 1` |
| 0x08 | f32[TotalKnots] | KnotsArray | Knots, in increasing order |
| | s32 | TotalControl | Number of control points |
| | vec3[TotalControl] | ControlArray | Control points |
| | s32 | Degree | 3 in most curves, 2 in the others |
| | bool | Rational | True in all files. The file has no weights. |

The game uses these curves as paths, for example for cameras, racers and hazards.

### c6Constraint (c6Transform)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | ConstraintType | See Constraint type |
| 0x04 | ref | ConstrainedTransform | The node that the constraint changes |
| 0x08 | s32 | nTargets | Number of targets |
| 0x0C | ref[nTargets] | TargetArray | The target nodes |
| | f32[nTargets] | TargetWeightArray | Weight of each target |
| | enum | WorldUpType | See World up type |
| | ref | WorldUpObject | Node for the up direction, or 0 |
| | vec3 | AimVector | Axis of the node that points to the target |
| | vec3 | UpVector | Axis of the node that points up |
| | vec3 | WorldUpVector | The up direction |
| | vec3 | ConstraintOffset | (0, 0, 0) in the only node |
| | f32 | OffsetPolarity | 0.0 in the only node |

Only one file has a node of this class. It points a camera at its target.

### c6PS2Water (c6Shape)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32 | RipplesElevCoef | Scale of the wave height. 1.0 in all files. |
| 0x04 | f32 | DampingFactor | How fast the waves disappear. 0.999 in all files. |
| 0x08 | s32 | SpeedFactor | Speed of the waves. 127 in all files. |
| 0x0C | f32 | Density | How strongly the water reacts to an object. 0.001 or 1.0. |
| 0x10 | f32 | ClusterSize | Length of the side of a cluster. 300.03 in all files. |
| 0x14 | f32 | UVScale | Scale of the texture coordinates |
| 0x18 | vec3 | Origin | Position of the cluster with index 0 |
| 0x24 | s32 | ClusterMapSizeX | Number of clusters along x |
| 0x28 | s32 | ClusterMapSizeY | Number of clusters along −z |
| 0x2C | f32 | DistanceCoef | How fast the detail decreases with the distance. 0.7 in all files. |
| 0x30 | f32 | MaxViewDistance | The game does not draw clusters that are farther from the camera. 4000.0 in all files. |
| 0x34 | f32 | LODHoldTime | Seconds before a cluster changes to less detail. 2.0 in all files. |
| 0x38 | s32 | cluster_count | Number of clusters |
| 0x3C | WaterCluster[cluster_count] | Clusters | The clusters that contain water |
| | s32 | NumberIndexLists | Number of shaders. 1 in all files. |
| | ref[NumberIndexLists] | Shaders | [Shaders](47-shaders.md) |

A water node has no `MeshOffset`, because its geometry is not in the MSH file. The game calculates it from the clusters for each frame.

### WaterCluster (17 or 25 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | Index | Place in the map. See Rules. |
| 0x04 | vec3 | Origin | Position of the cluster |
| 0x10 | bool | HasObstacles | True if a part of the cluster has no water |
| 0x11 | u64 | AquaBitMap | Only if `HasObstacles` is true. One bit for each of 64 parts of the cluster: 1 if the part has water, else 0 (guess). |

### Classes that no file uses

The game can load these classes. No file has a node of these classes. The game can also create `c6BlendMesh`, `c6IKHandle`,
`c6LODGroup`, `c6ReflectionMesh`, `c6Choice`, `c6LogicOperator`, `c6Cluster` and `c6AnimVertex` nodes. This reference does not describe them.

| Class | Parent | Fields after the parent fields |
|---|---|---|
| `c6Trigger` | `c6HierarchyBase` | bool State; s32 Type; f32 OnValue, OffValue, TransitionInterval; ref AnimationManager, OnClip, OffClip, UpTrigger, DownTrigger; s32 SoundOn, SoundOff; f32 ActivationDistance |
| `c6PortalCell` | `c6HierarchyBase` | s32 count; ref Portals[count] |
| `c6Portal` | `c6Base` | bool Open; ref PortalCellA, PortalCellB; u32 count; vec3 Polygon[count] |
| `c6LightGroup` | `c6HierarchyBase` | argb Color; f32 Intensity, Delay; bool Active |

## Values

### Constraint type

| Value | Description |
|---|---|
| 0 | Point |
| 1 | Aim. The only value in the files. |
| 2 | Orient |
| 3 | Scale |

### World up type

| Value | Description |
|---|---|
| 0 | SceneUp. The only value in the files. |
| 1 | ObjectUp |
| 2 | ObjectRotationUp |
| 3 | Vector |
| 4 | None |

## Rules

- The column of a water cluster is `i = Index % ClusterMapSizeX`, and its row is `j = Index / ClusterMapSizeX`, rounded down.
- `cluster.Origin = Origin + (i × ClusterSize, 0, −j × ClusterSize)`. The file contains only the clusters that have water.

## Unknown

See [Appendix D](D-unknown.md#other-nodes).
