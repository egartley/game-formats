# Sky

A sky is an object of type 09 in script group 63. Its main model is a [world model](42-world-model.md) in the shape of a dome.
An archive has at most one sky.

## Layout

A sky has three [resources](22-resources.md):

| Kind | Contents |
|---|---|
| 0D | World model |
| 01 | Skeleton with one node |
| 0B | Animation that sets the bounding box |

## Rules

### Differences from other objects

| Property | Sky |
|---|---|
| Position | Always the position of the camera. The game ignores op 10. |
| Height | `range` (op 39) is a signed offset that the game adds to y. A negative value moves the sky up. |
| Rotation | Fixed. It does not follow the camera. |
| Projection distance | 400. Zoom has no effect. |
| Draw distance | 64000 |
| Fog | None |
| Drawing order | As a [world section](42-world-model.md#drawing-order): moved back by 128 |

### Differences from other world models

- No textures. All polygons have one color for each vertex.
- No far polygons and no portals. The count of the portal list is 0.
- Almost all polygons face the camera. Only `MGCR01`, `MGPR01` and `WRSX01` have polygons that are visible from both sides.
- Only `WRBIKE01` and `WRSX01` use the depth bias, to separate layers that are near each other.

### Openings

Most domes are closed around the camera. These are not:

| Archive | Opening |
|---|---|
| `MGPR01` | The dome covers only one side: almost half of the horizon, from about 45 degrees below it to 40 degrees above it |
| `WDOPP01` | More than 45 degrees below the horizon |
| `CCINTRO3`, `MCCAVE01` | A round hole on one side, probably always behind the level (guess) |

## Values

Archives in the same row use the same model.

| Model size | Archives (height offset) |
|---|---|
| 3892 | MGPR01 (−5000) |
| 11620 | WLUW01 (0) |
| 12116 | MGCR01 (−8000) |
| 13784 | WRSX01 (−3000) |
| 18460 | WDCA01 (−10000), WDSG01 (−7000) |
| 18824 | WDOPP01 (0) |
| 20108 | WRBIKE01 (−6000) |
| 20588, blue | CCWFCA (−10000), WFCA01 (−10000) |
| 20588, purple | CCWFFC (0), WFFC01 (−5000) |
| 21256 | CCWVCT (−12000), WVDT01 (−8000) |
| 28196 | CCWLMC (0), WLCC01 (0), WLMC01 (0), WLSC01 (2000) |
| 37836 | WFCC01 (−8000) |
| 40464 | CCINTRO3 (8000), MCCAVE01 (4000) |

Only these skies have a rotation: a half turn in `WLUW01`, and 0xDFF in `WRBIKE01`.

## Unknown

See [Appendix D](D-unknown.md#graphics).
