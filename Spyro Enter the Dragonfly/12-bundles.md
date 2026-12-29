# Bundles

A bundle is a CNK member that contains many files back to back. A second member, the bundle TOC, lists them. Each
CNK has four bundles and four bundle TOCs. See [CNK archive](10-cnk.md) for the CNK TOC.

## Layout

### Bundle members

All CNK files have these eight members.

| TOC id | Name | Contents |
|---|---|---|
| `46717102` | `pxttoccoag.zzz` | TOC of the texture bundle |
| `7AFC88B1` | `pxtcoag.zzz` | Texture bundle: all PXT files. See [Textures](44-textures.md). |
| `41D78ED5` | `mrbtoccoag.zzz` | TOC of the scene graph bundle |
| `50CF3091` | `mrbcoag.zzz` | Scene graph bundle: all MRB files |
| `4ED4FFA9` | `agrtoccoag.zzz` | TOC of the AGR bundle |
| `0533C9B8` | `agrcoag.zzz` | AGR bundle: `.agr` text files. See [AGR files](27-agr.md). |
| `E8ED9FD6` | `edftoccoag.zzz` | TOC of the EDF bundle |
| `982F4DC8` | `edfcoag.zzz` | EDF bundle: `.edf` text files. See [EDF files](26-edf.md). |

### Bundle TOC

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[12] | zero | 0 |
| 0x0C | u32 | count | Number of entries |
| 0x10 | Entry[count] | entries | The files of the bundle, sorted by `id`. Same layout as a [CNK entry](10-cnk.md#entry-16-bytes) |
| | u8[16] | zero | Texture bundle TOC only: 16 bytes of 0 |

The `offset` of an entry is not relative to the bundle. See Rules.

## Rules

- The `offset` of an entry is relative to the start of the bundle TOC, as if the bundle came directly after the TOC.
  Calculate the position in the CNK with `position = bundle.offset + entry.offset − toc.size`. Here `bundle.offset`
  is the CNK offset of the bundle, and `toc.size` is the CNK size of the TOC member.
- In all CNK files, the bundle comes before its TOC in the file. Do not assume an order. Use the formula.
- The files in the bundle are not in the order of the entries.
- The `id` of an entry is the hash of the lowercase file name, as in the CNK TOC.
- In the texture bundle, each PXT file is followed by 16 bytes of 0. The entry `size` does not include them. The
  other three bundles have no gaps: the files fill the bundle exactly.
- An empty bundle has a TOC with `count` 0 (16 bytes) and a bundle of size 0. Only level, minigame and demo CNK files have
  AGR and EDF files. All CNK files have at least one PXT and one MRB file.
- Each file in the scene graph bundle is also a member of the CNK, with the same id. The two copies are identical in
  all CNK files. The game reads the members, and does not read the scene graph bundle or its TOC.

## Example

`LOGO.CNK`. The scene graph TOC `mrbtoccoag.zzz` is at CNK offset 0xD000, size 0x40. The bundle `mrbcoag.zzz` is at
CNK offset 0x9800. Offsets are from the start of the TOC.

```
00  00 00 00 00 00 00 00 00 00 00 00 00   zero
0C  03 00 00 00                           count     3
10  98 0c 70 41                           id        41700C98   test_lights.mrb
14  ca 1a 00 00                           offset    0x1ACA
18  fa 07 00 00                           size      0x7FA
1C  02 00 00 00                           unknown_0C, zero
20  e6 54 0f 69                           id        690F54E6   logos.mrb
24  40 00 00 00                           offset    0x40
28  8a 1a 00 00                           size      0x1A8A
2C  02 00 00 00                           unknown_0C, zero
30  48 d2 7d c0                           id        C07DD248   textbox.mrb
34  c4 22 00 00                           offset    0x22C4
38  70 0f 00 00                           size      0xF70
3C  02 00 00 00                           unknown_0C, zero
```

`logos.mrb` starts at CNK position 0x9800 + 0x40 − 0x40 = 0x9800, which is the start of the bundle. The three files
fill the bundle: 0x1A8A + 0x7FA + 0xF70 = 0x31F4, the size of `mrbcoag.zzz`.

## Unknown

See [Appendix D](D-unknown.md#bundles).
