# Appendix B: run-time structures

These structures exist only in memory. Only the known fields are in the tables. Addresses are in the `SLUS_203.15`
executable. See [Appendix C](C-evidence.md) for the code that uses them.

## CPSX2IOPChunkSystem

The object of the CNK file system.

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x94 | u32 | | CNK header 0x00 |
| 0x98 | u16 | | CNK header 0x04 |
| 0x9A | u16 | | CNK header 0x06 |
| 0x9C | u32 | | CNK header 0x08 |
| 0xA0 | u32 | count | CNK header 0x0C |
| 0xA4 | ptr | toc | Array of TOC records |

### TOC record

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x00 | u32 | id | Entry 0x00 |
| 0x04 | u32 | offset | Entry 0x04 |
| 0x08 | u32 | size | Entry 0x08 |
| 0x0C | u16 | | Entry 0x0C |

## c6Graph

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x0C | u32 | id | The file id of the MRB file. The key of the MSH file. |
| 0x1CC | handle | mesh | The MSH file. The game gives it to each node of the graph. |

## c6HierarchyBase

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0xBC | u32 | RenderMask | `RenderMask` of the node |

## c6Texture

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x44 | f32 | AnimationCycleRate | `AnimationCycleRate` |
| 0x4C | s32 | NumberAnimationPixelMaps | `NumberAnimationPixelMaps` |

## c6PS2Renderer

| Offset | Type | Name | Set from |
|---|---|---|---|
| 0x1140 | u64[] | | GS ALPHA value for each blend operation. `_InitializeTables` fills it. |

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
| 0x03B | Fog parameters: (0xFF0, 255 − `saturationDistance`, far × k, k), with k = 255 / (far − near) |

## `Spyro_AI`

Only the known fields are in this table.

| Offset | Type | Name | File data |
|---|---|---|---|
| 0x2B4 | u32 | Vulnerabilities of the current state | `Vulnerabilities_Control` |
| 0x3BC | u8 | First state | `Startup_State` |
| 0x3BD | u8 | Start health | `Startup_Health` |
| 0x3BE | u8 | Health | |
| 0x3C0 | u32 | Pointer to the current state | |
| 0x3C4 | u32 | Attack flags of the last hit | |
| 0x3F0 | u32 | Pointer to the array of state pointers | |
| 0x3F4 | s32 | Number of states | |
| 0x400 | s32 | Index of the current state | |
| 0x404 | s32 | Index of the next state | |
| 0x408 | u32 | Events: 1 damaged, 2 killed, 4 player damaged, 8 player killed, 0x10 distance limit | |
| 0x428 | u32 | Flags: 1 active, 4 state machine runs, 0x400 end of a cycle | |
| 0x444 | u32 | Pointer to the target | `Target_Control`, `Find_And_Go` |

A state object has a pointer to its definition at 0x00, the time (f32) at 0x04 and the number of cycles (u8) at 0x08.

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
| 0x002F4FF0 | | Jump table of `SpyroNodeLoader::LoadCustomNode`, indexed by `Data[0]` |
