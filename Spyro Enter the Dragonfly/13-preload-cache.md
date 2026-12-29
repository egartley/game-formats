# Preload cache

A CNK contains two caches of files that the game keeps in memory: one for geometry and one for external animations.
Each cache is a pair of members. The handle table (HDL) lists the files. The sector file (SEC) is a memory image with
copies of the files that are loaded at the start.

- **Location:** members of the [CNK](10-cnk.md). The names come from the name of the CNK, for example `l_2_cc_msh.hdl`:

| Name | Contents |
|---|---|
| `<cnk>_msh.hdl`, `<cnk>_msh.sec` | [MSH files](41-msh.md) |
| `<cnk>_ani.hdl`, `<cnk>_ani.sec` | [ANI files](50-animation.md#external-animation) |

## Layout

### HDL file

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | Number of entries |
| 0x04 | Entry[count] | entries | The files that the cache knows |
| | u8[] | sector_map | One byte for each sector of the cache: 1 if a loaded file uses the sector, else 0. The map goes to the end of the file: 2792 bytes for geometry, 512 for animations. |

### Entry (100 bytes)

The first 0x60 bytes are a structure of the running game, saved as it is in memory.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | status | 1 if the file is loaded, −1 if it is not |
| 0x04 | u8[60] | zero | 0 |
| 0x40 | u32 | offset | Start of the file in the SEC file, or 0 if the file is not loaded |
| 0x44 | u32 | key | The value that makes the file name. See Rules. |
| 0x48 | u32 | flags | See Flags |
| 0x4C | f32 | last_used | Time of the last use, in seconds. The game first removes the file with the oldest time to get space. |
| 0x50 | u16 | sector | First sector: `offset / 2048` |
| 0x52 | u16 | sector_count | Number of sectors: `size / 2048`, rounded down, plus 1. 0 if the file is not loaded. |
| 0x54 | u8[12] | zero | 0 |
| 0x60 | u32 | loaded | 1 if the SEC file contains the file, else 0. Agrees with `status` in all entries. |

### SEC file

The sectors of the cache, 2048 bytes each. The file stops after the last byte of the last loaded file. It has size 0 if
no file is loaded.

## Values

### Flags

| Flag | Description |
|---|---|
| 1, 2 | Set in all entries. Meaning not known. |
| 4 | The game does not remove the file from the cache to get space. Only some loaded animations have this flag. |

## Rules

- `key` is the CNK id of the MRB file for geometry, and the animation key for animations. The member of the CNK is
  `hash("%08x.msh" % key)` or `hash("%08x.ani" % key)`. See [Derived file names](11-filename-hash.md#derived-file-names).
- A loaded file in the SEC file is an exact copy of the member of the CNK. A parser can ignore both files and read the
  members, with one exception: in the CNK files of transitions, cutscenes and screens, the geometry of
  `super_fire_breath.mrb` is only in the SEC file.
- An entry can name a file that the CNK does not contain. It is then not loaded, except for the case above.
- The tables do not list all MSH and ANI members of the CNK.
- When the game needs a file that is not loaded, it loads the member of the CNK into free sectors.

## Example

`l_2_cc_msh.hdl` in `L_2_CC.CNK`, the first loaded entry. Offsets are from the start of the file.

```
0324  01 00 00 00     status         1
0328  00 ...          zero
0364  00 00 00 00     offset         0
0368  57 57 c5 f7     key            F7C55757   super_fire_breath.mrb
036C  03 00 00 00     flags          3
0370  00 00 00 00     last_used      0.0
0374  00 00           sector         0
0376  07 00           sector_count   7
0378  00 ...          zero
0384  01 00 00 00     loaded         1
```

## Unknown

See [Appendix D](D-unknown.md#preload-cache).
