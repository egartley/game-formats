# Collision

Two classes hold collision geometry: `c6CollisionMesh` (a triangle list) and `c6CollisionBSP` (a BSP tree of
polygons). See [Scene graph](20-scene-graph.md) and [Base classes](21-base-classes.md).

| Subpage | Subject |
|---|---|
| [Entity collision](61-entity-collision.md) | Shapes of entities: spheres, boxes, capsules and meshes |

In each table, offsets are from the end of the `c6HierarchyBase` fields.

## Layout

### c6CollisionMesh (c6HierarchyBase)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | bool | Active | True in all files. The game does not read it. |
| 0x01 | s32 | NumberVertices | Number of vertices |
| 0x05 | s32 | NumberFaces | Number of triangles |
| 0x09 | vec3[NumberVertices] | VertexArray | The vertices |
| | vec3[NumberFaces] | NormalArray | One normal for each triangle. The line test uses it. |
| | u16[NumberFaces × 3] | VertexIndexArray | Three vertex indexes for each triangle |

### c6CollisionBSP (c6HierarchyBase)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | bool | Active | True in all files. The game does not read it. |
| 0x01 | BspNode | Root | The first node of the tree |

### BspNode

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | Type | See [Node types](#node-types) |
| 0x04 | Plane, Polygon or PolygonArray | content | The structure that `Type` gives |

### Plane

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | vec3 | PlaneNormal | Normal of the plane |
| 0x0C | f32 | PlaneConstant | Distance term. See [Rules](#rules). |
| 0x10 | Child[] | children | The child nodes. See [Rules](#rules). |

### Polygon

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | ID | Surface. See [Polygon ID](#polygon-id). |
| 0x04 | u32 | count | Number of vertices |
| 0x08 | vec3[count] | Vertices | The vertices |

### PolygonArray

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | Number of polygons |
| 0x04 | Polygon[count] | polygons | The polygons, without space between them |

### Child

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | Direction | See [Directions](#directions) |
| 0x04 | BspNode | node | Only if `Direction` is not 3 |

## Values

### Node types

| Value | Content |
|---|---|
| 0 | Plane |
| 1 | Polygon |
| 2 | PolygonArray |

### Directions

| Value | Child contains |
|---|---|
| 0 | Polygons in front of the plane (side ≥ 0) |
| 1 | Polygons behind the plane (side ≤ 0) |
| 2 | Polygons that the game always tests, on any side of the plane |
| 3 | No child: the end of the list |

## Rules

- A plane node is followed by a list of children. Each child starts with a `Direction`. The list ends with
  `Direction` 3.
- The side of a point `v` is the sign of `PlaneNormal · v + PlaneConstant`.
- Vertices are in the space of the node. The parent transforms of all BSPs are the identity, so a BSP is in level space. Most
  collision meshes have a parent transform that is not the identity.
- Polygons have 3 to 8 vertices, most have 3 or 4. The vertices are counterclockwise when seen from the front, so the normal
  of a floor points up. Polygons with 4 or more vertices are not always flat: see [Collision tests](#collision-tests).
- `Visible` is 0 on all collision meshes and 1 on all BSPs.

## Collision tests

The game has two tests: a line from a point `A` to a point `B`, and a sphere. The player finds the floor with lines and walls with
spheres. Before a test, the game moves the line or the center of the sphere into the space of the node, with the inverse of its world
matrix. It does not scale the radius.

### Polygon plane

The game computes the plane of a BSP polygon from its first three vertices:

```
N = normalize((v1 − v0) × (v2 − v0))
distance(p) = N · (p − v0)
```

It ignores the other vertices. Some polygons have another vertex far from this plane. There the collision surface is not the
surface between the vertices.

### Point in a polygon

A point `p` of the plane is in the polygon if this is true for each edge from `a` to `b`:

```
((b − a) × (p − a)) · N ≥ −0.001
```

### BSP tree

| Test | Visit child 0 | Visit child 1 | Visit child 2 |
|---|---|---|---|
| Line | `A` or `B` has side ≥ 0 | `A` or `B` has side ≤ 0 | Always |
| Sphere with radius `r` | Side of the center > −`r` | Side of the center < `r` | Always |

The result is the hit with the smallest fraction. In a polygon array, the game stops at the first polygon that is nearer than the best
hit so far.

### Line and BSP polygon

1. `a = distance(A)`, `b = distance(B)`. There is a hit only if `a × b < 0`. The test is two-sided.
2. The fraction is `t = a / (a − b)`. A hit with `t ≤ 0.01` does not count.
3. The point `A + t × (B − A)` must be in the polygon.

### Sphere and BSP polygon

1. `d = distance(center)`. There is a hit only if `|d| ≤ r`. The test is two-sided.
2. If the point `center − d × N` is in the polygon, it is the contact point. The fraction is `|d| / r`.
3. If not, the contact point is the nearest point on the edges. The fraction is its distance divided by `r`, and must be less than 1.
4. A hit with a fraction ≤ 0.001 does not count.

A flag limits the sphere test to walls: polygons with a `N.y` greater than 0.6 or less than −0.6 do not count.

### Collision mesh

The line test of a `c6CollisionMesh` is one-sided and uses `NormalArray`, not the winding:

1. `A` must be in front of the triangle or on it, and `B` behind it: `NormalArray[i] · (A − v) ≥ 0` and
   `NormalArray[i] · (B − v) < 0`. `v` is a vertex of the triangle.
2. The hit point must be in the triangle. This does not depend on the winding.

The sphere test uses the same rules as for a BSP polygon. It does not use `NormalArray`.

## Level collision

Each playable level has one BSP, in its own graph. The main graph of the level loads it with a `c6GraphLoader` node
(see [Level assembly](23-level-assembly.md)). The BSP is a simple copy of the drawn level: floors are at the height of the
drawn floors, and smooth walls replace rocks and clouds. It also has large floors below the level that are not drawn.

The game finds the BSP by its class: when it loads a graph, each `c6CollisionBSP` node becomes the BSP of the level. There is
one BSP at a time. No name in a file refers to it.

These CNK files have no BSP: `TITLE`, `CREDITS1`, `CREDITS2`, `LANG_SEL`, `LOGO`, `GAMEOVER`, and the files with names that start
with `C_` and `T_`.

## Polygon ID

| Bits | Name | Description |
|---|---|---|
| 0–4 | Type | Surface type |
| 5–7 | Property | Depends on the type. See [Property](#property). |
| 8 | No floor | 0 in all BSPs. See [Collision ID](61-entity-collision.md#collision-id). |
| 9–31 | None | 0 in all files |

| Type | IDs in the files | Name | Effect on the player |
|---|---|---|---|
| 0 | 0x00 | Ground | Normal ground and walls |
| 1 | 0x01 | None | The same as type 0. No code tests for type 1. On house roofs in `MG_DD_W` and on the wooden bars across the slide in `MG_HM_L`. |
| 2 | 0x02 | Ice | Ground with low grip: acceleration is 0.3 times the normal value. The player has a reflection and leaves skate marks. Only in `L_5_MM`. |
| 3 | 0x03, 0x23 | Water | The player swims at the surface or dives. |
| 4 | 0x04 | None | Outer wall of a speedway, and the ceiling in `MG_LI_M`. A player who flies into it is turned away from it. Fire, ice and lightning breath ignore it. |
| 5 | 0x05, 0x25 | Lava | The player loses health and is thrown up. Lava in `L_8_JJ` and `BOSS`, honey in `L_6_HM`. |
| 6 | 0x06, 0x26, 0x66 | Icy Slide | The player slides. Only on the tracks of the three slide minigames. |
| 7 | 0x07 | None | The table of [Variable surfaces](#variable-surfaces) gives the ID. Only the pool of `L_4_C9`. |
| 10 | 0x0A, 0x2A | None | Deadly floor: the player falls through it and dies |
| 11 | 0x0B | None | Wall that the player can climb |

The names are those that the game accepts in the `ClipEffect` section of an EDF file (see [EDF files](26-edf.md)). The other
types have no name.

Lava acts as ground in two cases:

- The player still reacts to a hit (the player is thrown back and lands).
- The game moves the player, for example in a conversation or into a portal.

### Property

| Type | Property | Effect |
|---|---|---|
| 3 | 1 | The player can swim, but cannot dive |
| 5 | 1 | No effect. All lava in `BOSS` has it. |
| 6 | Bit 0 | Boost: the slide accelerates the player in the direction that the player faces. The top speed is 2 times the normal value (1.5 times in one of the minigames) |
| 6 | Bit 1 | The slide turns the player uphill. Without this bit, it turns the player downhill. Used with bit 0 on one ramp in `MG_MM_L`. |
| 7 | 0–7 | Slot of the variable surface |
| 10 | 0 | Bottomless pit: the player keeps falling. Nothing is drawn there. The death starts after 1.1 seconds. |
| 10 | 1 | Lava or honey: the player sinks slowly. The death starts after 3 seconds. |

### Other uses

- Gems that touch lava (5) or a deadly floor (10) are collected at once.
- Entities do not stand on a deadly floor (10).
- The camera does not collide with a deadly floor (10). It stays on its side of the water surface (3).
- A polygon with the ID 0x0A is not a wall: the player goes through it from the side.

### Variable surfaces

A variable surface takes its ID from a table. The `VariableSurface` line of the world definition text fills one slot of the
table:

| Field | Type | Description |
|---|---|---|
| 1 | number | Slot, from 0 to 3 |
| 2, 3 | 2 numbers | [World flag](30-ai-states.md#world-flag) `f`: level and number |
| 4–11 | 8 numbers | Polygon IDs (type and property) |

The index of the ID in the list is `flag(f) + 2 × flag(f + 1) + 4 × flag(f + 2)`. The game computes the table again in each frame.

The property of a polygon can name the slots 0 to 7, but only the slots 0 to 3 work. For a line with slot `n` above 3, the game writes
the flag into slot `n − 4` and never computes the ID of slot `n`.

`L_4_C9` has the only line: `0   4 41 3 5 3 5 3 5 3 5`. Only the flag (4, 41) has an effect: the pool is water while the flag is
off and lava while it is on. The entity `c9_pool_switch.edf` sets this flag, and clears it when the flags (4, 19) to (4, 23) are on.

## Example

The start of the BSP in `cloud_spitfire_collision.mrb` (`MG_C9_S.CNK`). Offsets are from the start of the file.

```
02DD  01                                    Active         true
02DE  00 00 00 00                           Type           0   plane
02E2  00 00 80 bf 00 00 00 80 00 00 00 80   PlaneNormal    (−1, 0, 0)
02EE  a0 e5 0a c4                           PlaneConstant  −555.588
02F2  02 00 00 00                           Direction      2   always tested
02F6  00 00 00 00                           Type           0   plane
02FA  b5 ed 41 3f 2b e9 cb be 5b 69 04 3f   PlaneNormal    (0.7575, −0.3983, 0.5172)
0306  a3 b4 a6 44                           PlaneConstant  1333.645
030A  00 00 00 00                           Direction      0   front
030E  00 00 00 00                           Type           0   plane
0312  e3 ba 34 bc 73 ed 7d bf e9 8a 01 3e   PlaneNormal    (−0.0110, −0.9919, 0.1265)
031E  62 86 17 44                           PlaneConstant  606.100
0322  02 00 00 00                           Direction      2   always tested
0326  01 00 00 00                           Type           1   polygon
032A  00 00 00 00                           ID             0   ground
032E  04 00 00 00                           count          4
0332  89 33 9a c5 4a 03 0c 45 19 b4 d7 46   Vertices[0]    (−4934.442, 2240.206, 27610.049)
...                                         (3 more vertices)
0362  00 00 00 00                           Direction      0   the next child of the plane at 030E
```

