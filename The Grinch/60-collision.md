# Collision

The collision mesh is separate from the visible geometry. An archive has at most one mesh, for all its world sections.
All archives have a mesh, except the three `LOADING` archives.
[Movement and collision](61-movement.md) describes how objects use it.

- **Location:** member 4. [Script](20-script.md) group 35, op 36 gives `u32 offset, u32 size`.
- **Coordinates:** world coordinates.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | node_count | 1 + 8 × the number of inner nodes. Includes empty children. Not used. |
| 0x02 | u16 | polygon_count | Number of polygons. Not used. |
| 0x04 | u32 | surfaces | Offset of the surfaces |
| 0x08 | u32 | surface_count | Number of surfaces |
| 0x0C | u32 | vertices | Offset of the vertices |
| 0x10 | u32 | polygons | Offset of the polygons |
| 0x14 | s16[3] | corner | Minimum x, maximum y, minimum z of the root cube |
| 0x1A | u16 | zero | 0 in all files. Not used. |
| 0x1C | u32 | edge | Edge length of the root cube, in world units |
| 0x20 | Node[] | nodes | Octree. The first node is the root. |

The offsets are from the start of the mesh. The order in the file is header, nodes, polygons, vertices, surfaces.

### Node

An inner node has 20 bytes. A leaf has `6 + 2 × count` bytes, rounded up to a word.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | parent | Index of the parent node, 0xFFFF in the root. Not used. |
| 0x02 | u8 | type | 1 if the node is an inner node, 0 if it is a leaf |
| 0x03 | u8 | unknown_03 | 0, except in the root of some meshes. Not used. |
| 0x04 | u16[8] | children | Inner node: index of each child node, 0 if the child is empty. See Child number. |
| 0x04 | u16 | count | Leaf: number of polygons |
| 0x06 | u16[count] | polygons | Leaf: polygon indexes |

| Index | Unit | Base |
|---|---|---|
| Node | word | 0x20 |
| Polygon | word | First polygon |

### Polygon (24 + 8 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[3] | normal | Unit vector, 0x4000 = 1.0. A floor has a negative y. |
| 0x06 | s16 | surface | Number of the surface, from 0 |
| 0x08 | s32 | distance | `normal · p + distance = 0` for each point `p` on the plane |
| 0x0C | s16[3] | center | x, y, z of the center of the bounding sphere |
| 0x12 | s16 | radius | Radius of the bounding sphere |
| 0x14 | u16 | unknown_14 | Not used. Usually larger in narrower polygons, see Rules. |
| 0x16 | u16 | count | Number of edges, 3 to 12. At run time, the game sets bit 15 to mark a polygon that it already tested. |
| 0x18 | Edge[count] | edges | In order around the polygon |

### Edge (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[3] | normal | Unit vector in the plane of the polygon, 0x4000 = 1.0. Points out of the polygon. |
| 0x06 | s16 | vertex | Number of the first vertex of the edge, from 0. The edge ends at the first vertex of the next edge. |

### Vertex (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[3] | position | x, y, z |
| 0x06 | s16 | zero | 0 in all files |

### Surface (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | friction | Multiplies the friction of the state of an object, 0x1000 = 1.0. See [Friction](61-movement.md#friction). |
| 0x02 | u16 | unknown_02 | Not used. Same as `friction`, except in one surface of `CCWFCA`, `WDOPP01`, `WFCA01`, `WLCC01`, `WRSX01` and `WVCH01`. |
| 0x04 | u16 | id | Scripts use it to find a surface. Not unique. |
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
- A surface with `flags` 0 is solid for all objects.

| Flag | Movement | Line query option |
|---|---|---|
| 1 | [Ledge](61-movement.md#ledge). An object can hang on the edges. | |
| 2 | Solid for objects, not for the [camera](61-movement.md#camera). Used on thin things, such as lamp posts. | 100 |
| 4 | Not solid for objects. Scripts change this flag to open and close things. | 8 |
| 8 | Wall to [climb](61-movement.md#climb) | |
| 10 | Not solid. Only the line query of the [camera](61-movement.md#camera) finds it. | 2 |
| 20 | Not solid. Only the line query of the shadows finds it. No file uses it. | 4 |
| 40 | [Slide](61-movement.md#slide). Friction is always less than normal. | |
| 80 | [Shade](61-movement.md#shade) | |
| 100 | Not solid. No file uses it. | 400 |
| 200 | Solid only while the object moves toward the polygon. It does not push out an object that is already in it. | |
| 1000 | Solid only for objects with object flag 10000000 | 10 |
| 2000 | Solid only for objects with object flag 20000000 | 20 |
| 4000 | Solid only for objects with object flag 40000000 | 40 |
| 8000 | Solid only for objects with object flag 80000000 | 80 |
| 10000 | Snow. Only scripts test it, for the sound and effect of footsteps. | |
| 20000 | Not used by the code or the scripts. Mostly on normal floors, in `WDOPP01`, `WLCC01`, `WLMC01` and `WLSC01`. | |
| 80000 | Not used by the code or the scripts. On a slide in `WLMC01` and a wall in `WLSC01`. | |

## Rules

- The center of the root cube is `(x + edge / 2, y − edge / 2, z + edge / 2)`, where x, y, z is `corner`.
- One polygon can be in more than one leaf.
- [Movement and collision](61-movement.md#polygons) gives the limits of the normal y for a ground, a slope and a ceiling.
- `unknown_14 × width` is usually less than 33500, where `width` is the smallest width of the polygon. The value can be 0.
  It is probably a measure of precision from the build tool (guess).
- If one of the flags 1000 to 8000 is set, flag 4 has no effect on the movement of objects.
- A line query needs only one of its options 10 to 80 to be equal to one of the surface flags 1000 to 8000.
- The players have object flag 10000000. To let a player through, scripts change surface flag 1000 to 8000.
- Objects collide with [simple shapes](61-movement.md#shapes), not with their models.
- Scripts can test the flags and id of a surface, and can change its flags and friction.
- These archives contain the same dummy mesh of 0xF8 bytes: `CCEND2`, `CCEND3`, `CCINTRO2`, `CCINTRO3`, `CCINTRO4`, `CCWVPO`.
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
