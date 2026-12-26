# Entity collision

The `Collision` section of an [EDF file](26-edf.md) gives an entity a shape. An entity without this section, or without a
`Primitive`, has no collision with the player. See [Collision](60-collision.md) for the
tests and for `c6CollisionMesh`.

```
Collision
{
    Primitive: Sphere
    ID: 256
}
```

The size and the position are not in the EDF file. They come from helper nodes in the model of the entity. The game finds a
node by its `NodeID`, which is the hash of the exact name: a node `BBC` is not found.

| Primitive | Nodes | Shape | Without a node |
|---|---|---|---|
| `Sphere` | `csph_1` to `csph_8` | Sphere at the origin of the node. Radius: `100 * Scale.x`. | Sphere 100 units above the entity. Radius: `NPE_Radius * 100`, or 100. |
| `Box` | `bbc`, then `bbc_2` to `bbc_5` | Box from −50 to 50 on each axis of the node, with the scale of the node | Bounding box of the entity |
| `Pill` | `bbc` | Capsule along the Y axis of the node. See Capsule. | No collision |
| `Cylinder` | `bbc` | The same as `Pill`, but shorter | No collision |
| `Mesh` | `cmesh_1` to `cmesh_5` | The first child of each node, a `c6CollisionMesh` | No collision |

- The numbers have no gaps: the game stops at the first name that it does not find.
- `Scale` is the scale of the node itself. The radius of a sphere or capsule does not use the scale of the parent nodes.
- The drawn mesh below a helper node (`bbcShape`, `csph_Shape1`) is a cube of 100 units or a sphere with a radius of 100.
  The game does not use it.
- No file has a second box.

## Capsule

A `Pill` and a `Cylinder` are the points nearer than a radius `r` to a line segment. The center of the segment is the
origin of the node.

| Value | Formula |
|---|---|
| Radius `r` | `50 * Scale.x` |
| Half length `h` | `50 * Scale.y − r / 2`. Multiply by 0.85 for a `Cylinder`. At least 5. |
| Ends of the segment | `origin − h * Y` and `origin + h * Y`. `Y` is the second row of the world matrix of the node. |

The world matrix contains the scale, so the scale is used twice: the real half length is `h * Scale.y`. Many capsules are
much taller than the model. Example: `bbc` of Moneybags in `L_1_DD` has the scale (1.462, 2.543, 1.323). His capsule has a radius
of 73 units and a height of 607 units. Its top is 503 units above the ground.

## Collision ID

| ID | Description |
|---|---|
| 0 | The entity acts as ground of type 0 |
| 256 | The player does not use the shape as a floor |

The ID has the same bits as a [Polygon ID](60-collision.md#polygon-id), plus bit 8 (`0x100`). The game also sets this bit for an entity that is
frozen and that the player can damage.

## Collision between entities

Two entities test only spheres, with the origin of each entity as the center. The radius is `NPE_Radius * 100`. If the EDF file
has no `NPE_Radius`, it comes from the shape:

| Primitive | Radius |
|---|---|
| `Sphere` | Largest radius of the spheres |
| `Box` | `20.118 * (Scale.x + Scale.y + Scale.z)` of the largest box |
| `Pill`, `Cylinder` | `25 * (Scale.x + Scale.y)` |
| `Mesh` | 100 |

The game also uses this radius to skip entities that are too far from the player: the distance from the player must be less
than `sqrt(1000000 + radius²)`.

## Platforms

A model of a moving platform can have the nodes `walkable_surface_A`, `walkable_surface_B` and so on. The first child of each
is a `c6CollisionMesh`. The player moves and turns with the platform while on this mesh. See
[Platforms](28-mechanisms.md#platforms).

## Unknown

See [Appendix D](D-unknown.md#collision).
