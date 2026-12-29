# Appendix C: evidence

This appendix gives the code and the data checks that confirm the facts of the reference.

## Executable

- The executable is `SLUS_203.15`, an ELF file for the PS2 EE (MIPS R5900, little-endian).
- It has one loadable segment: file offset 0x80 is address 0x00100000. Thus `file offset = address − 0x000FFF80`.
- The disc has the link map of the executable, `SLUS_2~1.MAP`. It gives the names, addresses and sizes of all
  functions and data. All names in this reference come from it, or from strings in the executable.
- Class field names come from the `Load(c6InputStream&)` function of each class. Enumeration names come from the
  name tables in the executable, such as `c6BlendOpName`. Attribute names come from the `_c6<Class>AttributeNames`
  tables.
- The VU1 microcode is in the sections of `VuCode.dsm` in the link map.

## CNK archive

| Subject | Address |
|---|---|
| `CPSX2IOPChunkSystem::OpenChunkFileReadHeader`: reads the header | 0x00281CE0 |
| `CPSX2IOPChunkSystem::ReadTocRecordsFromChunkFile`: reads the TOC | 0x00281FC0 |
| `CPSX2IOPChunkSystem::FindTocRecViaAvlTree`: finds an id | 0x00282400 |
| `CPSX2IOPChunkSystem::Open`: lowercases the name (`strlwr`), then hashes it | 0x002824A0 |
| The header fields `unknown_00` to `unknown_08` and `unknown_0C` of the entries are stored. No function of the file system loads them. | 0x00281E38, 0x002820A8 |

| Check | Result |
|---|---|
| Header is `01 00 00 00 01 00 00 00 00 00 00 00` | 64 of 64 files |
| Entry word at 0x0C is 2 | 23373 of 23373 entries |
| TOC is sorted by id | 64 of 64 files, 256 of 256 bundle TOCs |
| PXT files that are also in the TOC | 0 |
| Data offset is a multiple of 0x800 | 22368 of 22368 entries with a size |
| Entries with size 0 | 1005 |
| Ids of the scene graph bundle, its TOC and the packing lists: hashes of all strings of the executable, with and without six extensions; constants in the code | No match in 62580 names; no constant. The names of the other three bundles are strings of the executable. |
| Archives with entities also have a BSP and conversation scripts | 30 of 30; no others |

## Preload cache

| Subject | Address |
|---|---|
| `MSHCache::LoadHandleTable`: reads the HDL file. It compares `count` with the number of handles of the cache, and reads that number of bytes as the sector map. | 0x00196460 |
| `MSHCache::LoadCacheBlocking`: reads the SEC file | 0x00196670 |
| `MSHCache::ReserveHandle`: sets the fields of an unused entry | 0x00195E90 |
| `MSHCache::Load`: loads a member into free sectors, sets `sector` and `sector_count` | 0x00195F40 |
| `MSHCache::FindUnusedSector`: tests flag 4 and `last_used` | 0x00195830 |
| `CSpyroApplication::LoadWorld`: makes the names with `"%s_msh"` and `"%s_ani"` | 0x001B1AA4, 0x001B1B08 |

| Check | Result |
|---|---|
| Size of the HDL file is 4 + 100 × `count` + 2792 (geometry) or 512 (animations) | 64 of 64, 64 of 64 |
| Loaded file in the SEC file is equal to the member | Geometry 1469 of 1503, animations 2391 of 2391. The other 34 are `super_fire_breath.mrb`, whose MSH file is not in the CNK. |
| `offset` is 2048 × `sector` | 3894 of 3894 loaded entries |
| `status` and `loaded` agree; fields described as 0 are 0 | 8911 of 8911 entries |
| `flags` is 3 | 8652 of 8911 entries. The other 259 are loaded animations with 7. |
| `sector_count` is `size / 2048 + 1`, rounded down | 3860 of 3860 loaded entries with a member |
| Sector map agrees with the sectors of the loaded entries | 128 of 128 files |
| SEC file ends at the last byte of the last loaded file | 128 of 128 files |
| Entries that are not loaded and have no member in the CNK | Geometry 134 of 2515, animations 34 of 2502 |

## World definition

| Subject | Address |
|---|---|
| `CSpyroWorld::Parse`: keys outside a block | 0x001DBC50 |
| Jump table of `Parse`: `Scene`, `Duration`, `LockoutDuration`, `NextLevel`, `CancelLevel`, `NextTransition`, `CancelTransition`, `Dummy`, `CompletionWorldFlag`, `TimeScaleFactor`, `ShowGemTally`, `InCinematics`, `RenderAllParticles`, `VCRPlay`, `VCRRecord` | 0x002F72F0 |
| `NextLevel`: last three characters become `TXT` | 0x001DC030 |
| `UpdateInputSystem`: end of a demo; `LockoutDuration`, cancel and skip; end of `Duration` | 0x001E6678, 0x001E6BEC, 0x001E6C78 |
| `ProcessFadeCondition`: passes `NextLevel` and `NextTransition` to `SetNextWorld` | 0x001E8344 |
| `CSpyroWorld::DoCompletionAccounting`: sets the flag at 100 or more | 0x001EA0A0 |
| `ShowGemTally`: test in `LoadScene`, default 1 in `Reset` | 0x001DB40C, 0x001E53E0 |
| `InCinematics`: `RunWorld` leaves out `PreExecute` | 0x001B2930 |
| `RenderAllParticles`: `Begin`; `c6ParticleShape::UpdateHierarchy` clears the byte that `PreRender` sets and `Update` tests | 0x001E5BBC; 0x0017441C, 0x001752E4, 0x00173230 |
| `_DamageJumpFactor` (1.0 in the executable), used in `RespondToDAMAGECollision` and `UpdateTranslationSliding` | 0x00325014, 0x00243C54, 0x002328B0 |
| `CSpyroWorld::ParseScene`; `Weather_Effect` | 0x001DC780, 0x001DD040 |
| `AmbientSound`: stored at 0x150 of `CSpyroWorld`; played by `Begin` and by `ProcessAudioInit`, without a position | 0x001DD3A0; 0x001E6070, 0x001E8184 |
| `CSpyroWorld::ParseUIElements`, `ParseLanguageUI`, `ParseSaveGameUI` | 0x001DDC90, 0x001DE7B0, 0x001DEB10 |
| `CSpyroWorld::ParseProceduralFX`, `ParseSpecialEffects`, `ParseDecalSystem` | 0x001DF5D0, 0x001DFC00, 0x001E0380 |

| Check | Result |
|---|---|
| CNK files with a member `<cnk>.txt` | 64 of 64 |
| Named files in the same CNK | 2072 of 2150: 64 are `alex.sxe`, 13 `NULL_SOUNDLIST`, 1 `djj_du.txt` |
| `AmbientSound` is in the sound list of the CNK | 25 of 25 |
| Light kits before `File`, `UIElements` after it | 64 of 64 |
| `ShowGemTally` is 0; `InCinematics` and `RenderAllParticles` are 1 | 12 of 12 files with the key; 5 of 5 |
| `Animation_State_Amount` is the number of `Animation_State_File` lines | 20 of 30 |
| Files in the packing lists are in the same CNK | All, except `ammo.wdf` (30 lists) |

## Filename hash

| Subject | Address |
|---|---|
| `c6ComputeChecksum`: MD4, then XOR of the four words | 0x0018A490 |

| Check | Result |
|---|---|
| The type id of each class is the hash of its name | 31 of 31 classes in the files |
| The MSH name of each graph is in the CNK TOC | 4590 of 4590 graphs |
| The PXT name of each PixelMap is in the texture bundle TOC | 30820 of 30820 PixelMaps |

## Bundles

| Subject | Address |
|---|---|
| `c6Texture::PreLoadTextures`: reads `pxttoccoag.zzz` | 0x00180790 |
| `c6Texture::LoadPSX2Textures`: reads `pxtcoag.zzz` | 0x001802C0 |
| `Spyro_EDFManager_FindCoagEDF`: finds a file in the EDF bundle | 0x0029BDE0 |

| Check | Result |
|---|---|
| All eight bundle members are present | 64 of 64 files |
| Bundle TOC header is 12 bytes of 0 | 256 of 256 TOCs |
| Bundle TOC entry word at 0x0C is 2 | 17634 of 17634 entries |
| First entry offset = TOC size (the offset rule) | PXT 64 of 64, MRB 64 of 64, AGR 30 of 30, EDF 30 of 30 |
| Files fill the bundle with no gaps | MRB 64 of 64, AGR 30 of 30, EDF 30 of 30 |
| Each PXT file is followed by 16 bytes of 0 | 9522 of 9522 |
| Texture bundle TOC ends with 16 bytes of 0 | 64 of 64 |
| Scene graph bundle files are identical to the CNK members | 64 of 64 files |
| Bundle comes before its TOC in the file | 256 of 256 |

## Scene graph

| Subject | Address |
|---|---|
| `c6Graph::Load(c6InputStream&)`: graph layout, class factory, run-time classes | 0x001D2A10 |
| `ActiveCamera` (0x10C of the graph): only `Load` and `Save` use it | 0x001D2AAC, 0x001D3EB0 |
| `c6Read` of the links; `Parent` 0 gives a root | 0x001D30A4 |
| `c6BinaryInputStream::Read` (string, `f32`, `s32`, ...) | 0x00189D20 to 0x00189EF0 |

| Check | Result |
|---|---|
| Parse ends exactly at the end of the file | 4590 of 4590 graphs |
| `CROSS_GRAPH_CONNECTIONS` is 0 | 4590 of 4590 graphs |
| Connection source is `CurrentValue` of a `c6AnimationCurve` | 12283 of 12283 |
| `ConversionFactor` is 1.0, `InputIndex` is 0 | 12283 of 12283 |
| Links with `Parent` 0 | 15406, one for each root |
| Nodes of the transform tree with no link | 47 `c6EnvironmentFog`, 1 `c6Constraint` |
| Nodes with more than one parent | 8 meshes, 13 particle shapes, 1 emitter |
| `AttributeType` | 540 with the value 1, 48 with 4, 11673 with 5, 22 with fill bytes |
| Curve name ends with the name of the resolved attribute | 7705 of 8428 named curves. The other 723 use Maya names, such as `offsetV` for `UVOffsetV`. |
| Mesh, shader and texture references resolve in the same graph | All |

### Load functions

| Class | Address | Class | Address |
|---|---|---|---|
| `c6Base` | 0x001589F0 | `c6Texture` | 0x00181420 |
| `c6HierarchyBase` | 0x0016A0B0 | `c6Shader` | 0x0017BDC0 |
| `c6Shape` | 0x0017CC90 | `c6PS2Shader` | 0x00140F70 |
| `c6Transform` | 0x001834C0 | `c6Light` | 0x0016F3F0 |
| `c6FullTransform` | 0x00168510 | `c6EnvironmentFog` | 0x00166990 |
| `c6Joint` | 0x0016DB80 | `c6SpecularEnvNode` | 0x0017DA50 |
| `c6StaticTransform` | 0x00185B60 | `c6AnimationCurve` | 0x00155AB0 |
| `c6GeneralAttributes` | 0x00168E30 | `c6Clip` | 0x0015BDC0 |
| `c6PS2Mesh` | 0x00140400 | `c6AnimationManager` | 0x001567A0 |
| `c6PS2DeformedMesh` | 0x0013F940 | `c6Ramp` | 0x001610E0 |
| `c6PS2BlendMesh` | 0x0012A730 | `c6ColorRamp` | 0x00160830 |
| `c6DeformerNode` | 0x00164A30 | `c6ParticleShape` | 0x00176020 |
| `c6PS2ClusterMesh` | 0x0013F1A0 | `c6Emitter` | 0x00165820 |
| `c6PS2BlendShape` | 0x0012AD20 | `c6Field` | 0x00167580 |
| `c6GraphLoader` | 0x001D66A0 | `c6CollisionMesh` | 0x0015F940 |
| `c6CustomNode` | 0x00164650 | `c6CollisionBSP` | 0x0015E2A0 |
| `c6Camera` | 0x0015ACE0 | `c6NurbsCurve` | 0x001867F0 |
| `c6Constraint` | 0x001626B0 | `c6PS2Water` | 0x00144BD0 |
| `c6PS2WaterCluster` | 0x00141600 | `c6Trigger` | 0x00184500 |
| `c6PortalCell` | 0x001798C0 | `c6Portal` | 0x00178FC0 |
| `c6LightGroup` | 0x001877D0 | `c6Read(c6RampMapper*)` | 0x00161720 |
| `c6Read(c6ColorRampMapper*)` | 0x00161840 | | |

## Base classes

| Subject | Address |
|---|---|
| `c6HierarchyBase::Load`: stores `Visible` as a byte, `RenderMask` as `u16` | 0x0016A17C, 0x0016A184 |
| `c6Transform::Load`: sets `Visible` to 1. The `Load` functions of the derived classes call it. | 0x00183648 |
| `c6StaticTransform::Load`: does not set it. `PreRender` tests it. | 0x00185B60, 0x00185584 |
| `c6PS2Renderer::SetCullMode`: returns with no action | 0x0012D830 |
| Flags of `c6Shape` (0xBF of the node). Only readers: `c6PS2Mesh::PreRender` (`RecievesShadow`), `c6Shape::Render` (`CullMode`) | 0x001407C4, 0x0017C910 |
| `c6GeneralAttributes`: only its own functions use the class | 0x00168E30 |

| Check | Result |
|---|---|
| `CullMode`, `ReceivesShadowType` | Only 0 and 1 |
| Transforms with `Visible` 0 in the file | 3184. A curve or clip drives 29 of them. |
| Nodes with `Visible` 1 below these transforms | 55 graph loaders, 8 water nodes, 26 meshes, 59 particle shapes |
| `c6GeneralAttributes` is the last node | 4590 of 4590 graphs |
| `RenderMask` 4 on meshes and water, 2 on particle shapes, `FFFFFFFF` on all others | All nodes |
| Bounding values are `CD` fill bytes on the classes that the page lists | All nodes of these classes |
| `CullMode` of meshes with `Visible` 1 | 1673 with the value 0, 23170 with 1, none with 2 |
| Mesh bounding box is the box of its vertices | 25265 of 25265 meshes that are not blend meshes |

## Transforms

| Subject | Address |
|---|---|
| `c6Transform::ComputeMatrix`: test of `RotateType` | 0x001824DC |
| `c6Transform::UpdateHierarchy`: test of `InheritsTransform` | 0x00182E34 |
| `c6IKHandle::Solve`: reads `PreferredAngle` (0x14C) of two joints. No code reads `MotionSelector` (0x284). | 0x0016B734 |
| `c6TranslateRotateScaleMatrix4D`: `S · R · T` for `c6Transform`; jump table of the rotate orders | 0x0014C670, 0x002F0F70 |
| `c6FullTransform::_ComputeTransformMatrix` | 0x001686F0 |
| `c6PS2Mesh`, `c6PS2DeformedMesh`, `c6PS2BlendMesh::PreSortedRender`: test `Visible` of the mesh | 0x00140950, 0x0013FA40, 0x0012A2C0 |
| `c6Base::SetInputConnection`: takes the attribute type from the class | 0x00158E20 |
| `c6Base::_UpdateInputConnections`: writes each attribute type | 0x001590C0 |
| `c6Transform::PreRender`: returns before the child nodes if `Visible` is 0 | 0x00182BB0 |
| `c6Joint::ComputeMatrix`: local matrix, and `ParentScaleInverse` of the child joints | 0x0016D410 |
| `operator *(c6Matrix4D, c6Matrix4D)`: `a * b` in the code is the product `b · a` for row vectors | 0x0014B580 |

| Check | Result |
|---|---|
| `RotateType` 0, `RotateOrder` 0, `InheritsTransform` true | 57447 of 57447 transform nodes |
| `Quaternion` is (0, 0, 0, 1) on nodes that are not joints | 46060 of 46060 |
| `ParentScaleInverse` is 1 / `Scale` of the parent joint (each different MRB file one time) | 4774 of 4778. The others are (1, 1, 1). |

## Other nodes

| Subject | Address |
|---|---|
| `c6Camera::_SetFrustum`; called by `Update` after a change | 0x0015B0E0, 0x0015AB14 |
| `Spyro_Camera::MarkAsPlayerCamera`: 70 degrees, 1.23 | 0x001ED000 |
| `c6NurbsCurve::GetValue`; used by `Spyro_Camera`, `Spyro_MGItem_SpeedwayRacer`, `Spyro_Hazard` and others | 0x00186BC0 |
| `c6PS2Water::Update`: `SpeedFactor`, `DampingFactor` | 0x001457CC, 0x001457F0 |
| `c6PS2Water::PreSortedRender`: geometry of the clusters, `MaxViewDistance`, `DistanceCoef`, `LODHoldTime` | 0x00145C00, 0x00145E74, 0x001466B4, 0x001466DC |
| `c6PS2WaterCluster::LODDamper` | 0x00144560 |
| `c6PS2Water::Reaction`: `Density` | 0x001485C4 |

| Check | Result |
|---|---|
| Camera: `XMax`, `YMax` and `VerticalFOV` agree with the formulas | 823 of 823 |
| `TotalKnots = TotalControl + Degree - 1` | 146 of 146 curves |
| Position of a water cluster agrees with the formula | 2133 of 2133 clusters, 14 nodes |
| `AquaBitMap` with all 64 bits set | 0 of 610 |

## Level assembly

| Subject | Address |
|---|---|
| `SpyroNodeLoader::Load` | 0x00196D80 |
| `MSHCache::GetHandlePtr`: `sprintf("%08X.msh", id)` | 0x00195680 |
| `MSHCache::Load` | 0x00195F40 |

| Check | Result |
|---|---|
| `Filename` of a `c6GraphLoader` is in the same CNK | 1910 of 1910 |
| Cycles of includes | 0 |
| Root graphs of the table: named by `File`, and the largest tree of includes | 30 of 30 |

## Entities

| Subject | Address |
|---|---|
| `SpyroNodeLoader::LoadCustomNode`: dispatch on `Data[0]` | 0x00196EE0 |
| `SpyroNodeLoader::LoadCustomEntity` | 0x00197130 |
| `SpyroNodeLoader::AllocateSpyroEntity` | 0x001980E0 |
| `SpyroNodeLoader::LoadSubLevel` | 0x001970A0 |
| `CSpyroWorld::AddEntryPoint`: called if `Data[4]` is 14. Copies `BoundingBoxMin` and `BoundingBoxMax`. | 0x001E2040 |
| `CSpyroWorld::CreateEntity`: class of each entity type; `player` 2 creates `SpyroPlayer`, the camera and the HUD | 0x001E3BF0 |
| `Spyro_EDFManager::LoadEDF_Stream`: keywords and type values of EDF files | 0x00295240 |
| `Spyro_EDFManager::ParseEDFMechSection`: types of mechanisms | 0x002C1AF0 |
| `CSpyroWorld::LoadTriggerDefn`, `Spyro_EDFManager::LoadCDF`, `LoadPDF`: trigger, clump and projectile files | 0x001E08B0, 0x002A5F50, 0x002A6850 |
| `CLexer::CheckForToken`: keywords are not case-sensitive | 0x0026F7E0 |
| `Spyro_SubLevelTrigger::CheckActivation`: first `DeActiveSubLevels`, in the next call `SetActiveSubLevels` | 0x00246640 |
| `Spyro_SubLevelTrigger::Contains3D`: half size `0.5 × 100 × scale + 50`; `c6StaticTransform::GetScale2`: length of the matrix rows | 0x002462A0, 0x00186200 |
| Jump table of the kinds: 4 and 6 go to the end; 9 or more by the limit test | 0x002F4FF0, 0x00196F24 |
| All calls of `c6CustomNode::GetData`: `LoadCustomNode`, `LoadSubLevel` (value 1), `LoadCustomEntity` (values 1 to 5), `AddEntryPoint` (value 1), `CreateEntity` (value 6 for gems, value 1 for characters), sublevel trigger (from value 2) | 0x00164620 |
| `CreateEntity`: test of value 6 for type `s32` and 37 | 0x001E4330, 0x001E4478 |
| `CreateEntity`: type 0 becomes 2 if `player` is not 2; the copy of value 5 is not read | 0x001E3EDC |
| `BoundingBoxMin` and `BoundingBoxMax` read for types 11 and 20, and for triggers | 0x001E3CD0, 0x001E3DD0, 0x001E153C |
| `AddEntryPoint`: `strupr`, then the hash | 0x001E2070 |
| X scale of the parent to `GetNormalizedParameter` of the path, then `SetScale(1, 1, 1)`: enemy, racer, ring | 0x0020F9A8, 0x00210B08, 0x0020ED40 |
| `c6Graph::SetActiveSubLevels`, `DeActiveSubLevels`: compare the list with the `NodeID` of the parent of each sublevel | 0x001D5B40, 0x001D5D10 |
| `Spyro_SubLevelTrigger::Spyro_SubLevelTrigger(c6CustomNode*)` | 0x00246090 |

| Check | Result |
|---|---|
| Value types are 0 or 2 | 5357 of 5357 nodes |
| `BoundingSphereCentroid` = `BoundingBoxMin` | 5357 of 5357 |
| `BoundingBoxMin` of an entity = world position of its parent node, n-th link for n-th node (different files only) | 4961 of 4968 |
| Entities with a parent scale that is not 1 are items of a speedway | 94 of 94 |
| `player` is 2 for type 0, 0 for other types (different files only) | 4967 of 4968: one gem of type 0 in `td.mrb` has 0 |
| `unknown_5` is 0 (different files only) | 4961 of 4968: the other 7 are enemies in `mm.mrb` |
| `unknown_2` is 0 (different files only) | 66 of 70 |
| Sublevel names in triggers, without `NA`, are the name of a node in the same CNK | 367 of 367 |
| `State_Anim` is an animation name in the AGR file (all CNK files) | 1802 of 1805 |
| `FILE_NAME` is a clip of the model or of the clip library (all CNK files) | 5843 of 5938 |
| `BoundingBoxMax` as XYZ Euler angles = world rotation of the parent node (entities with a rotation, different files only) | 1762 of 1768 |
| Entry point name in `ExitInfo` is the name of an entry point | 43 of 50 |
| `Type` of the EDF file agrees with a gem, container, dragonfly or Sparx entity | 2877 of 2877 |
| The EDF file of an entity is in the same CNK (different files only) | 4908 of 4917 |

## Mechanisms, minigames and projectiles

| Subject | Address |
|---|---|
| `ParseEDFMechSection`: the class comes from the entries | 0x002C1AF0 |
| `Spyro_Mech::InitializeFromEDF`, `Update` | 0x0021A4B0, 0x0021A620 |
| `MechIdleClose` of the exit, power-up, statue, chest, Zoe | 0x0021CD90, 0x0021B8C0, 0x0021FC10, 0x00220300, 0x0021B010 |
| `Spyro_PowerUp::MechInUse`: end of a challenge | 0x0021BB90 |
| `Spyro_Hazard::Update`; whirlwind; booster ring | 0x0021EAA0, 0x0021C840, 0x0021C300 |
| `ParseEDFDynamicAI`; `Spyro_DynamicAI::FindBodyParts`: names of the platform nodes | 0x002AD700, 0x0019C120 |
| `Spyro_Platform::Update`, `Spyro_Spring::Update` | 0x0019A270, 0x00199960 |
| `ParseEDFMinigame`, `CreateMGItem`: class for each `Item_ID` | 0x0029CCD0, 0x0020B4A0 |
| `Spyro_MGArbitrator::InitializeFromEDF`, `Update`, `StartGame`, `TimerCallback` | 0x00214CF0, 0x002130B0, 0x002145B0, 0x00214A70 |
| `Spyro_MGItem::MarkForReset`: rounds and total; `EndGame` | 0x00218FB0, 0x001A55D0 |
| Speedway: `InitializeFromEDF`, `CountItem`, `CountLap` | 0x00217ED0, 0x00217760, 0x002178A0 |
| Drum game: `InitializeFromEDF`, `PlayNewSequence`, `CheckForDrum` | 0x00215910, 0x00216030, 0x00215EB0 |
| `ParseProjectile`; `SpyroProjectile::Launch`, `Update`, `Contact` | 0x002A99C0; 0x001C66C0 and 0x001C6940, 0x001C4EC0, 0x001C5A10 |
| `SpyroPlayer::LoseHealth`: subtracts the given amount | 0x00221890 |
| `ALWAYS_ON`: `SpyroProjectile::PreRender`, limit 2.0e8 for the square of the distance to the player | 0x001C5F98 |
| Pickups: `RegisterProjectileType` (types 10, 11 and others), `SpyroPlayer::ShowCollectableCounter` (`TargetValue`, `TargetWorldFlag`) | 0x001C26BC, 0x00222ED0 |
| `ADD_TO_COLLECTABLE_LIST`: `GetFreeProjectile` | 0x001C2F64 |
| `ParseEDFShrapnelIndvDefn`; `Spyro_ShrapnelGenerator::Generate`; `Spyro_Shrapnel::Update` | 0x002BF8C0, 0x00226CA0, 0x00224900 |

## EDF and AGR files

| Subject | Address |
|---|---|
| `Force`: stored by the parser, copied to the entity, tested in `Spyro_SparxConvMech::Activate` with bit 5 of the settings byte 0x5380 of the saved game | 0x002A40B0, 0x0022D318, 0x0022D750 |
| `ParseClump`; `Spyro_Clump::PreRenderActive`: size = number × distance | 0x002A9580, 0x001CB8B0 |
| `Spyro_Exit::MechInUse`: if `SetNextWorld` returns 0 (same level), `GetEntryPoint` and `Teleport` | 0x0021D1F0, 0x001B2150, 0x001E1FD0, 0x002233F0 |
| `SAVE_ENTRY_POINT`: bit 2 of the flags; exit: name to the world; `UpdateMenuLoadScene`: uses it for `THE_HUB` | 0x002C28C8, 0x0021CCB8, 0x002CBE08 |
| `SAVE_ENTRY_POINT` of a hub exit: whirlwind. A comment in `c9_from_hub.edf` says the same. | 0x0021DF48, 0x0021E28C, 0x0021E41C |
| Springs: `ParseEDFDynamicAISpringPhysics`. `Spyro_Spring::Update` reads the forces and none of the frictions; no other function reads them. | 0x002AC9F0, 0x00199960 |
| `Recoil`: speed after the hit (speedway enemy, spider); `UpdateRecoil` | 0x002102CC, 0x00212628; 0x0020F3C0, 0x00211BF0 |
| `DrumAnim`: `Spyro_MGItem_TikiDrummer::Drum` uses `rand()` | 0x00211780 |
| AGR keywords: numbers in `AnimStateDataBank::Load`, flags in `LoadStateDefinition` | 0x00267700, 0x00264F50 |
| `STATE_GRAPH`: `LoadStateGraph`; list used by `ValidateAndPushState` (calls `c6Clip::PreCache`) | 0x00265F40, 0x0026AE34 |
| `PRECACHE`, `LOCKED`: `AnimStateDataBank::Connect` | 0x0026A10C, 0x0026A134 |
| `INTERRUPTIBLE`, `OVERRIDE`: `UpdateAnim`; `OVERRIDE` calls `FlushStack` | 0x0026C940, 0x0026B104 |
| `NOBLEND`: `BeginGlobalState`; `OVERLAPPING_AREA`: `BeginOverlay` | 0x0026BBE0, 0x0026B830 |
| `CYCLING`, `NORMALSPEED`, `CHANGEDIR`: `STATESTRUCT::Update` | 0x00264540, 0x002644D8, 0x00264588 |

## AI states

| Subject | Address |
|---|---|
| `Spyro_EDFManager::ParseEDFAIDef`: all AI keywords; default health 1 | 0x002AEFD0 |
| `ParseEDFAIStateDef`, `ParseEDFAIStateConditions`, `ParseEDFAIStateLoMoveControl`, `ParseEDFAIStateStateControl` | 0x002B6900, 0x002B73A0, 0x002B9600, 0x002BA270 |
| `ParseEDFAIStateDamage` (reads and drops `Damage_Amount`), `ParseEDFAIStateFlag`, `ParseEDFAIStateHealth`, `ReadDamageEffect` | 0x002BA610, 0x002BEE90, 0x002BDA40, 0x002BBCF0 |
| `ParseEDFAIHiMove`: `Move_Control` | 0x002B6100 |
| `LoadAngleRange`: degrees to 1 − cos | 0x002B9E50 |
| `Spyro_AI::OnUpdateState`: order of the tests, end of a cycle | 0x001A20D0 |
| `Spyro_AI::CheckImmediateStateSwitch`: flows with number 0 | 0x001A4280 |
| `Spyro_AI::ChooseNextState`: flows at the end of a cycle | 0x001A3020 |
| `Spyro_AI::TestStateConditions` | 0x001A3310 |
| `HasRunTooFewTimes`, `IsFreeToRunAgain`, `KeepRunningSpecialCase`: `Num_times` | 0x001A6F60, 0x001A6F80, 0x001A6FC0 |
| `Spyro_AI::OnEnterState`: sets the times of all states to 0. `OnReenterState`: clears hits and events only. | 0x001A4550, 0x001A4760 |
| `Spyro_AIStateMachine::OnEnterThisState`: flags, targets, paths, minigame actions | 0x001A6800 |
| `Spyro_AI::Update`: `PreDie` for each hit, `Die` only if a vulnerability agrees; reset by distance | 0x0019D510 |
| `Spyro_AI::Die`, `AddHealth` | 0x001A4960, 0x001A4AA0 |
| `Spyro_AI::UpdateAttack`, `UpdateMotion`, `UpdateRoute`, `UpdateDeathMotion` | 0x0019EAE0, 0x001A0840, 0x0019F020, 0x0019FC50 |
| `Spyro_AI::DamageEffectsStart`, `DamageEffectsEnd` | 0x001A2B20, 0x001A2E90 |
| `Spyro_AI::ToPrune`: distances 3000 and 5000 | 0x001A26E0 |
| `Run_On_Spline_From` words; `AI_Route::Update`, `GetNextCurveIndex`, `Reset`, `SetPath` | 0x002B9600, 0x001A5A10, 0x001A65F0, 0x001A58B0, 0x001A64A0 |
| `c6NurbsPath::InterpPath`, `TakePath`, `InterpLoop` | 0x00186E10, 0x00186EE0, 0x001870F0 |
| `SpyroPlayer::LoseHealth`, `Spyro_Spyro::TakeDamage`, `RespondToHit`: damage type selects animations 0x13, 0x3A to 0x3C (hit) and 0x31, 0x3D, 0x3E (death) | 0x00221890, 0x0023CCD0, 0x00234C50 |
| `CSpyroWorld::RegisterCountableEnemy`, `Spyro_KillCounter::Update`; `KillCounter` and `ChallengeCounter` in `CSpyroWorld::ParseScene` | 0x001E5210, 0x002D8ED0, 0x001DD4D0 |
| `ParseEDFRespawnDistance` (× 100, squared); test in `Spyro_AI::Update` | 0x002C19F0, 0x0019D588 |
| `Spyro_AI::DistancePrune`; distances to the player and to the camera in `Spyro_Entities::Update` | 0x0019D360, 0x00209270 |
| `ParseEDFAIStateConversation` | 0x002BDC80 |
| `Spyro_Conversation::LoadConversationScript`, `ParseScriptBranch`, `ParseChoiceBranch`, `ParseCondition`, `ParseField` | 0x001FD4E0, 0x00201D40, 0x002034D0, 0x00203700, 0x00203EF0 |
| `Spyro_Conversation::RunScript`, `DoStatement`, `CheckCondition`, `GoToBranch`, `ToAbortConversation`, `EndConversation` | 0x001F9FF0, 0x001FB7D0, 0x00206C00, 0x002070F0, 0x00207180, 0x002071E0 |
| `Spyro_Conversation::TakeDragonflies`: empty | 0x00205E50 |
| `FORCE_CAMERA_LOOK`: bit 17 of the state flags, tested in `OnEnterThisState` and `OnExitThisState` | 0x002B6E90, 0x001A6900, 0x001A6704 |
| `State_AnimTweak`: `Spyro_AI::PlayCurAnim` copies it to the speed of the animation arbitrator | 0x001A4400 |
| `Spawn_Pool`: `ParseEDFAISpawnPool` and `ResolveShit` call `EDFSpawnAI` | 0x002B6650, 0x001A74B0, 0x001E2120 |
| `AttachedTo`, `Offset`: movement type 4 in `Spyro_AI::UpdateMotion` | 0x002B63CC, 0x001A08C0 |
| `WaitAnim`: copied to byte 0x54 of `Spyro_AIStateMachine`, which nothing reads | 0x002BDE20, 0x001A78A4 |
| `Direction` of shrapnel: the parser reads the number and stores nothing | 0x002C017C |
| `FaceHeight`; `WalkAnim`; `NoLook` in `RunScript` | 0x001FA138; 0x001FAAE4; 0x001FA808 and 0x001FAD64 |
| `SpeakAnim`, `IdleAnim`: `MusicNotify`; `InitAnim`: `LoadConversation` | 0x002078C4, 0x0020794C, 0x001FD46C |
| `ReverseTab`: inverts the side that the game gives to `c6TextBox::ShowTextBox` | 0x00201720, 0x001FA8B8, 0x002D6840 |
| `CameraRange`: `Spyro_Camera::Zombie_SetRange` (square); `CameraView`: in `DoStatement` | 0x001F3220, 0x001FCDAC |
| Mark of a field: `UpdateFields` | 0x00206840 |
| First branch of two with the same number: `GetBranch` | 0x00201CE0 |
| `Spyro_EDFManager::ReadWorldFlag`; base of each level in `Spyro_GameSave::Spyro_GameSave` | 0x00295190, 0x0019886C |

| Check (different files only) | Result |
|---|---|
| `State_Flow` names a state of the same file | 9043 of 9043 |
| `Startup_State` names a state of the same file | 428 of 429 (not in `lava_projectile_8m.edf`) |
| Keywords in `Conditions_Control` are known | all |
| Frozen states have a flow with number 0 to a state with a `Time_limit` | 118 of 129 |
| Conversation scripts with only known keywords and values | 154 of 154 |
| Next branches in conversation scripts that exist | 599 of 600 (not branch 4 in `c9_danny.scr`) |
| `Script` names a member of the same CNK | 108 of 108 |

## Meshes

| Check | Result |
|---|---|
| `MeshOffset` is the start of a batch | 25561 of 25561 |
| Batches of the shader strips are in the mesh | 25561 of 25561 |
| `NumberVertices` = sum of UNPACK counts at 0x001 | 25265 of 25265 meshes that are not blend meshes |
| `ShapeAmount` = `NumberTargetMeshes` of the blend shape | 296 of 296 |
| Second UNPACK at 0x061 ⇔ `NumberTexCoords` ≥ 2 (each different MRB file one time) | 276 of 276 meshes with 2 or more, 0 of 12575 with 1 |
| Contents of the second set | `NumberTexCoords` 2: values in 143 of 144 meshes. 3 and 4: fill bytes in all 132 |

## MSH geometry

| Subject | Address |
|---|---|
| VU1 program `FixedPointConverter`: color × 1/255 (ITOF0), normal ITOF15 | `VuCode.dsm` |
| `c6VectorUnit::LoadVuCodeSend`: sends the VU1 program when it changes | 0x0014EA30 |

| Check | Result |
|---|---|
| Batches in all MSH files | 168881 |
| Triangle winding agrees with the vertex normals | 99% of triangles |
| Address of MSCAL and MSCALF is 0 (748 different files) | 13394 of 13394 |
| MSCAL or MSCALF is in the first batch of each shader, MSCNT in the others (rigid and skinned meshes) | 101913 of 101913 |

## Skinning

| Subject | Address |
|---|---|
| `c6PS2ClusterMesh::doDeform`: writes the identity, then the matrix of each joint | 0x0013F380 |
| VU0 program `SkinClusterVUCode`: `Bind · world · inverse(Matrix)` | 0x002E2280 |
| VU1 program `Vu1SkinCluster`: skins positions and normals | 0x002E7C40 |
| VU1 program `Vu1SkinClusterNN`: skins positions only | 0x002E7EA0 |
| `c6PS2BlendShape::doDeform`: writes the weights | 0x0012AF90 |
| VU1 program `Vu1BlendShape`: adds weight × difference to positions and normals | 0x002E80A0 |

| Check | Result |
|---|---|
| `OriginalMesh` of a cluster mesh is a `c6PS2DeformedMesh` | 1183 of 1183 |
| `OriginalMesh` of a blend shape is a `c6PS2BlendMesh` | 296 of 296 |
| `TransformIDArray` entries are `c6Joint` nodes of the same graph | 1183 of 1183 |
| `Matrix` is the identity | 1183 of 1183 |

The next checks use each different MRB file one time.

| Check | Result |
|---|---|
| Matrix address is a multiple of 4 and its slot is in the joint list | All influences of 315174 vertices |
| Influences with a weight use slot 0 | 0 |
| Sum of the weights is 1 (±0.001) | 315139 of 315174 vertices. The others are in one mesh. |
| `VerticesAmount` of a cluster mesh is 0 | 398 of 398 |
| Blend meshes have `ShapeAmount + 1` batches for each group, and `NumberVertices` = 32 × groups | 80 of 80 |
| Bounding box of a blend mesh is the box of its base positions | 80 of 80 |
| Base normal + normal difference has length 1 (±0.02) | 112747 of 112747 target vertices |
| Clip outputs with attribute id 9: the index is a target, and the default is `WeightArray[index]` | 54 of 54 |

## Textures

| Check | Result |
|---|---|
| PXT files decode with the rules of the page | 9522 of 9522 |
| Format, size and level count agree with the PixelMaps | All PixelMaps |
| Sizes are powers of two, levels halve | 9522 of 9522 |
| Used alpha above 0x80 only as all-0xFF or 0xCD | 9522 of 9522 |

## Texture node

| Subject | Address |
|---|---|
| `c6Texture::SetTexture`: UV transform | 0x00181B20 |
| `c6RotateMatrix2D` | 0x00148DB0 |
| `c6Texture::GetAnimationFrameIndex`: flipbook frame. `t0` is `c6Base::_StartTime`, which `c6Base::Load` writes | 0x0017E640, 0x003252D0, 0x00158A4C |
| `TotalGsMem` × 256 is the number of uploaded bytes; `MipGsOffset` is added to the VRAM address of the texture | 0x0013C250, 0x0013C300 |
| PXH files: `c6Texture::LoadRawTexture` reads 128 bytes, copies the fields to a PixelMap, then reads the PXT file with the same name; font name `%s.PXH` in `c6TextBox::LoadAssets` | 0x00180AD0, 0x002D41C4 |
| Upload writes the addresses in `tex0`, `miptbp1`, `miptbp2` | 0x0013C428, 0x0013C45C, 0x0013C490 |
| `Refresh`: `c6Texture::SetTexture` calls `RefreshTexture`, then writes false; `c6SpecularEnvNode::PreRender` writes true | 0x00181B48, 0x00137570, 0x0017D828 |
| `IsManaged`, `IsHighlight`: own copy of the pixels | 0x00180170, 0x0018061C |

| Check | Result |
|---|---|
| PXH files: `NumQWords` × 16 and `TotalMainMem` are the size of the PXT file | All 192 files (5 different) |
| `NumQWords` × 16 and `TotalMainMem` = PXT size | 30820 of 30820 PixelMaps |
| `MipGifTagOffset` = offsets of the level setup tags | 30820 of 30820 |
| `NumMipLevels` = levels in the PXT file | 30820 of 30820 |
| PixelMap `Width`, `Height` = texture node `Width`, `Height` | 30820 of 30820 |
| `IsHighlight` true ⇔ `HasPalette` false | 30551 of 30551 textures |
| `Format` 22 ⇔ T4 | 30551 of 30551 textures |

## Shaders

| Subject | Address |
|---|---|
| `c6PS2Shader::SetShader`: sets each pass | 0x001411A0 |
| `c6PS2Renderer::_InitializeTables`: GS ALPHA table | 0x0012C760 |
| `c6PS2Renderer::SetTextureCoordGenFn`: VU mode | 0x00136F70 |
| VU1 `Vu1MultiPass`, `_$_3DPipe_TexGen`: coordinates of each VU mode | 0x002E8330 |
| `c6SceneGraph::PostLoadInit`: screen copy for generator 30 and `Refractive` | 0x001D0760 |
| `c6SceneGraph::PostRender`: copies the screen; two calls in `c6SceneGraph::Render` | 0x001D0260 |
| `c6SceneGraph` constructor: creates `FXTexture`, 256 × 256 | 0x001CCEE0 |
| `c6SceneGraph::Render(c6Renderer*)`: draw phases | 0x001CEBE0 |
| `c6Renderer::SetRenderMask` | 0x0013BD70 |
| `c6PS2Shader::AddSortedNode`: gets the render mask of a mesh | 0x00141450 |
| `compareShader`: sort by texture of the first pass | 0x001D03A0 |
| `c6Mesh::Connect`: replaces the render mask from the shader fields | 0x00171580 |
| Masks, alpha test and depth write of the phases, in `c6SceneGraph::Render` | 0x001CF274, 0x001CF480 to 0x001CF4B8, 0x001CF560 to 0x001CF598, 0x001CF638, 0x001CF748 to 0x001CF768, 0x001CF90C to 0x001CF944 |
| `c6PS2Renderer::SetAlphaTestFunction`: test 4 is GEQUAL, 7 is ALWAYS | 0x0012D680, table at 0x002F0360 |
| `c6SpecularEnvNode::PreRender`: light spots of the highlight textures | 0x0017D200; brightness 0x0017D568, size 0x0017D590 and 0x0017D630, limit 0.5 at 0x0017D678, copy 0x0017D760 |
| Material fields with no reader in the shader, mesh and specular classes: `AmbientColor`, `Color`, `IncandescenceColor`, `Transparency`, `Reflectivity`, `GlowIntensity`, `RefractionIndex` | Search for the offsets 0x18 to 0x6C |

| Check | Result |
|---|---|
| Passes with write mask (false, false, false, true) have `FogEnabled` and `LightPass` false | 409 of 409 |
| Sphere map in the running game (start of `L_1_DD`): the normal from the coordinates also gives the vertex color, within 4 of 255 | 1541 of 1541 vertices of three character textures |
| Bump offset in the same frame: coordinates follow the screen position, with the offset for a normal that points up | 769 of 769 water vertices on the screen, error below 0.0001 |
| Heat haze in the running game (exit portal in `L_1_DD`): coordinates follow the formula, `r` from 1 to 2 | 648 of 648 vertices on the screen, `r` from 1.001 to 2.007 |
| `NumberBlendStages` is 1 | 15527 of 15527 passes |
| First pass has a blend that uses the framebuffer ⇒ the shader has a row in the table of render masks | 6419 of 6419 shaders |
| `HighlightTexture` is a pass texture ⇒ the pass has `SphereReflectionMap` | 1014 of 1014 shaders |
| `HighlightTexture` is equal to the entry of the `c6SpecularEnvNode` | 1136 of 1153 shaders. The others are not in a list |

## Lighting and fog

| Subject | Address |
|---|---|
| `c6Light::SetLight`: ambient color; no call if `Intensity` is 0 | 0x0016FB30 |
| `c6PS2Renderer::SetAmbientLight` | 0x0012E490 |
| `CSpyroWorld::LoadScene`: creates and loads the light kits, default names | 0x001DAF60 |
| `c6LightKit::AddLight`: four lights at most | 0x00188170 |
| `c6LightKit::SetLights` | 0x001884A0 |
| `Spyro_Entities::InitializeAfterLoad`: gives the character kit to an entity | 0x00208300 |
| `Spyro_AI::TurnBlue`: freeze kit | 0x001A4BB0 |
| `c6Light::Connect`: links the light to the parent of each linked node | 0x0016F900 |
| `c6HierarchyBase::SetLightingNode`: two lights at most | 0x00169770 |
| `c6HierarchyBase::PreRender`: sets and restores the linked lights | 0x001697B0 |
| `SetClosestPointLights` | 0x001D68C0 |
| `c6PS2Renderer::SetDirectionalLight` | 0x0012E4D0 |
| `c6PS2Renderer::SetPointLight` | 0x0012E790 |
| `Spyro_Weapons::Fire`: puts the light of the weapon in the effect light list | 0x0024BF60 |
| `c6SceneGraph::PreRender`: sets the lights of the effect light list for the scene | 0x001CE7B4 |
| `c6PS2Renderer::Initialize`: limits of four lights, unit scale 100 | 0x0012C0D0 |
| `c6PS2Renderer::ClearLights`: ambient color back to the base color (black) | 0x0012E100 |
| `c6Renderer::SetLightingEnabled`: stores `LightPass`, which no code reads | 0x0013D5C0 |
| VU1 `Vu1MulMatrix`: normalizes the matrix rows for normals | 0x002E2410 |
| `c6PS2Renderer::SetFogMode`: VU1 fog parameters | 0x0012D840 |
| `c6PS2Renderer::SetFogColor` | 0x0012D8A0 |
| `c6SceneGraph::EnableUnderwaterFog`; called by `Spyro_Camera::CameraLookAt` | 0x001D1730 |
| `Spyro_Camera::MarkAsPlayerCamera`: near plane 10, far plane 700000 | 0x001ED030 |
| `c6PerspectiveProjectionMatrix` | 0x0014D580 |
| `FogTrigger::Update`: distance test and weight; no effect without a fog node | 0x001CC340 |
| `CSpyroWorld::ParseFogTrigger`: stores the square of `ActivationDistance` | 0x001E152C |
| `CSpyroWorld::Begin`: gives the transform of the player camera to the triggers | 0x001E5DAC |
| `FogTrigger::InitializeAfterLoad`: finds the fog node with `c6Graph::GetNode` | 0x001CC4B0 |
| Fog trigger blend, in `c6SceneGraph::Render` | 0x001CEF64 |
| Fog node lookup by name hash, in `c6SceneGraph::Render` | 0x001CEF00 |
| VU1 lit programs (`Small3DPipe`, `PDLight`, `PointLight`) and fog programs (`Small3DPipeClip`, `PDLightFog`) | `VuCode.dsm` |

| Check | Result |
|---|---|
| Visible meshes with black vertex color | 8721 of 24547 |
| Ambient lights named `envFogLight` | 36 of 36 |
| Ambient lights with no `LinkedNodes`, not in a light kit | 36 of 36 |
| `triggerFogMaterial` nodes in a CNK that has fog triggers | 0 of 2 CNK files. The nodes are only in `ice_explosion.mrb` (`BOSS`, `L_5_MM`), which have no triggers |
| World kit file is in the CNK | 64 of 64 CNK files that name kits |
| Vertex colors of the running game (start of `L_1_DD`, level meshes) agree with the vertex color and world kit within 2 of 255 | 99.1% of 23380 vertices. The others are in two moving clouds |
| Vertex colors of entities with black vertex color in the same frame are possible with the character kit within 2 of 255 | 3000 of 3000 sampled vertices (world kit: 18.5%) |
| Fog values of the running game are equal to the formula (level meshes, partial fog) | `L_1_DD`: 99.9% of 3372, 99.4% of 2753, 99.9% of 3339 vertices. `THE_HUB` underwater: 99.4% of 813. All others are within 1 of 255 |
| Fog color register in the running game is `Color` × 255, rounded down | `envFogMaterial` of `L_1_DD`, `underwaterFogMaterial` of `THE_HUB` |
| Point light in the running game (fire breath in `L_1_DD`): world kit and one fitted point light agree within 1 of 255. The vertex colors are rounded down. | 2734 of 2734 lit level vertices. Constant and `1 / distance²` falloff do not agree |
| Color ratio of the fitted light and of `Fire_lightShape` | 0.452, 0.215 and 0.452, 0.216 |
| Intensity of the fitted light is in the range of the animation curve | 8.39, range 0 to 10 |
| Kit lights named `key...` come from above, `under...` from below | All |

## Particles

| Subject | Address |
|---|---|
| `c6Emitter::UpdateHierarchy`, `_GetNumberOfNewParticles`, `_EmitOmniParticles`, `_EmitDirectionalParticles` | 0x001653F0, 0x00165BC0, 0x00165C10, 0x00165F70 |
| `c6ParticleShape::AddParticle`, `Update`, `PreRender`, `Render` | 0x00177170, 0x001731F0, 0x00174EE0, 0x00175310 |
| `c6ParticleShape::Clear`, `RestoreInitialState`: `SaveInitialState` | 0x001730D0, 0x00175DC0 |
| `LifeSpan`: limit of the frame time | 0x00165694 |
| Fields that only `Load`, `Save` and `Clone` read ("Not used") | Search for the offsets in the emitter, field and particle classes |
| `c6RampMapper::Evaluate`, `c6ColorRampMapper::Evaluate`, `c6Ramp::Evaluate` | 0x00161420, 0x00160600, 0x00161490 |
| `c6FieldFn::Execute` and Air, Gravity, Radial, Turbulence | 0x00128340, 0x00128500, 0x00128CC0, 0x001292B0, 0x00129750 |
| `c6Noise3DFn::Calculate`; random table; constants | 0x002D1B20, 0x002E1E00, 0x003043E0 |
| `c6PointIntegrationFn::_ExecuteEuler` | 0x00125790 |
| Names of `RenderType`, `CollisionType`; jump table of `FieldType` | 0x002E0A60, 0x002E0A90, 0x002F0210 |
| `c6PS2Renderer::RenderSpriteList`; VU1 sprite, rotated sprite | 0x00134810, 0x002E97A0, 0x002E9C90 |
| `Spyro_Camera::MarkAsPlayerCamera`: field of view, aspect ratio | 0x001ED000 |

## Animation

| Subject | Address |
|---|---|
| `ANIMCache::GetHandlePtr`: `.ani` name | 0x001967E0 |
| `c6AnimationCurve::Load`: stores `MeshOffset` / 4 as an offset in words | 0x00155AB0 |
| `c6AnimationCurve::SetMemoryPointers`: finds the arrays in the `.ani` file | 0x00155E80 |
| `c6AnimationCurve::_Interpolate`: curves with keys, infinity modes, steps | 0x00155460 |
| `c6AnimationCurve::_Indexpolate`: values-only curves, 30 keys per second | 0x001550A0 |
| `c6AnimationManager::EvaluateClip`: `CharacterMapArray`, `OffsetType` | 0x00156B10 |
| `c6AnimationManager::UpdateClipTimes`: clip time, `Loop`, `Scale` | 0x00157000 |
| `AnimStateArbitrator::FillOutput`: blend of clips and angles | 0x0026CFD0 |
| `c6AnimationManager::Load`: reads `PriorityArray` into a local buffer that nothing reads | 0x00156854 |
| `c6AnimationManager::Connect`: starts the clips with `ActiveArray` true | 0x00156AA8 |
| `c6AnimationCurve::Update`: `UseCurrentTime` | 0x00155940 |
| `c6Ramp::Evaluate`, `c6ColorRamp::Evaluate`: interpolation formulas, times outside 0 to 1 | 0x00161490, 0x00160A90 |
| `c6StaticTransform::EnumerateAttributes`: the class has 15 attributes; `c6Base::SetInputConnection` does not test the id | 0x00185AE0, 0x00158E20 |

| Check | Result |
|---|---|
| The `.ani` file of each clip is in the CNK | 5306 of 5306. 13 have the size 0. |
| Key times increase, start at `StartTime` and end at `EndTime` | 416986 of 416986 external curves with keys |
| All external curves end inside the `.ani` file | 422923 of 422923 |
| `CharacterMapArray` values are less than `NumberOutputs` | 5306 of 5306 clips |
| `DefaultOutputArray` is the value of the node, for translation, rotation and scale | 43600 of 43600 |
| Constant scale curves are equal to the rest value, not to 0 (rest values above 0.5) | 14207 of 16337. 117 are 0. |
| `UseCurrentTime` is true | 435704 of 435704 curves |
| `PriorityArray` is 0 | 1332 of 1332 managers (2 have no clips) |
| `Interpolation` | `c6Ramp`: 7399 Linear, 27 Smooth, 12 Bump. `c6ColorRamp`: 1057 Linear, 344 Smooth. |
| Connections to `c6StaticTransform` | 8 to id 15, 14 to id 20 |

## Collision

| Subject | Address |
|---|---|
| Line test of the BSP: visits the children by side of the plane | 0x0018E5C0 |
| `Spyro_Armed::GetSurface`, `GetSurfaceProp`: ID bits | 0x001C3250, 0x001C32A0 |
| `RespondToFloorCollision`: types 3 (water) and 5 (damage) | 0x00242AE0 |
| `ParseScene`: the `VariableSurface` line; `SetVariableSurfaceTableEntry` | 0x001DCBEC, 0x001A9260 |
| `UpdateVariableSurfaces`, `GetVariableSurface`: index from three flags | 0x001A9100, 0x001A92C0 |
| `Spyro_EDFManager::ParseEDFClipEffect`: surface names and their numbers | 0x002A4A40 |
| Type 2: `UpdatePhysicsOnIce`, `UpdateSkatemarks`, reflection in `PreRender` | 0x00239180, 0x0023D610, 0x0023CDB0 |
| Type 3: `RespondToWATERCollision`, `GoUnderwater`; tests of property 1 | 0x00243800, 0x0023A440; 0x00243814, 0x0023576C, 0x0023A82C |
| Type 4: `Spyro_Armed::TurnAwayFrom`; breath | 0x001C4980; 0x00247338, 0x00248D5C, 0x0024A5D0 |
| Type 5: `RespondToDAMAGECollision` | 0x00243B70 |
| Type 5 as ground: action 0x15, which `RespondToHit` starts; the game moves the player (`Zombie` functions, 0x4A8 of the player object and 0x60 of `SpyroPlayer`) | 0x00242B30, 0x00234C50; 0x00242B40 |
| Property 1 of type 5: all readers of the property first test for type 3 or 10, or run only while the player slides or swims | 0x0023572C, 0x0023F250, 0x00233688, 0x00259F30, 0x0023EB24, 0x00243814, 0x0023A82C, 0x00232628, 0x00232D04 |
| `VariableSurface` slots: `LoadWorld` sets the 8 flags to −1; the setter writes the flag to slot `n & 3` and the IDs to slot `n`; the update skips flags below 0 | 0x001B18D4, 0x001A9264, 0x001A9140 |
| Type 6: `HandleSlideCollision`, `UpdateTranslationSliding`; property bits 0 and 1 | 0x0023E2F0, 0x002325E0; 0x00232D0C, 0x0023262C |
| Type 10: start of the fall, for each property | 0x00233690, 0x0023F250, 0x0023581C |
| Type 10: end of the timer, `KillPlayer` and `StartDeathFade` | 0x002313BC, 0x00231404 |
| Type 6: top speed factors | 0x002405CC |
| Type 11: start of climbing, `HandleClimbingCollision` | 0x0023F754, 0x00241460 |
| Gems: `SpyroGemLite::UpdateAndPreRender` | 0x001C07E8 |
| Entities: `ComputeGroundInfo` | 0x0020AB20 |
| Plane of a polygon: `CopyPolygon`, `c6Plane::Set` | 0x0018A8A8, 0x0014DCE0 |
| Point in a polygon | 0x0018DAC0 |
| Line test of a polygon; of an array | 0x0018E734, 0x0018E880 |
| Sphere test of the BSP; of a polygon; the wall flag | 0x0018ED00, 0x0018E0D0, 0x0018EEF4 |
| Line test of a collision mesh: stored normal, sides | 0x00123C90, 0x00123D54 |
| Sphere test of a collision mesh | 0x001EB270, 0x0018C370 |
| `Active` is only written | 0x0015DCF0, 0x0015F5E8 |
| Level BSP: `c6Graph::Load` stores it in the BSP manager of the world | 0x001D2DD8 |
| `ParseEDFCollision`: `Primitive`, `ID`, `NPE_Radius` | 0x002A3590 |
| Numbers of the primitives: 1 `Box`, 2 `Cylinder`, 3 `Sphere`, 6 `Pill`, 7 `Mesh` | 0x0029AC68, 0x0029AD08, 0x0029ADA8, 0x0029AE48, 0x0029AEE8 |
| `Spyro_Entities::InitializeAfterLoad`: finds the helper nodes, computes the radius | 0x002084C8 |
| Helper node names | 0x00325030 (`bbc`, `bbc_1`, `csph_1`, `cmesh_1`), 0x002F95A0 (`bbc`) |
| `CollideWithNonPlayerEntity`: box, no box, sphere, capsule, mesh | 0x001EBDD4, 0x001EC060, 0x001EC248, 0x001EC594, 0x001EC7E8 |
| Capsule: the segment uses the second matrix row; `ComputeMatrix` has the scale in this row | 0x001EC628, 0x0014CA68 |
| ID bit 0x100: test for floors; set for frozen entities | 0x0023F00C, 0x001EBCC4 |
| Entity against entity: `FindIntersectingNPE`; `CollideNPE_Ignore` | 0x001EB9F0, 0x0019E094 |
| `NO_BSP_COLLISION`: parser; tests in `ComputeGroundInfo` | 0x0029C40C, 0x0020A9D8, 0x0020ACE0 |
| `walkable_surface_A`: `Spyro_DynamicAI::FindBodyParts`, `Spyro_Platform::Update` | 0x0019C120, 0x0019A270 |

| Check | Result |
|---|---|
| CNK files with a BSP | 30 of 64, one BSP each |

Checks on each different MRB file one time (953 files, 26 BSPs, 113 collision meshes):

| Check | Result |
|---|---|
| Polygons below `Direction` 0 are in front, below 1 behind the plane (tolerance 0.02) | 879110 of 879110 pairs of plane and polygon. The opposite sign of `PlaneConstant` fails. |
| BSP polygons that are nearly horizontal and face up | 36729 up, 4981 down |
| Polygons with no area; not convex; more than 1 unit from flat | 1; 35; 20527 of 97784 |
| Stored normal of a collision mesh triangle agrees with its winding | 7198 of 7367 |
| Identity world matrix | 26 of 26 BSPs, 28 of 113 collision meshes |
| Distance between a collision floor and the drawn mesh above or below it is less than 20 units | `THE_HUB` 97%, `MG_HM_L` 95%, `L_4_C9` 90%, `L_5_MM` 89%. With x mirrored: less than 8%. |
| Type 11 polygons that are nearly horizontal | 0 of 395 |
| Drawn material at type 10 polygons (sample, nearest within 150 units) | ID 0x0A: nothing drawn at 604 of 613 triangles. ID 0x2A: lava or honey in most triangles. |
| Drawn material at type 2, 3 and 5 polygons (sample) | Ice, water, and lava or honey textures |
| Type 6, bit 1 (128 polygons in `MG_MM_L`) | On a ramp that goes up |
| Random lines and spheres near the polygons of 26 BSPs: the tree gives the same nearest hit as a test of all polygons | 10399 of 10400. The other one hits a polygon that is not flat. |
| The same, with the array rule | The nearest hit in 10400 of 10400 |
| BSP polygons with a vertex more than 20 units from the plane of the first three vertices | 9314 of 97784 |
| `ID` in the `Collision` section of the EDF files | 0 in 607, 256 in 189 |
| Polygon arrays with 2 or more polygons | 413; all polygons of the array are in one plane in 393 |
| Memory of the running game, `L_1_DD`, capsule of Moneybags | Second row of the world matrix has the length 2.543, equal to `Scale.y`. So the scale is used twice. |
| Memory of the running game, `L_1_DD` and `L_4_C9`: `Scale.x` of the `bbc` nodes | Half of the file value for `Pill` (52 of 52 with a match in the files) and `Cylinder` (4 of 4), equal for `Box` (12 of 12). The code multiplies it by 100, so the radius is 50 times the file value. |
| Memory of the running game, `L_4_C9`, variable surfaces | Slot 0: flag 1065 (4 * 256 + 41), IDs 3 5 3 5 3 5 3 5, result 3. The pool is water. |
| Memory of the running game, height of the floor under the player | Line test of the level BSP: 4 units below the origin of the player in both levels; floor type 0 in both |
| Box of the mesh `bbcShape` | -50 to 50 on each axis in 131 of 152 models |
| Box of the mesh below `csph_1` | -100 to 100 in Y in 48 of 50 |
| Helper nodes of the different EDF files with a model | `Sphere`: `csph_1` in 101 of 103. `Box`: `bbc` in 71 of 86. `Pill`: `bbc` in 298 of 306. `Mesh`: `cmesh_1` in 70 of 75. `Cylinder`: `bbc` in 15 of 23. |

## Sound

Checks on each different sound file one time (3490 VAG and 33 ILV files):

| Check | Result |
|---|---|
| `size` + 0x30 = file size; `zero` at 0x14 is 0; the first block is 0 | 3490 of 3490 |
| Files with 0 in `magic`, `version` and `name` | 100; the other 3390 have `VAGp` and a name |
| All blocks up to the end block have a shift of 0 to 12 and a filter of 0 to 4 | 3523 of 3523 files |
| Flags of the last blocks | VAG: 1, 7 in 3073; 1, 0 in 373; 2, 3 (loop) in 44. ILV: 1, 7 in 32; 1, 0 in 1. |
| Loop start flag, compared with the third number after the rate in the sound list (rows of the level lists) | Flag and 1: 101 of 102 rows with 1 (not `mm01.vag`). Flag and 0: 3 rows, all `jurelectrictrigger.vag`. |
| Correlation of the two ILV channels in the first 2 MB | Chunks of 0x20000: 0.5 to 1.0. Sizes 0x800, 0x8000, 0x10000, 0x40000 and 0x80000: near 0. 0x20000 is the highest in 33 of 33. |
| Rate in the header = rate in the sound list | All rows, except `ccomple1.vag` (header 22050, list 11025) and `cannonshot.vag` (header 11025, list 22050) |

Addresses with no file name are in the executable. `IRX` addresses are relative to the start of `CW_OPT0.IRX`.

| Subject | Address |
|---|---|
| Sound list loader `ParseSoundListFile`; 512 rows of 0x58 bytes; version 4 rows | 0x00274FA0, 0x00275124, 0x00276730 |
| Columns 6 to 12 to flags and bytes; pitch from `rate`; stereo volumes | 0x00275A10, 0x00275BFC, 0x00275C68 |
| Later row with the same ID is deleted | 0x00275D48 |
| `priority` and `unknown_12`: bytes 0x94 and 0x95 of the row in memory. No sound function reads them. The table of priority sounds (0x70 of `PS2_JukeBox`) is only cleared. | 0x00275AB0, 0x00275AB8, 0x00279460 |
| `PreloadSound`: streamed, or offset from the SPI file | 0x0027E450 |
| `JukeBox_LoadAudioAssets`: names, magic, version, read of 0x4000 bytes | 0x00278E60 |
| Absent file: `GetSoundTreeItem` returns 0, `PlaySound` stops | 0x00276CFC, 0x00279D6C |
| Volume setting for `voice`, `music` and others; pitch sent to the driver | 0x0027A370, 0x0027A460 |
| `ParseDialogList`; order of the lists in `ProcessAudioInit` | 0x001DC5B0, 0x001E8084 |
| Language code from `sceScfGetLanguage`; from the language screen | 0x001A8860, 0x001DE300 |
| First handle of a stereo sound to the left only, second to the right only: `SpuBatchPlaySound` | IRX 0x5DC8 |
| First 0x20000 bytes to the first channel, next 0x20000 to the second: `CdDma` | IRX 0x1C6C, 0x1CCC |
| End block with and without `loop`: `IOPSoundManagement` | IRX 0x5338 |

| Check | Result |
|---|---|
| Lists that parse with all rows; flag combinations | 232 of 232, 7942 rows; the five in the table |
| SPI and SPU pairs; effects fill the SPU file with no space | 51, all with the name of the CNK; 51 of 51 |
| Effect in the SPU file = `blocks` of its VAG file | 1791 of 1791. Two more effects of `BOSS` have no VAG file. |
| Every ID of the sound list is in the SPI file | 51 of 51 |
| Level sound with `stream` 0 in a CNK with no SPI file | 0 |
| Listed files that are not in the CNK TOC (by hash) | `uk` 884, `it` 59, `sp` 58, `du` 27, `fr` 18, `ge` 17, `us` 16; `BOSS`: `sparx_laugh alt.vag`, `sparx_taunt alt.vag` |
| Dialog file name = `d<code><id>.vag` | 6111 of 6111 |
| IDs that occur again in a list | 77 rows, all equal to the first |

Use of sound IDs:

| Subject | Address |
|---|---|
| `CSpyroWorld::PlaySound` (no position, position, node); `Audio_PlayPositionalSound`, `Audio_PlayFadeableSound` | 0x001E9C70, 0x001E9CF0, 0x001E9D70, 0x00277280, 0x00277310 |
| AGR callback: time test, `SOUND`, lists; parser of `FRAME` (second number is not stored) | 0x00263EA8, 0x00263FB0, 0x00264008, 0x00265544 |
| `OnDie`: parser, container, inventory item | 0x0029CAA0, 0x001F9C74, 0x001B8354 |
| Pieces: create 0, bounce 2, die 3 | 0x00224DC8, 0x00224940, 0x00225050 |
| Projectile: launch, contact. Weapon: fire | 0x001C6888, 0x001C5AC0, 0x0024BFC4 |
| Speedway enemy and racer | 0x0020FCF4, 0x00210E50 |
| Sound trigger: update, end of the sound | 0x001CC980, 0x001CCB00 |
| `GetSoundID` (string to voice), its call in `RunScript`, play in `Spyro_Conversation::Say` | 0x001B2DE0, 0x001FA9AC, 0x00204AE0 |
| Music, ID 1: `PlayMusic` | 0x001E99F0 |
| Voice option: bit 0 at 0x5380 of the saved game. Test in `Say`, start value, menu item with string 112 ("Voice") | 0x00204AE8, 0x00198A74, 0x002CD004 |
| ID 599: `Spyro_SpeedwayArbitrator::StartGame` sets 10.0, `Update` plays the sound and subtracts 1.0 | 0x00217A5C, 0x00218530 |

| Check | Result |
|---|---|
| Callers of the play functions, and functions that read the sound system pointer | All are in the tables of the page or play a constant ID, except calls that only change or stop sounds |
| Sound ID in the string files | String ID + 10000 in 40512 rows, 0 in 26368, no other values |
| Voices of the `us` dialog lists that have a string; that a script of the CNK uses | 873 of 873; 441 of 873 |
| IDs in files, not 0 (one count for each file and ID) | 1420 in the sound list of the CNK, 358 only in the list of another CNK, 54 in no list |
| Listed sounds with no known user | 390 of 1831. All `ClipEffectDef` sound numbers are 0. |

Music:

| Subject | Address |
|---|---|
| `Execute`: wait counter, start of the music. First value 30 in `Begin` | 0x001E76BC, 0x001E604C |
| `MusicNotify`: the track ended, counter = 10 | 0x001E6110 |
| Pause counter: `PauseSound`, `UnpauseSound` | 0x001E9E00, 0x001E9E50 |
| `InCinematics`: parser, wait for the stream | 0x001DC370, 0x001E7070 |
| Counter of this wait: the game adds the frame time and rounds down to a whole number in each update. The frame time is at most 1/15 s, so the counter stays at 0. | 0x001E70B8, 0x001E725C |
| `ParseMusic` of the configuration file: skips the section | 0x001ADDD0 |

| Check | Result |
|---|---|
| Rows with `music` 1 | 38, all ILV, ID 1, `stream` 1, `loop` 0 |
| Rows with `loop` 1 | 102, all with `stream` 0 |
| CNKs with no ID 1 | `GAMEOVER`, `LANG_SEL`, `LOGO` and the 11 `T_S_*` |
| Silence at the end of the ILV tracks | 1.8 s or more in 32 of 33; `cccplatform.ilv` has none |
| `Duration` against the length of the track, 5 cutscenes | 4 to 7 s shorter. `CREDITS2`: 250 s against 186 s, so the music repeats. |

Volume:

| Subject | Address |
|---|---|
| Product of the factors at the start of a sound; full volume 0x3FFF | 0x0027A358, 0x0027B0A8 |
| Distance, limit 5600, left and right | 0x00274C00 |
| Listener: node of the camera, set in `CSpyroWorld::Begin`. `SetPlayerCamera` stores the camera. | 0x001E5F1C, 0x00222230 |
| Sound triggers use the same node | 0x001E5DB0, 0x001CC98C |
| `voice` flag: factor 1 − 0.25 × voice setting, which is always 1 | 0x00278D20 |
| Volume settings divided by 5; default 5 | 0x001E8020, 0x00198A7C |
| Kinds of volume control: table from message type to function. All calls for a sound at a position use type 1, which only sets the volume. | 0x002E1570, 0x002E1450, 0x0027B3B0 |
| `PlaySound` with a position: does not use the position, type 0 | 0x001E9CF0 |
| Reverb: driver command 0x8370 selects it (address in the IOP module). No call in the executable sends this number. | 0x00004B40 |

Rows with the `voice` flag: 2, both ID 204 (`luau05.vag`) in `THE_HUB` and `L_3_LI`.

Values in two saved states of the running game (levels `L_1_DD` and `L_4_C9`):

| Check | Calculated | In the state |
|---|---|---|
| Volume of the music voices, list volume 0.7 and 0.6 | 11468, 9829 | 11468, 9829; left voice only left, right voice only right |
| Volume of a loop without a position, list volume 0.13 | 2129 | 2129 left and right |
| Pitch for 44100 Hz and 11025 Hz | 3763, 940 | 3763, 940 |
| Distance from the camera to the sound of a trigger, from the two positions | 9518 | 9518 in the sound table |
| Volume of this sound: `ActivationDistance` 10000, limit 5600 | 0 | 0, and the voice plays |
| Master volume; effect (reverb) volume of the two cores | 16383; 0 | 16383; 0 |

Voices that no script plays (`us`):

| Check | Result |
|---|---|
| Callers of `GetSoundID` and `Spyro_Conversation::Say` | 3 calls each, all in `RunScript`, with the string ID of the script |
| Different voices in the dialog lists; in a script of a CNK | 632; 393 |
| In no script | 239, of which 89 are "You caught" lines. 3 of them are in comments of scripts. |
| Scripts that no other file of their CNK names | 0 of 233 |
