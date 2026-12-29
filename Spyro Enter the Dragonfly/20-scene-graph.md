# Scene graph

An MRB file contains one scene graph: a list of nodes, the hierarchy links between them, and the connections from
animation curves to node attributes. A level is a tree of MRB files. See [Level assembly](23-level-assembly.md).

| Subpage | Subject |
|---|---|
| [Base classes](21-base-classes.md) | `c6Base`, `c6HierarchyBase`, `c6Shape`, `c6GeneralAttributes` |
| [Transforms](22-transforms.md) | Transform classes and the world matrix |
| [Level assembly](23-level-assembly.md) | Includes, root graphs, the MSH file of a graph |
| [Entities](24-entities.md) | `c6CustomNode`: entities, entry points, sublevels |
| [EDF files](26-edf.md) | Text files that define entities |
| [AGR files](27-agr.md) | Text files that name the animations of a model |
| [Mechanisms and platforms](28-mechanisms.md) | Exits, gates, whirlwinds, hazards, moving platforms |
| [Minigames](29-minigames.md) | Rules and items of minigames and speedways |
| [Other nodes](25-other-nodes.md) | Cameras, curves, constraints, water, and classes that no file uses |

Other pages describe the classes of their subject: [Meshes](40-meshes.md), [Texture node](45-texture-node.md),
[Shaders](47-shaders.md), [Lighting and fog](48-lighting.md), [Particles](49-particles.md),
[Animation](50-animation.md), [Collision](60-collision.md).

## Layout

An MRB file is a stream of fields with no alignment, no sizes and no field names. The only way to find the next node
is to read all fields of the current node.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | string | ActiveCamera | Node name of a camera, or empty. Not used. |
| | s32 | GRAPH_NODES | Number of nodes |
| | Node[GRAPH_NODES] | nodes | The nodes of the graph |
| | s32 | HIERARCHY_LINKS | Number of links |
| | Link[HIERARCHY_LINKS] | links | The hierarchy links |
| | s32 | CONNECTIONS | Number of connections |
| | Connection[CONNECTIONS] | connections | The connections from curves to attributes |
| | s32 | CROSS_GRAPH_CONNECTIONS | 0 in all files |
| | CrossConnection[CROSS_GRAPH_CONNECTIONS] | cross_connections | Not in any file |

The file ends after the last field, in all files.

### Node

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | NodeType | Type id: the hash of the class name. See Classes. |
| 0x04 | | | The fields of the class. The fields of the parent class come first. |

### Link (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | ref | Parent | The parent node, or 0 if the child is a root of the transform tree |
| 0x04 | ref | Child | The child node |

### Connection (32 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | ref | InputNode | The source node. A `c6AnimationCurve` in all files. |
| 0x04 | u32 | InputAttributeID | Attribute of the source. See Rules. |
| 0x08 | u32 | InputIndex | Element of the source attribute. 0 in all files. |
| 0x0C | ref | OutputNode | The driven node |
| 0x10 | u32 | OutputAttributeID | The driven attribute. See Rules. |
| 0x14 | u32 | OutputIndex | Element of an array attribute, such as a blend shape weight |
| 0x18 | u32 | AttributeType | Not used. See Attribute types. |
| 0x1C | f32 | ConversionFactor | 1.0 in all files |

### CrossConnection (36 bytes)

No file has one. The fields are `InputNodeGraph`, `OutputNodeGraph`, `InputNodeID`, `OutputNodeID`,
`InputAttributeID`, `OutputAttributeID`, `InputIndex`, `OutputIndex` (all `u32`), then `ConversionFactor` (`f32`).

## Values

### Classes

These classes occur in the files.

| Type id | Class | Parent | Page |
|---|---|---|---|
| `2D5E8C2F` | `c6AnimationCurve` | `c6Base` | [Animation](50-animation.md) |
| `DAD78930` | `c6Texture` | `c6Base` | [Texture node](45-texture-node.md) |
| `A26399BF` | `c6PS2Mesh` | `c6Shape` | [Meshes](40-meshes.md) |
| `E874A7BB` | `c6Transform` | `c6HierarchyBase` | [Transforms](22-transforms.md) |
| `441F7009` | `c6FullTransform` | `c6Transform` | [Transforms](22-transforms.md) |
| `47BA46ED` | `c6PS2Shader` | `c6Shader` | [Shaders](47-shaders.md) |
| `3D4C8DA1` | `c6Joint` | `c6Transform` | [Transforms](22-transforms.md) |
| `04020AAF` | `c6StaticTransform` | `c6HierarchyBase` | [Transforms](22-transforms.md) |
| `E0FB6CFE` | `c6Ramp` | `c6Base` | [Animation](50-animation.md) |
| `2A29015D` | `c6CustomNode` | `c6HierarchyBase` | [Entities](24-entities.md) |
| `07D16200` | `c6Clip` | `c6Base` | [Animation](50-animation.md) |
| `0251657D` | `c6GeneralAttributes` | `c6Base` | [Base classes](21-base-classes.md) |
| `950215C0` | `c6ParticleShape` | `c6Shape` | [Particles](49-particles.md) |
| `942B494A` | `c6Emitter` | `c6Transform` | [Particles](49-particles.md) |
| `F89C5D4E` | `c6GraphLoader` | `c6Base` | [Level assembly](23-level-assembly.md) |
| `915E23AC` | `c6ColorRamp` | `c6Base` | [Animation](50-animation.md) |
| `7F9C7B5A` | `c6AnimationManager` | `c6Base` | [Animation](50-animation.md) |
| `F15600A8` | `c6Light` | `c6Shape` | [Lighting and fog](48-lighting.md) |
| `5488F980` | `c6PS2DeformedMesh` | `c6PS2Mesh` | [Meshes](40-meshes.md) |
| `8B591FF2` | `c6PS2ClusterMesh` | `c6DeformerNode` | [Skinning](42-skinning.md) |
| `B601FDF1` | `c6Camera` | `c6HierarchyBase` | [Other nodes](25-other-nodes.md) |
| `A2BAC4E7` | `c6Field` | `c6Transform` | [Particles](49-particles.md) |
| `BC67F5F6` | `c6SpecularEnvNode` | `c6Transform` | [Shaders](47-shaders.md) |
| `FB25C98F` | `c6PS2BlendMesh` | `c6Shape` | [Meshes](40-meshes.md) |
| `253DA778` | `c6PS2BlendShape` | `c6DeformerNode` | [Skinning](42-skinning.md) |
| `E3007BE4` | `c6CollisionMesh` | `c6HierarchyBase` | [Collision](60-collision.md) |
| `3BF292A3` | `c6NurbsCurve` | `c6HierarchyBase` | [Other nodes](25-other-nodes.md) |
| `2CD1715D` | `c6EnvironmentFog` | `c6Transform` | [Lighting and fog](48-lighting.md) |
| `BF1D6D84` | `c6CollisionBSP` | `c6HierarchyBase` | [Collision](60-collision.md) |
| `156F51FD` | `c6PS2Water` | `c6Shape` | [Other nodes](25-other-nodes.md) |
| `6D4100E0` | `c6Constraint` | `c6Transform` | [Other nodes](25-other-nodes.md) |

`c6Shader` and `c6DeformerNode` have no nodes of their own. Their fields are in
[Shaders](47-shaders.md) and [Skinning](42-skinning.md).

### Run-time classes

The loader creates some classes as a game class. The file data is the same.

| Class in the file | Class at run time |
|---|---|
| `c6Camera` | `Spyro_Camera` |
| `c6Shader` | `c6PS2Shader` |
| `c6GraphLoader` | `SpyroNodeLoader`. See [Level assembly](23-level-assembly.md). |
| `c6AnimationManager` | `AnimStateArbitrator` |
| `c6CustomNode` | An entity or other object. See [Entities](24-entities.md). |
| `c6Trigger` | `Spyro_ActionTrigger` (no file uses it) |
| `c6PortalCell` | `Spyro_Room` (no file uses it) |

### Attribute types

| Value | Description |
|---|---|
| 1 | `bool` attribute |
| 4 | `Visible` of a transform |
| 5 | `f32` attribute |
| Other | Fill bytes such as 0xFDFDFDFD, all on `c6StaticTransform` |

The game takes the type of an attribute from the class of `OutputNode`. A connection to a `bool` attribute, such as
`Visible`, writes 1 if the value is not 0. A connection to an `f32` attribute writes the value multiplied by
`ConversionFactor`.

## Rules

- A `ref` is the NodeID of a node in the same graph, or 0 if there is no node. Mesh, shader and texture references resolve in the
  same graph in all files.
- NodeIDs are unique in a graph, except in some files. There, only animation curves and custom nodes share NodeIDs.
- A root of the transform tree has a link with `Parent` 0. Only `c6EnvironmentFog` and `c6Constraint` nodes have a place in the tree
  but no link. Nodes that do not derive from `c6HierarchyBase` have no links.
- A node can have more than one child. Some meshes, particle shapes and emitters have more than one parent.
- An attribute id is an index into the list of attribute names of the node's class. This list is the attribute name
  table of each class in the chain, parent first. The tables are the `_c6<Class>AttributeNames` arrays in the
  executable. [Animation](50-animation.md#driven-attributes) lists the ids that the files use.
- The names of the connection fields are the game's names. `InputNode` is the source and `OutputNode` is the driven
  node.

## Example

`test_lights.mrb` in `LOGO.CNK`, the start of the file. Offsets are from the start of the file.

```
00  00 00 00 00              ActiveCamera   ""
04  0c 00 00 00              GRAPH_NODES    12
08  30 89 d7 da              NodeType       DAD78930   c6Texture
0C  45 ef fd 19              NodeID         0x19FDEF45
10  0f 00 00 00 53 70 ...    NodeName       "SpotConeTexture"
23  00 00 00 00              StartTime      0.0
27  00 00 00 00              EndTime        0.0
2B  12 00 00 00              Format         18 (ARGB8888)
...                          (the rest of the c6Texture fields)
```

The file then has 11 more nodes, 8 links, 0 connections and 0 cross-graph connections. The
[Texture node](45-texture-node.md#example) page continues this node.

