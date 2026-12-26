# Other nodes

This page gives the layout of the scene graph classes that the other pages do not describe. Some of these classes
occur in no file, but the game can load them. See [Scene graph](20-scene-graph.md) and
[Base classes](21-base-classes.md).

In each table, offsets are from the end of the fields of the parent class.

## Layout

### c6Camera (c6HierarchyBase + 40 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32 | HorizontalFOV | |
| 0x04 | f32 | VerticalFOV | |
| 0x08 | f32 | AspectRatio | |
| 0x0C | f32 | XMin | |
| 0x10 | f32 | XMax | |
| 0x14 | f32 | YMin | |
| 0x18 | f32 | YMax | |
| 0x1C | f32 | ZNear | |
| 0x20 | f32 | ZFar | |
| 0x24 | ref | FilterTexture | |

The game creates each camera as a `Spyro_Camera`. The graph field `ActiveCamera` names one camera node.

### c6NurbsCurve (c6HierarchyBase)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | Form | |
| 0x04 | s32 | TotalKnots | |
| 0x08 | f32[TotalKnots] | KnotsArray | |
| | s32 | TotalControl | |
| | vec3[TotalControl] | ControlArray | Control points |
| | s32 | Degree | |
| | bool | Rational | |

### c6Constraint (c6Transform)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | ConstraintType | 0 Point, 1 Aim, 2 Orient, 3 Scale |
| 0x04 | ref | ConstrainedTransform | |
| 0x08 | s32 | nTargets | |
| 0x0C | ref[nTargets] | TargetArray | |
| | f32[nTargets] | TargetWeightArray | |
| | enum | WorldUpType | 0 SceneUp, 1 ObjectUp, 2 ObjectRotationUp, 3 Vector, 4 None |
| | ref | WorldUpObject | |
| | vec3 | AimVector | |
| | vec3 | UpVector | |
| | vec3 | WorldUpVector | |
| | vec3 | ConstraintOffset | |
| | f32 | OffsetPolarity | |

### c6PS2Water (c6Shape)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32 | RipplesElevCoef | |
| 0x04 | f32 | DampingFactor | |
| 0x08 | s32 | SpeedFactor | |
| 0x0C | f32 | Density | |
| 0x10 | f32 | ClusterSize | |
| 0x14 | f32 | UVScale | |
| 0x18 | vec3 | Origin | |
| 0x24 | s32 | ClusterMapSizeX | |
| 0x28 | s32 | ClusterMapSizeY | |
| 0x2C | f32 | DistanceCoef | |
| 0x30 | f32 | MaxViewDistance | |
| 0x34 | f32 | LODHoldTime | |
| 0x38 | s32 | cluster_count | |
| 0x3C | WaterCluster[cluster_count] | Clusters | |
| | s32 | NumberIndexLists | |
| | ref[NumberIndexLists] | Shaders | [Shaders](47-shaders.md) |

A water node has no `MeshOffset`. Its geometry is not in the MSH file. The game makes it at run time (guess).

### WaterCluster (17 or 25 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | Index | |
| 0x04 | vec3 | Origin | |
| 0x10 | bool | HasObstacles | |
| 0x11 | u64 | AquaBitMap | Only if `HasObstacles` is true |

### Classes that no file uses

The game can load these classes. No file has a node of these classes.

| Class | Parent | Fields after the parent fields |
|---|---|---|
| `c6Trigger` | `c6HierarchyBase` | bool State; s32 Type; f32 OnValue, OffValue, TransitionInterval; ref AnimationManager, OnClip, OffClip, UpTrigger, DownTrigger; s32 SoundOn, SoundOff; f32 ActivationDistance |
| `c6PortalCell` | `c6HierarchyBase` | s32 count; ref Portals[count] |
| `c6Portal` | `c6Base` | bool Open; ref PortalCellA, PortalCellB; u32 count; vec3 Polygon[count] |
| `c6LightGroup` | `c6HierarchyBase` | argb Color; f32 Intensity, Delay; bool Active |

## Unknown

See [Appendix D](D-unknown.md#other-nodes).
