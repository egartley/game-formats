# CNK archive

A CNK file is an archive. It has a header, a table of contents (TOC), and the data of its members. Each CNK file contains
all the files of one level, minigame, transition, cutscene or screen.

| Subpage | Subject |
|---|---|
| [Filename hash](11-filename-hash.md) | The hash that makes file ids and type ids, and the names that the game derives |
| [Bundles](12-bundles.md) | The four bundle members of each CNK: textures, scene graphs, AGR and EDF files |
| [Preload cache](13-preload-cache.md) | The HDL and SEC files: copies of geometry and animations that are loaded at the start |
| [World definition](14-world-definition.md) | The text file that sets up the level |

- **Location:** `SPYRODAT/CHUNKS/`, `SPYRODAT/CHUNKS2/` and `SPYRODAT/CHUNKS3/`. [Appendix A](A-archives.md) lists them.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | unknown_00 | 1 in all files. Not used. |
| 0x04 | u16 | unknown_04 | 1 in all files. Not used. |
| 0x06 | u16 | unknown_06 | 0 in all files. Not used. |
| 0x08 | u32 | unknown_08 | 0 in all files. Not used. |
| 0x0C | u32 | count | Number of TOC entries |
| 0x10 | Entry[count] | toc | The TOC, sorted by `id` |

### Entry (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | File id: the hash of the lowercase file name |
| 0x04 | u32 | offset | Start of the member, from the start of the CNK |
| 0x08 | u32 | size | Size of the member in bytes |
| 0x0C | u16 | unknown_0C | 2 in all entries. Not used. |
| 0x0E | u16 | zero | 0 |

## Rules

- To find a member, lowercase its name, calculate its hash, and search the TOC for that id. The hash is in
  [Filename hash](11-filename-hash.md).
- The TOC is sorted by `id`, in increasing order.
- The data of a member starts at a multiple of 0x800 (2048) bytes. This is true for all members with a size that is not 0.
- The data of the members is not in TOC order.
- An entry can have a size of 0. Some of these are names that the game can ask for, such as the MSH file of a graph
  with no meshes.
- Each CNK contains its own copy of each file that it uses. A level does not read files from other CNK files.
- Textures are never TOC entries of their own. They are only in the texture bundle. See [Bundles](12-bundles.md).

## Values

### Member types

Only the types that this reference describes are in this table. The type is the extension of the file name.

| Extension | Contents | Page |
|---|---|---|
| `.mrb` | Scene graph | [Scene graph](20-scene-graph.md) |
| `.msh` | Geometry of one scene graph | [MSH geometry](41-msh.md) |
| `.pxt` | Texture, in the texture bundle only | [Textures](44-textures.md) |
| `.pxh` | Header of a texture | [Texture node](45-texture-node.md#pxh-file-128-bytes) |
| `.ani` | External animation data of a clip | [Animation](50-animation.md#external-animation) |
| `.hdl`, `.sec` | Preload cache | [Preload cache](13-preload-cache.md) |
| `.txt` | World definition (`<cnk>.txt`), sound and dialog lists, strings, packing lists | [World definition](14-world-definition.md), [Sound lists](71-sound-lists.md) |
| `.vag`, `.ilv`, `.spi`, `.spu` | Sound | [Sound files](70-sound.md) |
| `.zzz` | Bundle or bundle TOC | [Bundles](12-bundles.md) |
| `.edf` | Entity definition text, in the EDF bundle only | [EDF files](26-edf.md) |
| `.agr` | Animation names of a model, in the AGR bundle only | [AGR files](27-agr.md) |
| `.scr` | Conversation script | [Conversation scripts](31-conversation-scripts.md) |

### Packing lists

Each CNK has one or two text members that list files by name, one for each line. The files are in the same
CNK, except `ammo.wdf`. The names of these members are not known. The game does not read them. The lists tell the build tool which common files to add
to a CNK (guess).

| File id | CNK files | Contents |
|---|---|---|
| `799DEFF0` | Levels, minigames, demos | Blocks from `SPYROCFG.CFG`: `WorldText`, `UserList`, `Ammunitions`, `Weapons`, `StringDB` |
| `A426D8DF` | Levels, demos | `Inventory` lines with EDF files, then common MRB files |
| `5D12D260` | Minigames | Common MRB files |
| `17674F03` | Transitions | Gem models and the font |
| `1D7A10E7` | Cutscenes, loading screens `T_S_*`, `LOGO`, `GAMEOVER` | The font |
| `94D6779C` | `TITLE`, `LANG_SEL` | The font, `hud.mrb` and the button pictures |

## Example

`LOGO.CNK`, the header and the first three entries. Offsets are from the start of the file.

```
00  01 00 00 00              unknown_00   1
04  01 00                    unknown_04   1
06  00 00                    unknown_06   0
08  00 00 00 00              unknown_08   0
0C  1d 00 00 00              count        29
10  b8 c9 33 05              id           0533C9B8   agrcoag.zzz
14  00 08 00 00              offset       0x800
18  00 00 00 00              size         0
1C  02 00                    unknown_0C   2
1E  00 00                    zero         0
20  e6 e5 61 13              id           1361E5E6
24  00 28 00 00              offset       0x2800
28  68 02 00 00              size         0x268
2C  02 00 00 00              unknown_0C, zero
30  23 6c 86 19              id           19866C23   stringsdu.txt
34  00 98 11 00              offset       0x119800
38  b8 6a 01 00              size         0x16AB8
3C  02 00 00 00              unknown_0C, zero
```

## Unknown

See [Appendix D](D-unknown.md#cnk-archive).
