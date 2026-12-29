# Entities

A `c6CustomNode` holds a short list of typed values. The game uses it to create an entity, an entry point, a sublevel
or a sublevel trigger. See [Scene graph](20-scene-graph.md) and
[Base classes](21-base-classes.md).

## Layout

### c6CustomNode (c6HierarchyBase + 4 + data bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | Number of values |
| 0x04 | Value[count] | Data | The values. `Data[0]` is the first value. See Value patterns. |

Offsets are from the end of the `c6HierarchyBase` fields.

### Value

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | type | See Value types |
| 0x04 | s32, f32 or string | value | The value, in the form that `type` gives |

## Values

### Value types

| Type | Description |
|---|---|
| 0 | `s32` |
| 1 | `f32`. No file uses it. |
| 2 | `string` |

### Kind

`Data[0]` is the kind of the custom node. It selects what the game creates.

| Data[0] | Description |
|---|---|
| 0 | Entity. Entry point if `Data[4]` is 14. |
| 1, 2, 3, 5 | Entity. No file uses it. |
| 4, 6 | The game creates nothing. No file uses it. |
| 7 | Sublevel |
| 8 | Sublevel trigger |
| 9 or more | The game creates nothing. No file uses it. |

### Value patterns

| Kind | Values | Example |
|---|---|---|
| 0 | `s32`, 2 × `string`, 3 × `s32`, `string` | `0, "Character", "gem25.edf", 0, 2, 0, "world"` |
| 7 | `s32`, `string`, `s32` | `7, "END", 0` |
| 8 | `s32`, 6 × `string` | `8, "ACM_SUBLEVEL_TRIGGER5", "ACM_SUBLEVEL_ROOT2", "ACM_SUBLEVEL_ROOT4", "NA", "NA", "NA"` |

### Entity values

| Index | Type | Name | Description |
|---|---|---|---|
| 0 | s32 | kind | 0. See Kind. |
| 1 | string | name | Name of the entity or entry point, for example `Character`, `DEATH_RED_1`, `AmbientHoney` |
| 2 | string | edf | [EDF file](26-edf.md) that defines the entity, for example `gem25.edf`. Empty for most entry points, which do not use it. |
| 3 | s32 | player | 2 if the player controls the entity, else 0. For the value 2, the game also creates the camera and the HUD. |
| 4 | s32 | type | See Entity types |
| 5 | s32 | unknown_5 | 1 for some enemies in `L_5_MM`, else 0. The loader copies it, but no code uses the copy. |
| 6 | string | group | Name of the collision or world graph near the entity (guess), for example `world`, `c9_coll`. The game does not use the string. See Rules. |

### Entity types

The type selects the class of the object. For some types, the `Type` of the EDF file selects between classes. See
[EDF files](26-edf.md#entity-type).

| Type | Description | Class |
|---|---|---|
| 0 | Player character or vehicle if `player` is 2. If not, the game changes the type to 2. | `Spyro_Spyro`, `Spyro_Tank`, `Spyro_Spitfire`, `Spyro_Mantaray`, `Spyro_UFO` |
| 1 | Sparx | `Spyro_Sparx`; `Spyro_UserSparx` if `player` is 2 |
| 2 | Gem | `SpyroGemLite` |
| 3 | Basic entity. No file uses it. | `Spyro_Entities` |
| 4 | Enemy | `Spyro_AI` |
| 5 | [Mechanism](28-mechanisms.md): leaves, Zoe, booster ring, treasure chest, ... | One class for each kind of mechanism |
| 6 | Container, such as a basket or a vase | `Spyro_Container` |
| 7 | Butterfly. No file uses it. | `SpyroButterflyLite` |
| 8 | Fodder. The game changes it to type 4. | `Spyro_AI` |
| 9 | The game creates nothing. No file uses it. | |
| 10, 12 | Character. No file uses it. | `Spyro_NPC` or `Spyro_AI` |
| 11 | [Projectile](33-projectiles.md). The EDF file is a projectile file. No file uses it. | |
| 13 | Dragonfly | `Spyro_Dragonfly` |
| 14 | Entry point. See Rules. | |
| 15 | Exit to a different level. The game handles it the same as type 5. | `Spyro_Exit` |
| 16 | Inventory item, such as a key or a rune stone | `Spyro_InventoryItem` |
| 17 | Moving or bouncing platform | `Spyro_DynamicAI` |
| 18 | Minigame control | `Spyro_MGArbitrator`, `Spyro_SpeedwayArbitrator`, `Spyro_DrumGameArbitrator` |
| 19 | [Minigame item](29-minigames.md#items) | One class for each kind of item |
| 20 | Clump of plants. The model contains all plants of the clump. The EDF file is a [clump file](26-edf.md#other-files). | `SpyroClumpManager` |
| 21 | Sound, fog, light or water trigger. The EDF file is a [trigger file](26-edf.md#other-files). | `SoundTrigger`, `FogTrigger`, `LightTrigger` and similar |
| 99 | The game uses the `Type` of the EDF file. No file uses it. | |

### Sublevel values

| Index | Type | Name | Description |
|---|---|---|---|
| 0 | s32 | kind | 7. See Kind. |
| 1 | string | name | Sublevel name, for example `END`. The game stores its [hash](11-filename-hash.md). |
| 2 | s32 | unknown_2 | 0 or 1. The game does not read it. |

### Sublevel trigger values

| Index | Type | Name | Description |
|---|---|---|---|
| 0 | s32 | kind | 8. See Kind. |
| 1 | string | name | Trigger name. The game does not read it. |
| 2 to 6 | string[5] | sublevels | Sublevels that the trigger makes active. Each value is the name of the parent node of a sublevel node. `NA` or `na` if there are less than five. |

## Rules

### Custom nodes

- The game does not keep a custom node as a node of the graph. It creates the object of its kind, and drops the node.
- All custom node names start with `__CNODE`, for example `__CNODEYellowGem_25_4`.
- `BoundingBoxMin` is the position of the object, in world space.
- `BoundingBoxMax` is the rotation of the object: Euler angles in radians, world space, order XYZ (X first). See
  [Transforms](22-transforms.md).
- Custom nodes can have the same `NodeID` in one file. Node `n` with an id belongs to hierarchy link `n` with
  that id.
- `BoundingSphereCentroid` is equal to `BoundingBoxMin` in all nodes. `BoundingSphereRadius` is fill bytes.
- `RenderMask` is `FFFFFFFF` and `Visible` is 1 in all custom nodes.

### Entities

- The parent node is a transform. The entity becomes a child of it, and gets its position and rotation from it. The game does not read
  `BoundingBoxMin` and `BoundingBoxMax` of an entity. In some nodes they disagree with the parent: use the parent.
- Entry points and the types 11, 20 and 21 are different: they use `BoundingBoxMin` and `BoundingBoxMax`.
- The entity gets the `NodeName` and the `NodeID` of the custom node.
- The EDF name can be in lowercase (`.edf`) or in uppercase (`.EDF`). Lowercase the name before hashing it.
- Do not apply the scale of the parent to the model. Only items of a speedway have a scale that is not 1: enemies, racers and rings.
  The X scale is their start position on the path that `Path` of the [EDF file](29-minigames.md#items) names, from 0 to 1.
  If it is 1 or more, the position is 0. Then the game sets the scale to 1. A ring moves to its place on the path.
- For a gem, the game tests if `group` has the type `s32` and the value 37. Then it creates the gem in a different way. No file uses this.

### Entry points

- An entity node with `type` 14 is an entry point. The game adds it to the list of entry points of the world, and creates no entity for it.
- The key of an entry point is the [hash](11-filename-hash.md) of its name in uppercase.

### Sublevel triggers

- The volume is a box around the parent node of the trigger. It has the axes of this node. The half size on each axis is `50 × scale + 50`,
  where `scale` is the length of the matching row of the world matrix.
- When the player enters the volume, the game makes the active sublevels that are not in the list of the trigger inactive. In the next
  test it makes the sublevels in its list active. Not more than five sublevels are active at the same time.

## Example

The custom node `__CNODEYellowGem_25_4` in `ddojo.mrb` (`L_1_DD.CNK`). Offsets are from the start of the file.

```
0411  5d 01 29 2a                            NodeType               2A29015D   c6CustomNode
0415  a1 de bf 31                            NodeID                 0x31BFDEA1
0419  15 00 00 00 5f 5f 43 4e ...            NodeName               "__CNODEYellowGem_25_4"
0432  00 00 00 00 00 00 00 00                StartTime, EndTime     0.0, 0.0
043A  82 22 a1 c6 b7 e0 c4 c3 16 1c 38 46    BoundingBoxMin         (−20625.3, −393.756, 11783)
0446  00 00 00 00 00 00 00 00 00 00 00 00    BoundingBoxMax         (0, 0, 0): no rotation
0452  82 22 a1 c6 b7 e0 c4 c3 16 1c 38 46    BoundingSphereCentroid (−20625.3, −393.756, 11783)
045E  cc cc cc cc                            BoundingSphereRadius   fill bytes
0462  ff ff ff ff                            RenderMask             FFFFFFFF
0466  01 00 00 00                            Visible                1
046A  07 00 00 00                            count                  7
046E  00 00 00 00 00 00 00 00                Data[0]  s32           0 (entity)
0476  02 00 00 00 09 00 00 00 43 68 61 ...   Data[1]  string        "Character"
0487  02 00 00 00 09 00 00 00 67 65 6d ...   Data[2]  string        "gem25.edf"
0498  00 00 00 00 00 00 00 00                Data[3]  s32           0
04A0  00 00 00 00 02 00 00 00                Data[4]  s32           2 (gem)
04A8  00 00 00 00 00 00 00 00                Data[5]  s32           0
04B0  02 00 00 00 05 00 00 00 77 6f 72 6c 64 Data[6]  string        "world"
```

The node creates one entity of `gem25.edf` at (−20625.3, −393.756, 11783).

## Unknown

See [Appendix D](D-unknown.md#entities).
