# Appendix B: run-time structures

These structures exist only in memory. Only the known fields are in the tables. Addresses are in the `SLUS_203.15`
executable. See [Appendix C](C-evidence.md) for the code that uses them.

## CPSX2IOPChunkSystem

The object of the CNK file system.

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x94 | u32 | unknown_00 | `unknown_00` of the CNK |
| 0x98 | u16 | unknown_04 | `unknown_04` of the CNK |
| 0x9A | u16 | unknown_06 | `unknown_06` of the CNK |
| 0x9C | u32 | unknown_08 | `unknown_08` of the CNK |
| 0xA0 | u32 | count | `count` of the CNK |
| 0xA4 | ptr | toc | Array of TOC records |

### TOC record

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x00 | u32 | id | `id` of the entry |
| 0x04 | u32 | offset | `offset` of the entry |
| 0x08 | u32 | size | `size` of the entry |
| 0x0C | u16 | unknown_0C | `unknown_0C` of the entry |
| 0x0E | u16 | zero | `zero` of the entry |

## c6Graph

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x0C | u32 | id | The file id of the MRB file. The key of the MSH file. |
| 0x1CC | handle | mesh | The MSH file. The game gives it to each node of the graph. |

## c6HierarchyBase

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0xBC | u16 | RenderMask | `RenderMask` of the node. In meshes, the [shaders](47-shaders.md#render-mask-of-a-mesh) can change it. |

## c6Texture

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x44 | f32 | AnimationCycleRate | `AnimationCycleRate` |
| 0x4C | s32 | NumberAnimationPixelMaps | `NumberAnimationPixelMaps` |

## c6PS2Renderer

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x1140 | u64[] | alpha_values | GS ALPHA value for each blend operation. `_InitializeTables` fills it. |

### Pass register block

The block of GS registers for one pass of a shader. Only the texture registers, ALPHA and FRAME are in it. The
alpha test and the depth test are global states of the renderer.

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x70 | u64 | ALPHA | `BlendOperation` of the pass |
| 0x80 | u64 | FRAME | `PixelWriteMask` of the pass (guess) |

## VU1 memory

| VU address | Contents |
|---|---|
| 0x2B8 | Matrix list of a skinned mesh: 4 rows for each slot. Slot 0 is the identity. |
| 0x2B8 | Blend meshes: the current blend target, 32 position and 32 normal differences |
| 0x2F8 | Blend meshes: number of targets − 1, then one weight for each target |
| 0x3B8 | Matrix addresses of the 32 vertices |
| 0x3D8 | Weights of the 32 vertices |
| 0x03B | Fog parameters, four numbers: `0xFF0`, `255 − saturationDistance`, `far × k` and `k`. Here `k = 255 / (far − near)`. |

## Spyro_AI

| Offset | Type | Contents | File data |
|---|---|---|---|
| 0x2B4 | u32 | Vulnerabilities of the current state | `Vulnerabilities_Control` |
| 0x3BC | u8 | First state | `Startup_State` |
| 0x3BD | u8 | Start health | `Startup_Health` |
| 0x3BE | u8 | Health | None |
| 0x3C0 | u32 | Pointer to the current state | None |
| 0x3C4 | u32 | Attack flags of the last hit | None |
| 0x3F0 | u32 | Pointer to the array of state pointers | None |
| 0x3F4 | s32 | Number of states | None |
| 0x400 | s32 | Index of the current state | None |
| 0x404 | s32 | Index of the next state | None |
| 0x408 | u32 | Events. See [Events](#events). | None |
| 0x428 | u32 | Flags. See [Flags](#flags). | None |
| 0x444 | u32 | Pointer to the target | `Target_Control`, `Find_And_Go` |

### Events

| Flag | Description |
|---|---|
| 1 | The entity is damaged |
| 2 | The entity is killed |
| 4 | The player is damaged |
| 8 | The player is killed |
| 10 | The entity is at the distance limit |

### Flags

| Flag | Description |
|---|---|
| 1 | The entity is active |
| 4 | The state machine runs |
| 400 | A cycle of the state is at its end |

### State object

| Offset | Type | Contents | File data |
|---|---|---|---|
| 0x00 | u32 | Pointer to the definition of the state | An [AI state](30-ai-states.md) of the EDF file |
| 0x04 | f32 | Time in the state | None |
| 0x08 | u8 | Number of cycles | None |

## Global addresses

| Address | Name | Contents |
|---|---|---|
| 0x002E0BD0 | `szCoagFileName` | `"pxtcoag.zzz"` |
| 0x002E0BE0 | `szCoagTocFileName` | `"pxttoccoag.zzz"` |
| 0x002E0EB0 | `s_agrCoagFileName` | `"agrcoag.zzz"` |
| 0x002E0EC0 | `s_agrCoagTocFileName` | `"agrtoccoag.zzz"` |
| 0x002E1DC8 | `edfCoagFileName` | `"edfcoag.zzz"` |
| 0x002E1DD8 | `edfCoagTocFileName` | `"edftoccoag.zzz"` |
| 0x0032537C | `__pCoagTOCMemory` | The texture bundle TOC in memory |
| 0x003254F8 | `s_pCoagAGR_TOC` | The AGR bundle TOC in memory |
| 0x003256B8 | `s_pCoagEDF_TOC` | The EDF bundle TOC in memory |
| 0x0034A130 | `g_szGlobalTexturePath` | The folder of the texture bundle |
| 0x002F4FF0 | None | Jump table of `SpyroNodeLoader::LoadCustomNode`, indexed by `Data[0]` |
