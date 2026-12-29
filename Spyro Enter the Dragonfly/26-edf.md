# EDF files

An EDF file is a text file that defines a kind of entity: its model, its animations, its collision shape and its
behavior. [Custom nodes](24-entities.md) name EDF files. The files are in the [EDF bundle](12-bundles.md).

## Syntax

- The text is ASCII. A `#` starts a comment that ends at the end of the line.
- An entry is a keyword, an optional `:`, and zero or more values on the same line. Most keywords outside of AI
  sections have the `:`.
- A section is a keyword and a list of entries in `{` and `}`.
- Keywords are not case-sensitive.
- A value is a number, a word, or a string in `"`.
- A keyword without values is a flag, for example `NO_RESPAWN`.

## Entity type

`Type` is the type of the entity. A mechanism can have its `Type` in the `Mech` section.

| Type | Value | Entity type |
|---|---|---|
| `Dragon` | 0 | 0 |
| `Sparx`, `Sparks` | 1 | 1 |
| `Gem` | 2 | 2 |
| `Basic` | 3 | 3 |
| `Enemy` | 4 | 4, 8, 19 |
| `Container` | 6 | 6 |
| `Butterfly` | 7 | 7 |
| `Fodder` | 8 | 8 |
| `IProp` | 9 | 9 |
| `IdleChar` | 10 | 10, 14, 15 |
| `Collectible` | 11 | 11 |
| `NonPlayerChar` | 12 | 12 |
| `InventoryItem` | 16 | 16 |
| `Dynamic_AI` | 17 | 17 |
| `MiniGameArbitrator` | 18 | 18 |
| `SparxConv` | 24 | 5 |
| `Leaves` | 144 | 5 |
| `Turret` | 145 | 5 |
| `Hazard` | 146 | 5 |
| `Booster` | 148 | 5 |
| `HubExit` | 150 | 5 |
| `Tank`, `Spitfire`, `Mantaray`, `UFO` | 140, 141, 142, 143 | 0 |
| `BlueDragonfly`, `GreenDragonfly`, `YellowDragonfly`, `RedDragonfly` | 201, 202, 203, 204 | 13 |
| `ExtraLifeButterfly` | 205 | 7 |

`Entity type` is the value in the custom node. The game uses the value in the custom node, not the value of `Type`,
except to select the class of types 0, 5, 7, 10, 12, 13 and 15. The files also have the types `Swirl`, `Zoe`, `Statue`
and `TreasureChest`. The game does not know these words. It selects the class of a [mechanism](28-mechanisms.md) from the
entries of its `Mech` section. Shrapnel files have the type `Shrapnel`, which no custom node uses.

## Entries

Some sections have their own page:

| Page | Sections |
|---|---|
| [AI states](30-ai-states.md) | `AI_Definition_Control` |
| [Mechanisms and platforms](28-mechanisms.md) | `Mech`, `Dynamic_AI_Properties` |
| [Minigames](29-minigames.md) | `Minigame` |
| [Projectiles and shrapnel](33-projectiles.md) | `ProjectileInfo`, `IndvShrapDef` |

The code of the game confirms `Type`, `RespawnDistance`, `Collision` and `Force`. The meanings of the other entries are from
their names and values (guess).

| Keyword | Values | Description |
|---|---|---|
| `Type` | word | [Entity type](#entity-type) |
| `Geometry_File` | string | MRB file of the model |
| `AGRFile` | string | [AGR file](27-agr.md): the animations of the model |
| `Shadow_Name` | string | MRB file of the shadow |
| `RespawnDistance` | number | Distance in meters. If the player is farther away, an entity with a stopped [state machine](30-ai-states.md#rules) starts again. |
| `NO_RESPAWN` | | The entity does not come back after it dies |
| `INVISIBLE`, `INACTIVE` | | Start state. In an `AI_State_Control` section, `INVISIBLE` applies only to that state. |
| `WorldFlag`, `Encounter_WorldFlag` | 2 numbers | [World flag](30-ai-states.md#world-flag): level and number |
| `Collision` | section | Collision shape. `Primitive` is `Box`, `Cylinder`, `Sphere`, `Pill` or `Mesh`, and `ID` is a number. `NPE_Radius` is the radius in meters for tests against other entities. The size of the shape comes from the model. See [Entity collision](61-entity-collision.md). |
| `NO_BSP_COLLISION` | | The entity does not use the level BSP when it searches for the ground. Used by enemies. |
| `ClipEffectDef` | line | Index, MRB file of the effect, node to attach it to (`NONE`, `ROOT` or a node name), [sound](72-sound-users.md) ID |
| `SoundFX` | section | `OnDie` is the [sound](72-sound-users.md) ID when a container breaks or an item is collected |
| `ClipEffect` | string, section | Name of the animation that starts the effects. Each line of the section: index from `ClipEffectDef`, delay, surface. The surface is `ALL`, `GROUND`, `ICE`, `ICY SLIDE`, `WATER` or `LAVA` (see [Collision](60-collision.md#polygon-id)): the effect starts only on that surface. |
| `GemInfo` | section | `Value` is the value of the gem, `Tilt` an angle in degrees and `Sparkle` an MRB file |
| `Dragonfly` | section | `Waypoints` is the name of the path. `Range` and `Speed` are numbers. `CaughtFlag`, `FoundFlag` and `OnFlag` are world flags. |
| `AnimTweak` | string, number | Name of an animation of the player or of Sparx, and a factor for its speed |
| `ClipEffectAGR` | number, section | Like `ClipEffect`, but with the number of the animation |
| `Destruction_Mask` | section | List of [attack keywords](32-ai-actions.md) that destroy a container. `All` stands for every attack. |
| `Die_Flag` | 2 numbers | World flag that is set when the container breaks |
| `Treasure` | string | EDF file of the entity that comes out of the container |
| `Shrapnel_File` | string | [Shrapnel file](33-projectiles.md#shrapnel) when the entity breaks |
| `Poof_Off_Effect`, `Poof_Off_Effect_Clip` | string, number | Effect MRB when the entity disappears, and its animation |
| `Collection_Sparkle`, `Collection_Sparkle_Clip` | string, number | Effect MRB when a gem is collected, and its animation |
| `ConversationTag` | section | A message that appears one time. `ScriptFileName` is the [conversation script](31-conversation-scripts.md). `Activation_WorldFlag` starts it. The game sets `Completion_WorldFlag` when it is done. |
| `Script` | string | Conversation script of a character |
| `Laser` | section | Laser of an enemy. `Geometry_File` is the model of the beam, `Node` and `End_Node` are its ends, and `FX` is the effect at the end. |
| `MantaNet` | section | Net that an enemy throws. It has the entries `Geometry_File`, `AGRFile`, `Node` and `Poof_Off_Effect`. |
| `Projectile` | string | [Projectile file](33-projectiles.md) of the entity |
| `MaxForward`, `ForwardAccel` | number | Speed and acceleration of the player, Sparx or a vehicle, in meters per second |
| `MaxTurn` | number | Turn speed in degrees per second |
| `DistAboveGround`, `VerticalRange` | number | Height above the ground, and range of the height, of Sparx or a vehicle, in meters |
| `Extralife_File` | string | Model of a butterfly that gives a life |
| `YOffset` | number | Vertical offset in units of an item in the inventory |
| `ABOVE_GROUND` | | Sparx does not stay near the ground |
| `ALLOW_ON_PLATFORM`, `DETECT_PLATFORM` | | The entity can be on a platform, or searches for one |
| `FIXED_BBOX` | | The bounding box does not follow the animation |
| `WeaponRack` | section | Breaths of the player: a list of `Weapon` with a name |
| `Force` | | A `SparxConv` entity shows its message also when a setting in the saved game turns these messages off |

## Other files

Entity types 11, 20 and 21 use files with the same syntax, but with one section and no `Type`.

| Entity type | Section | Entries |
|---|---|---|
| 20 | `ClumpInfo` | `MRB` is the model and `Name` the name. `NumXDir` and `NumZDir` are the number of copies in x and z (5 and 5 in all files). `DeltaX` and `DeltaZ` are the distances between copies in units. |
| 21 | `SoundTrigger` | `SoundID`, `ActivationDistance` in units. See [Sound trigger](72-sound-users.md#sound-trigger). |
| 21 | `FogTrigger` | `NodeName`, `ActivationDistance` |
| 21 | `LightTrigger` | `NodeName`, `LightKitName`, `ActivationDistance`. No file uses it. |
| 21 | `WaterRippleTrigger` | `RippleSize`, `RippleInterval`, `ActivationDistance` |
| 11 | `ProjectileInfo` | See [Projectiles](33-projectiles.md) |

## Example

`jj_platforms_1.edf`, without comments and AI sections:

```
Type: Dynamic_AI
Geometry_File: "JJ_PLATFORMS.MRB"
AGRFile: "JJ_PLATFORMS.AGR"
Collision
{
    Primitive: Mesh
    ID: 0
}
```

## Unknown

See [Appendix D](D-unknown.md#edf-files).
