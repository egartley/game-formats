# Movement and collision

This page describes how the game moves an object against the [collision mesh](60-collision.md) and against other objects.
Status words and object offsets are in [Appendix B](B-runtime.md).

## Shapes

The game makes the shape of an object from its box (`box_min`, `box_max`, `margin`). The first flag that is set in
`flags_0` selects the shape:

| `flags_0` | Shape against the mesh | Shape against other objects |
|---|---|---|
| 10 | Sphere | Sphere |
| 1 | Capsule | Capsule |
| 40000 | Box | Box |
| None | Point | Sphere |

| Shape | Size |
|---|---|
| Sphere | The radius is the largest half size of the box, at least 10 |
| Capsule | Along the longest axis of the box. The radius is the larger of the other two half sizes. |
| Box | The box, turned with the rotation of the object |
| Point | 8 above the position of the object. The box has no effect on the mesh collision. |

| Condition | Effect |
|---|---|
| `flags_0` has 08000000 | A point against the mesh. The shape against other objects does not change. |
| A capsule whose half length is less than 21 more than its radius | Becomes a sphere |
| The largest half size is less than 10, and the shape is not a point | Becomes a sphere |
| A half size is 0 | No test against other objects after the movement |
| `flags_0` does not have 100 | No collision with other objects |
| `flags_1` has 2000, shape is a box | Against the mesh, a sphere with the half height as radius. No object uses it. |
| `flags_2` has 2000, or state `flags_1` has 40000000 | No collision |

The players are capsules in almost all levels. In `WLUW01` (player 1) and `WVDT01` (player 2) they are spheres.

## Steps in each tick

1. Add gravity to the speed: 10 for each tick. The speed is in units for each tick.
2. Find the polygons near the object. The search radius is the length of the movement + `radius` + `margin` + 50.
   For a point, `radius` + `margin` is not added.
   The search uses only the leaves at the center, the 8 corners and the 6 face centers of the cube around this sphere.
3. Find the first contact on the path, with the mesh or with an object. The polygon on which the object stood in the
   last tick comes first.
4. Move to the contact. Remove the part of the speed that goes into the polygon.
5. If the contact is a ground, apply friction.
6. Repeat from step 3 with the remaining part of the tick, at most 11 times.
7. Do the ledge and climb tests, if the state permits them.

| Limit | Value |
|---|---|
| Polygons that the search tests | 498 |
| Polygons that it finds | 198 |
| Edges of the polygons that it finds | 681 |

Gravity is off if one of these flags is set: 200 in `status_0` or `status_1`, one of the flags A2008601 in `flags_0` of
the state, 1 in `flags_2` of the state.

## Polygons

- A polygon is solid only from its front.
- If an object is in a polygon, the game moves it out, also when the object does not move. Surface flag 200 prevents this.

| Normal y | Name | Effect |
|---|---|---|
| Less than −11000 | Ground | The object stands on it. Steepest slope: 48°. |
| −11000 to −1000 | Slope | Not a ground. Can start a slide. |
| More than 12000 | Ceiling | Sets 800000 in `status_1` if the upward speed is more than 30 |

If two or more polygons block an object, it moves along the line between them. If this line is not steep and the object
falls, the object stands there.

## Other objects

In each search, the game finds at most 25 objects near the moving object. Both objects must have flag 100 in `flags_0`.
In these cases the two objects do not stop each other. They only touch, and the game calculates this after the movement:

| Case | Exception |
|---|---|
| The moving object has 02000000 in `flags_0` | The other object has 40000000 in `flags_0` |
| The other object has 02000000 or 400 in `flags_0` | |
| One is a player, the other has 400000 in `flags_2` | |
| The state of the moving object has 2000 in `flags_1`, the other object has 10000000 in `flags_0` | |

For a touch, an object with flag 400 in `flags_0` is a sphere. Its radius is the largest half size of its box.

The game keeps the [shape](B-runtime.md#collision-shape-0xa0-bytes) of an object and calculates it again only after the object
moves or turns, or after 02000000 or 40000000 in its `flags_0` changes. If all records are in use, the game takes the record that it did not use for the longest time.

## Friction

`f = surface friction × state friction / 0x1000 + object friction`, limited to 0 to 0x1000.

| Value | Source |
|---|---|
| Surface friction | `friction` of the [surface](60-collision.md#surface-12-bytes). On an object: its `surface_friction`. |
| State friction | `friction` of the [state](25-state-movement.md#values) |
| Object friction | `friction` in op 37 |

On the ground, `speed = speed + (wanted speed − speed) × f / 0x1000`, along the polygon.
[Movement of a state](25-state-movement.md#wanted-speed) gives the wanted speed, also for objects in the air.
With `f` = 0x1000 the object has full control. With 0 it keeps its speed and slides down a slope.

## Slide

Surface flag 40 sets flag 40 in `status_2` when the object touches a ground or slope with this flag, and one of these
conditions is true:

- The object is in the air (flag 20 or 400 in `status_0`).
- The object went in the wanted direction before the contact, and moves against it after the contact.

The behavior lists of the player test flag 40 and start a different transition.

## Ledge

Surface flag 1. The game tests it if `flags_0` of the state has 02000000, or if `flags_1` of the state has 02000000 and
the object is in the air.

| Test | Value |
|---|---|
| Polygon | Normal y less than −11999, surface flag 1 |
| Test point | At most 40 above or below the polygon |
| Edge | The nearest one. Edges between two polygons with flag 1 do not count. |
| Ceiling | None above the object |

The test point is in front of the object, 60 more than the half size in x from its middle. For player 1 it is 508 above the position
of the object. For other objects it is at the height of the position.

If the tests are true, the object moves to the edge, turns to it and stops. `status_1` gets the flags 300.
If not, the game clears these flags and sets 20 in `status_0`.

An object with flag 100000 in `flags_1` and the box shape also has ledges, on its top edges.

## Climb

Surface flag 8. The game tests it if `flags_0` of the state has 400, or if `flags_1` of the state has 01000000 and the
object is in the air. The wall must have a normal y from −999 to 999.

The game looks for the wall from six points. Values are relative to the object, with its rotation around y:

| Point | x | y | z | Bit in 0x1A4 |
|---|---|---|---|---|
| 0 | −180 | −130 | 210 | |
| 1 | 180 | −130 | 210 | |
| 2 | −220 | −130 | 210 | 1 |
| 3 | 220 | −130 | 210 | 2 |
| 4 | 0 | −160 | 210 | 4 |
| 5 | 0 | 250 | 210 | 8 |

- Points 0 and 1 must find a wall. Then the object moves to the wall, turns to it and stops, and `status_1` gets the flags 0C000000.
- The bits of points 2 to 5 show on which sides the wall continues.
- If point 0 or 1 finds no wall, the game clears the flags and sets 20 in `status_0`.

## Shade

Surface flag 80. When the game draws the shadow of an object with flag 200 in `flags_2`, it tests the surface below the object.
Only the players in `WFCC01`, `WFFC01`, `WVCH01` and `WVCT01` have this flag, and some other objects in `WVCH01`.
These are the levels with such surfaces.

- On a surface with flag 80, the object and its children get flag 1000 in `status_2`. In 8 steps, their colors change to a mix of half the color and half the fade color. The fade color is usually black, so they become darker.
- `WFFC01` tests this flag together with "can see". The player can hide in the shade.

## Camera

The camera moves as a sphere. It uses the same search, without an object.

| Surface flag | Sphere of the camera | Line query from the camera to the player |
|---|---|---|
| 2 | Ignored | Ignored |
| 4 | Solid | Solid |
| 10 | Ignored | Solid. The camera keeps the normal and the middle of this polygon, probably to go around it (guess). |
| 20, 100 | Ignored | Ignored |
| 1000 to 8000 | Solid | Ignored |

## Unknown

See [Appendix D](D-unknown.md#collision).
