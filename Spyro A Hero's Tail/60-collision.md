# Collision

The game does not have a separate file or tree for collision. It uses the collision meshes of the [entities](42-entities.md), and the trees of the
[maps](20-maps.md) and split entities to find them. This page describes which entity the game tests, and the type of each surface.

The layout of the data is on other pages:

| Data | Page |
|---|---|
| Collision mesh: groups and triangles | [Meshes](43-meshes.md#collision-mesh) |
| Attachments, shapes, box tree, sphere tree | [Entities](42-entities.md#attachments) |
| Placements and their box tree | [Map objects](21-map-objects.md) |
| Flags of a texture | [EDB records](13-edb-records.md#texture-28-bytes) |
| Shapes that move with a model | [Skins](50-skins.md#skinshape-50--count-bytes), [Animations](51-animations.md#animshape-24-bytes) |

## Values

A surface has two sets of flags: one in the collision triangle, and one in the texture of its group. The game tests them separately.

### Triangle flags

These flags are in `flags` of a [collision triangle](43-meshes.md#collisiontriangle-8-bytes).

| Flag | Description |
|---|---|
| 1 | The surface does not stop a movement. The search for the floor reports it separately. Only `hogwarts.edb` and `test_bch.edb` use it. |
| 2 | The player cannot climb up onto this surface from below |
| 4 | The player cannot stand on the surface, also if it is flat |
| 8 | Wall for a special move: wall kick of Spyro and Blinky, climbing of Hunter. See [Walls with triangle flag 8](61-movement.md#walls-with-triangle-flag-8). |
| 10 | Surface of a liquid. See Liquids. |
| 20 | Harmful. With flag 8, Spyro is hurt and does not do the move. Some objects are pushed away from the surface. With flag 10: a harmful liquid (guess). |
| 40 | Ceiling or wall to which Blinky can hold (guess) |
| 80 | The game tells the object of the surface that something touches it. Nearly all these surfaces are in objects that move, such as platforms. |
| 100 | An object that bounces does not change its direction here |
| 200 | Always set together with flag 1. Unknown. |
| 4000 | Unknown, see [Appendix D](D-unknown.md#collision) |

### Surface flags of a texture

These flags are in `flags` of a texture record, and in the data of the texture. Nearly all textures have 0.

| Flag | Description |
|---|---|
| 1 | Slippery, such as ice |
| 2 | The player sinks, such as in mud or deep water |
| 4 | Hunter can climb along the surface (guess). Only one texture in `credits.edb` has it. |
| 8 | Together with flag 1: the player slides along the nearest path with the hashcode 0B00022B, if it is less than 5.0 away |
| 20 | Together with flag 1: less slippery |
| 40 | Lava: the player burns (guess) |
| 80 | Some moving objects stop when they touch the surface |
| 8000 | The end of the level, below the places where the player can be. The player falls out of the level. It is not a floor or a wall. |

### Names of the attachments

The debug texts in the executable have these names.

| Name | Meaning |
|---|---|
| Base Entity Collision | The entity has no attachment: the game uses its own collision mesh |
| Base Reduced Collision | Attachment 0 |
| Child Entity Collision | Attachment 1 or higher |
| Collision Sphere | The entity has a sphere tree |

## Rules

### Which entity the game tests

1. In a map, the game tests the entities of the zones, and the placements with flag 8. Both must have entity flag 100.
2. If the entity has attachment 0, the game tests the entity of the attachment and not the first one. This is the normal case for zones and large objects:
   the attachment is simpler than the visible entity.
3. Without attachment 0, the game tests the collision mesh of the entity itself.
4. A test can also ask for attachment 1 or 2. If the entity does not have it, the game uses the next lower one.

- The rule is only for the entity of the zone or the placement. In a split entity, the game does not look at the attachments of the parts (guess).
- If the attachment is a mesh without vertices, the object has no collision.
- An entity with an attachment can also have a collision mesh of its own. The game does not use it if it has attachment 0.
- To get the collision of a complete level, use the collision triangles of these entities, moved with the matrix of the placement.

### Tests

| Test | Use |
|---|---|
| Line | From a start in a direction. It finds the nearest triangle. It can be limited to triangles that have, or do not have, given flags. |
| Vertical line | Finds the floor and the ceiling at a position |
| Moving spheres | The player and other moving objects are one or more spheres. The test gives a list of all triangles that they touch. |

- Both sides of a triangle stop a line.
- The calls that were studied do not limit the line to triangle flags: the game reads the flags of the result.
- A plane with an upward normal is a floor only if the y of its unit normal is larger than 0.8. This is an angle of less than 36.9 degrees.

### Liquids

- Spyro, Ember, Flame and Blinky go through triangles with flag 10. For Spyro, Ember and Flame, the game finds the surface above or below the player with a vertical line,
  and measures the depth from the surface to the next triangle below it.
- Hunter does not go through these triangles.
- The kind of liquid is not in flag 10. Water, mud and lava can have it. See the surface flags of the texture.
- Nearly all these surfaces are horizontal.

### Shapes

Shapes are not for the collision with the level. An object uses them for special tests, and finds them by their hashcode.

| Hashcode | Use |
|---|---|
| 10000002, 10000004 | The sphere or capsule that stands for the object when it moves |
| 10000005 | The part of an object that an attack can hit |

The other hashcodes are in [Appendix D](D-unknown.md#collision).
For an attack, the shape and the attack must have a common bit in their flags. A shape with the flags 0 accepts all attacks. Flag 10: no attack hits the shape.

## Example

`realm1c.edb`, the sea in zone entity 8. Offsets are from the start of the file.

```
463EC0  01 00 01 00 0B 00 00 00    collision mesh    1 group, 11 triangles
463EC8  02 00 0B 00                group             texture 2, 11 triangles
463ECC  00 04 20 00                indexes           vertices 0, 1, 2
463ED0  10 00                      flags             10: surface of a liquid
463ED2  01 00                      entry             1
      ...
0017D8  02 00 00 86                texture record 2
0017EC  02 00 00 00                flags             2: the player sinks
```

## Unknown

See [Appendix D](D-unknown.md#collision).
