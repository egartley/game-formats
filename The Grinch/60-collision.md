# Collision

The collision mesh is separate from the visible geometry. An archive has at most one mesh, for all its world sections.
38 archives have a mesh. The three `LOADING` archives have none.
[Movement and collision](61-movement.md) describes how objects use it.

- **Location:** member 4. [Script](20-script.md) group 35, op 36 gives `u32 offset, u32 size`.
- **Coordinates:** world coordinates.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | node_count | 1 + 8 × number of inner nodes. Includes empty children. |
| 0x02 | u16 | polygon_count | |
| 0x04 | u32 | surfaces | Offset of the surfaces |
| 0x08 | u32 | surface_count | |
| 0x0C | u32 | vertices | Offset of the vertices |
| 0x10 | u32 | polygons | Offset of the polygons |
| 0x14 | s16[3] | corner | Minimum x, maximum y, minimum z of the root cube |
| 0x1A | u16 | zero | 0 |
| 0x1C | u32 | edge | Edge length of the root cube |
| 0x20 | Node[] | nodes | Octree. The first node is the root. |

The order in the file is header, nodes, polygons, vertices, surfaces.

### Node

An inner node has 20 bytes. A leaf has 6 + 2 × `count` bytes, rounded up to a word.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | parent | Node index. 0xFFFF = root. Not used. |
| 0x02 | u8 | type | 0 = leaf, 1 = inner node |
| 0x03 | u8 | unknown_03 | 0, except in 11 roots. Not used. |
| 0x04 | u16[8] | children | Inner node: node indexes, 0 = empty |
| 0x04 | u16 | count | Leaf: number of polygons |
| 0x06 | u16[count] | polygons | Leaf: polygon indexes |

| Index | Unit | Base |
|---|---|---|
| Node | word | 0x20 |
| Polygon | word | First polygon |

### Polygon (24 + 8 × `count` bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[3] | normal | 0x4000 = 1.0. A floor has a negative y. |
| 0x06 | s16 | surface | Surface number |
| 0x08 | s32 | distance | `normal · p + distance = 0` for a point p on the plane |
| 0x0C | s16[3] | center | Bounding sphere |
| 0x12 | s16 | radius | Bounding sphere |
| 0x14 | u16 | unknown_14 | Not used. Large in narrow polygons, see Rules. |
| 0x16 | u16 | count | Number of vertices, 3 to 12. The game uses bit 15 at run time. |
| 0x18 | Edge[count] | edges | |

### Edge (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[3] | normal | Points out of the polygon, in its plane. 0x4000 = 1.0. |
| 0x06 | s16 | vertex | Vertex number. The edge goes from this vertex to the next one. |

### Vertex (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[3] | position | x, y, z |
| 0x06 | s16 | zero | 0 |

### Surface (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | friction | 0x1000 = normal |
| 0x02 | u16 | unknown_02 | Not used. Same as `friction` in 398 of 404 surfaces. |
| 0x04 | u16 | id | Used by scripts. Not unique. |
| 0x06 | u16 | unknown_06 | Not used. Same as `id` in all surfaces. |
| 0x08 | u32 | flags | See Surface flags |

## Values

### Child number

The child number is the sum of these values:

| Value | Condition |
|---|---|
| 1 | x ≥ center x |
| 2 | z ≥ center z |
| 4 | y < center y |

### Surface flags

- **Movement:** effect on a moving object. The links go to the details.
- **Line query option:** a line query ignores the surface, unless the query has this option.
- **Count:** surfaces with the flag, without the 7 invalid surfaces (see Rules).

| Flag | Movement | Line query option | Count |
|---|---|---|---|
| 1 | [Ledge](61-movement.md#ledge). An object can hang on the edges. | | 29 |
| 2 | Solid for objects, not for the [camera](61-movement.md#camera). Used on thin things, such as lamp posts. | 100 | 68 |
| 4 | Not solid for objects. Scripts change this flag to open and close things. | 8 | 23 |
| 8 | Wall to [climb](61-movement.md#climb) | | 14 |
| 10 | Not solid. Only the line query of the [camera](61-movement.md#camera) finds it. | 2 | 20 |
| 20 | Not solid. Only the line query of the shadows finds it. | 4 | 0 |
| 40 | [Slide](61-movement.md#slide). Friction is always less than normal. | | 30 |
| 80 | [Shade](61-movement.md#shade) | | 6 |
| 100 | Not solid | 400 | 0 |
| 200 | Solid only while the object moves toward the polygon. It does not push out an object that is already in it. | | 7 |
| 1000 | Solid only for objects with object flag 10000000 | 10 | 40 |
| 2000 | Solid only for objects with object flag 20000000 | 20 | 17 |
| 4000 | Solid only for objects with object flag 40000000 | 40 | 4 |
| 8000 | Solid only for objects with object flag 80000000 | 80 | 12 |
| 10000 | Snow. Only scripts test it, for the sound and effect of footsteps. | | 30 |
| 20000 | Not used by the code or the scripts. On usual floors in `WDOPP01` and three `WL` levels. | | 11 |
| 80000 | Not used by the code or the scripts | | 4 |

## Rules

- The center of the root cube is (x + edge/2, y − edge/2, z + edge/2), where x, y, z is `corner`.
- One polygon can be in more than one leaf.
- [Movement and collision](61-movement.md#polygons) gives the limits of the normal y for a ground, a slope and a ceiling.
- `unknown_14` × the smallest width of the polygon is not more than about 0x8000 in 98 % of the polygons. The value is 0 in 18 % of them. It is probably a measure of precision from the build tool (guess).
- If one of the flags 1000 to 8000 is set, movement ignores flag 4.
- A line query needs only one of its options 10 to 80 to be equal to one of the surface flags 1000 to 8000.
- The players have object flag 10000000. To let a player through, scripts change surface flag 1000 to 8000.
- Objects collide with [simple shapes](61-movement.md#shapes), not with their models.
- The friction of a surface multiplies the friction of the object on it.
- Scripts can test the flags and id of a surface, and can change its flags and friction.
- Six archives contain the same 0xF8-byte dummy mesh: `CCEND2`, `CCEND3`, `CCINTRO2`, `CCINTRO3`, `CCINTRO4`, `CCWVPO`.
- The flags are 0x3E4CCCCD in the dummy mesh and in one surface of `WDCA01`. This is the 32-bit float 0.2, not a set of flags (guess).

## Example

`WVDT01`, member 4, collision mesh. Offsets are from the start of the mesh.

```
Header
00000  21 01                    node_count     289
00002  78 06                    polygon_count  1656
00004  84 9A 01 00              surfaces       0x19A84
00008  13 00 00 00              surface_count  19
0000C  9C 68 01 00              vertices       0x1689C
00010  4C 23 00 00              polygons       0x234C
00014  50 E2 B6 03 40 D4 00 00  corner         -7600, 950, -11200
0001C  00 7E 00 00              edge           32256

First polygon
0234C  EB 3F 00 00 C8 FC        normal         16363, 0, -824
02352  00 00                    surface        0
02354  E0 38 8E F8              distance       -124897056
02358  CB 1C D8 F5 B9 EB        center         7371, -2600, -5191
0235E  FD 0A                    radius         2813
02360  36 00                    unknown_14     54
02362  04 00                    count          4
02364  00 00 00 40 00 00 00 00  edge 0         normal 0, 16384, 0      vertex 0
0236C  C8 FC 00 00 15 C0 01 00  edge 1         normal -824, 0, -16363  vertex 1
02374  00 00 00 C0 00 00 02 00  edge 2         normal 0, -16384, 0     vertex 2
0237C  38 03 00 00 EB 3F 03 00  edge 3         normal 824, 0, 16363    vertex 3

First vertex
1689C  D8 1C C8 00 B2 EC 00 00  position       7384, 200, -4942

Second surface
19A90  00 10 00 10              friction       normal
19A94  4F 00 4F 00              id             0x4F
19A98  00 00 01 00              flags          10000, snow
```

## Unknown

See [Appendix D](D-unknown.md#collision).
