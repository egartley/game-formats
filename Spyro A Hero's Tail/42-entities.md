# Entities

An entity is a visible object, or a part of a level. The records are in the tables of entities and references of an [EDB](12-edb.md).
The axes are left-handed, see [Conventions](01-conventions.md#axes).

| Subpage | Subject |
|---|---|
| [Meshes](43-meshes.md) | Strips, vertices, collision mesh, color sets, vertex sets |

## Layout

### Entity (84 bytes)

All four classes start with this structure.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | class | See Classes |
| 0x04 | u32 | flags | See Entity flags |
| 0x08 | s16 | sort | Order of transparent entities. See Order. |
| 0x0A | u8 | list | Selects the list in which the game draws the entity. 0 in all files. |
| 0x0B | u8 | zero | 0 |
| 0x0C | f32 | area | Approximate area of the triangles. The value is smaller than the exact area. |
| 0x10 | f32[3] | box_min | Lowest corner of the bounding box |
| 0x1C | f32 | zero | 0 |
| 0x20 | f32[3] | box_max | Highest corner of the bounding box |
| 0x2C | f32 | zero | 0 |
| 0x30 | f32[3] | center | Center of the bounding sphere |
| 0x3C | f32 | radius | Radius of the bounding sphere |
| 0x40 | u8 | attachment_types | One bit for each type of attachment. See Attachments. |
| 0x41 | s24 | attachments | Offset of the list of attachments, relative to 0x40 |
| 0x44 | s32 | sphere_tree | Relative offset of the sphere tree, or 0 if there is none |
| 0x48 | u32 | unknown_48 | 0, except in `test_bch.edb` |
| 0x4C | u32 | runtime | 0. The game stores the address of the EDB object here. |
| 0x50 | u16 | runtime_50 | 0. The game stores a number of triangles here. |
| 0x52 | u16 | part_index | In a part of a split entity: the index of the part, or 0 in all parts. In other entities: 0. |

### Mesh, class 601

See [Meshes](43-meshes.md).

### Split entity, class 603 (92 + 4 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Entity | | |
| 0x54 | u32 | count | Number of parts |
| 0x58 | s32 | box_tree | Relative offset of the first node of the box tree, or 0 if there is none. Not used if `count` is 0. |
| 0x5C | s32[count] | parts | Relative offset of each part. A part is a mesh or a split entity. |

### Zone entity, class 608 (88 + 20 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Entity | | |
| 0x54 | u8 | count | Number of entries. 1 in all files. |
| 0x55 | u8[3] | zero | 0 |
| 0x58 | ZoneEntry[count] | | |

### ZoneEntry (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | reference | Index of the [reference](13-edb-records.md#zones) to a split entity |
| 0x04 | u32[3] | zero | 0 |
| 0x10 | f32 | unknown_10 | 10000.0 in all files |

### Instance entity, class 606

The game has no code that draws this class.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Entity | | |
| 0x54 | u16 | triangle_count | Number of triangles in the strip |
| 0x56 | u16 | instance_count | Same as the second u16 at `end` (guess: number of copies) |
| 0x58 | s32 | end | Relative offset of the 16 bytes after the strip: a u16 that is 1, `instance_count`, and zeros |
| 0x5C | u32 | unknown_5C | 0 in all files |
| 0x60 | InstanceVertex[triangle_count + 2] | | One strip |

### InstanceVertex (32 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[2] | uv | Texture coordinates |
| 0x08 | u32 | bits | Same bits as `index` of a [strip entry](43-meshes.md#stripentry-16-bytes), without an index |
| 0x0C | u8[4] | color | R, G, B, alpha |
| 0x10 | f32[3] | position | |
| 0x1C | u8[4] | normal | Same as in a [vertex](43-meshes.md#vertex-16-bytes) |

### Attachment (4 bytes)

The list has one entry for each bit in `attachment_types`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | type | See Attachments |
| 0x01 | s24 | data | Offset of the data, relative to the position of `type` |

### Shapes (16 + 48 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | total | Same as `count` |
| 0x01 | u8[3] | unknown_01 | 0, 1, 1 in all files |
| 0x04 | u8 | zero | 0 |
| 0x05 | u8 | count | Number of shapes |
| 0x06 | s16 | shapes | Relative offset of the first shape. 6 in all files. |
| 0x08 | s32 | end | Relative offset of the end of the shapes: `4 + 48 × count` |
| 0x0C | Shape[count] | | |
| | u32 | zero | 0 |

### Shape (48 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | The game finds a shape with it. Shapes of one entity can have the same value. |
| 0x04 | u16 | flags | See [Shapes](60-collision.md#shapes) |
| 0x06 | u8 | form | See Forms |
| 0x07 | u8 | index | Number of the shape among the shapes of this entity with the same hashcode: 0, 1, 2 and so on |
| 0x08 | f32[3] | size | See Forms |
| 0x14 | f32[3] | position | |
| 0x20 | f32[4] | rotation | Unit quaternion x, y, z, w |

### BoxNode (48 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[3] | box_min | |
| 0x0C | s32 | count | The absolute value is the number of nodes in the group of this node. See Box tree for the sign. |
| 0x10 | f32[3] | box_max | |
| 0x1C | s32 | target | Relative offset of a group of nodes, or of a part |
| 0x20 | f32[3] | center | Center of the bounding sphere |
| 0x2C | f32 | radius | |

### SphereNode (4 + 2 × count bytes)

The sphere tree starts with an s32, the relative offset of an array of vectors of 16 bytes. The first node is directly after it.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | count | Number of children, or 0 if the node is a leaf |
| 0x02 | u16 | first | Index of a vector. See Sphere tree. |
| 0x04 | s16[count] | children | Relative offset of each child node |

## Values

### Classes

| Class | Name in the game | Description |
|---|---|---|
| 601 | `EXGeoEntity` | Mesh |
| 603 | `EXGeoSplitEntity` | Group of meshes and other groups |
| 606 | `EXGeoInstanceEntity` | Strip for many copies (guess) |
| 608 | `EXGeoMapZoneEntity` | Zone of a map |

### Entity flags

Only the known flags are in this table. The others are in [Appendix D](D-unknown.md#entities).

| Flag | Description |
|---|---|
| 1 | `texture` in the strips is an index in `textures` of the mesh. The game can then replace the textures. Without this flag, `texture` is the index of the texture record. |
| 2 | The game lights the mesh with the lights of the scene. It is set if the strips have strip flag 2. |
| 4 | The entity faces the camera: the game turns it with the axes of the camera before it draws it in a map |
| 8 | The mesh writes its depth, also if it is transparent |
| 10 | No fog |
| 20 | The game does not test if the entity is in the field of view |
| 40 | Effects start from a random point on the triangles, not from a random vertex. No file uses this flag. |
| 100 | The collision tests of a map use the entity. Without this flag, they ignore it. All entities with a collision mesh have it. |
| 400 | The game does not draw the mesh |
| 800 | The mesh does not write its depth |
| 1000 | The mesh is visible through other objects: there is no depth test |
| 4000 | The mesh shows a projected texture, such as a shadow (guess). See strip flag 400. |
| 20000000 | The game draws the mesh in list 3, after the other opaque meshes (guess) |
| 40000000 | The mesh has transparent strips. The game sorts it by distance, and it does not write its depth. |
| 80000000 | The mesh is transparent, and the game draws it with a different vector unit program. No file uses this flag. |

### Attachments

| Type | Data |
|---|---|
| 0 | Simpler entity for collision. The game tests it in place of this one. See [Collision](60-collision.md#which-entity-the-game-tests). |
| 1, 2 | Other entities for collision. Few entities have them. |
| 3, 4 | Entities of the same kind. No file uses them. |
| 6 | [Shapes](60-collision.md#shapes): simple volumes |
| 7 | The code supports it, but no file uses it |

### Forms

| Form | Description | Size |
|---|---|---|
| 0 | Box | Half of the length of each side |
| 1 | Sphere | Radius, 0, 0 |
| 3 | Capsule: all points that are nearer than the radius to a line | Half of the length of the line, radius, 0. The line has the direction of the local y axis, and `position` is its center. |
| 5 | Point (guess) | 0, 0, 0 |

- The ends of a capsule are round, so its total length is `2 × (half length + radius)`. If the half length is 0, it is a sphere.
- The code also has the forms 2 and 4. No file uses them.

## Rules

### Order

These rules are only for transparent meshes.

- If `sort` is 0, the game sorts by the distance from the camera to the center of the bounding box.
- If `sort` is larger than 0, the mesh is in a list of its own. If it is smaller than 0, it is in another one.
  The position in this list comes from `sort × 16384 + distance`.

### Bounding volumes

- The bounding box contains the vertices that the strips use. It can be larger: some parts have the box of the complete entity.
- In a mesh with vertex sets, some vertices can be outside the box.

### Box tree

- A group is a number of nodes in consecutive positions.
- If `count` of a node is larger than 0, `target` is another group. Otherwise it is a part of the split entity.
- The leaves contain each part exactly one time.
- The game uses the tree to find the visible parts, and for collision. Without it, the game goes through `parts`.

### Sphere tree

The game uses this tree to find out if a ray can hit the mesh.

- If a node has children, `first` is the index of the sphere of its first child. The other children follow. A sphere is a center and a radius, 4 f32.
- If a node is a leaf, `first` is the index of its bounding box: two vectors, with the lowest corner and the highest corner.

### Alignment

An entity starts at a multiple of 16 bytes. The space between two structures is filled with zeros.

## Example

`asm4sml.edb`, entity 0. Offsets are from the start of the file.

```
18F20  03 06 00 00            class             603: split entity
18F24  02 00 00 00            flags             the game lights it
18F28  00 00 00 00            sort 0, list 0
18F2C  FC E8 D3 40            area              6.62
18F30  07 B0 7A BF  CC BC 2B B2  C8 D7 04 BF  00 00 00 00    box_min   −0.98, 0.0, −0.52
18F40  07 B0 7A 3F  04 A8 21 40  1C 15 A6 3E  00 00 00 00    box_max   0.98, 2.53, 0.32
18F50  00 00 80 A5  23 5A A9 3F  A3 9E C8 BD                 center    0.0, 1.32, −0.10
18F5C  8A CE B1 3F            radius            1.39
18F60  40 34 53 00            attachments       type 6, list at 0x18F60 + 0x5334 = 0x1E294
      ...
18F74  02 00 00 00            count             2
18F78  00 00 00 00            box_tree          none
18F7C  14 00 00 00            part 0            0x18F7C + 0x14 = 0x18F90
18F80  00 2A 00 00            part 1            0x18F80 + 0x2A00 = 0x1B980
```

## Unknown

See [Appendix D](D-unknown.md#entities).
