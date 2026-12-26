# Filename hash

The game identifies files and classes by a 32-bit hash of their name. The hash is MD4, folded to 32 bits. This page
also gives the names that the game makes from other values, so that a reader can find these files.

## Rules

### Hash

1. Get the bytes of the name. For a file name, lowercase it first. Do not lowercase a class name.
2. Calculate the MD4 digest of the bytes (RFC 1320). The result is 16 bytes.
3. Read the digest as four `u32` words, little-endian.
4. The hash is the XOR of the four words.

The CNK file system lowercases each file name before it hashes it. The class type ids in a graph are the hashes of
the class names as written, for example `c6PS2Mesh`.

### Derived file names

Some names are not stored in the data. The game makes them with `sprintf`, then hashes them as file names.

| File | Name | Source of the value |
|---|---|---|
| MSH file of a graph | `"%08X.msh"` of the graph's file id | The id of the MRB file in the CNK TOC |
| PXT file of a texture | The `name` of a PixelMap, for example `56321AF4.PXT` | [Texture node](45-texture-node.md) |
| Included graph | The `Filename` of a `c6GraphLoader` | [Level assembly](23-level-assembly.md) |
| World definition | `"%s.txt"` of the CNK name | [World definition](14-world-definition.md) |
| Preload cache | `"%s_msh.hdl"`, `"%s_msh.sec"`, `"%s_ani.hdl"`, `"%s_ani.sec"` of the CNK name | [Preload cache](13-preload-cache.md) |
| Sound index and data | `"%s.spi"`, `"%s.spu"` of the CNK name | [Sound files](70-sound.md) |
| External animation | `"%08X.ani"` of an animation key | [Animation](50-animation.md#external-animation) |

The hash of a file name does not depend on case, because the name is lowercased. Thus `"%08X.msh"` and `"%08x.msh"`
give the same id.

## Example

| Name | MD4 digest words | Hash |
|---|---|---|
| `logos.mrb` | `D526DBF0 BBFEE51E 343D5E1F 33EA3417` | `690F54E6` |
| `690f54e6.msh` | `90C48B79 4486DD13 98A3F130 3FF68F6D` | `73172837` |
| `56321af4.pxt` | `15E9CFEA F47150BD 7BACB1EA C20C7C43` | `583852FE` |
| `c6PS2Mesh` | `250B4AF1 D656A640 53A8C046 0296B548` | `A26399BF` |

`logos.mrb` is in `LOGO.CNK` with id `690F54E6`. Its MSH file is in the same CNK with id `73172837`.
