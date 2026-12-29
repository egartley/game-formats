# Appendix D: Unknown

## Disc

| Subject | Question |
|---|---|
| `LS.TIM`, `FLOOR.TIM` | They are not in the image table, and the game does not use file names. Are they used? |
| Level codes | Names of the levels that have no name in Appendix A |

## Level script

| Subject | Question |
|---|---|
| Object flags 10000, 20000, 01000000 (`flags_2`) | What do they change for climbing, attached objects and pushed objects? No file uses them. |
| Object flags 4 (`flags_1`), 100, 8000 (`flags_2`) | The game does not read them. What did they mean? |
| Zone flag 100 (`flags_0`), activity flag 100 | The game does not read them. What did they mean? |
| State flag 1 (`flags_1`) | Purpose. No code that tests this flag is known. |
| State flag 100000 (`flags_2`) | What does it change in the search for an object to pick up? No file uses it. |

## Behavior

| Subject | Question |
|---|---|
| Camera flag 80000 | Purpose. Flag 40000000 of the [camera command](35-camera.md) sets it. No file uses it. |
| Paths of `WRSX01` | States use path 87. What are 88, 89 and 91 for? |
| Camera path 272 | A command in `MGPR01` uses it, but the archive does not have it. Why? |
| Op 5E | Flags 4, 8, 20, 80, 200, 400, 1000, 20000. No file uses them. |
| Conditions 1E, 22, 23 | Purpose. No file uses them. |
| `status_0`, flags 800, 20000000 | Purpose. The code clears or tests them, but does not set them. |
| `status_1`, flag 80000 | Purpose. The camera code tests it, but no code sets it. |
| `status_1`, flag 400000 | Rules set and clear it with a change of the player, but nothing tests it. What did it mean? |
| G[62] | Purpose. The game keeps it when it clears the saved variables. |
| G[75] bit 40, G[87], G[90], G[92] | Exact meaning of the values |
| G[83], bits 1, 4, 10, 20 | Which items are they? |
| G[104] to G[107] | Which object does each bit mean? |
| Level variables | Meaning of the variables that are not in the [table](34-variables.md#level-variables). It is different in each level. |

## Graphics

| Subject | Question |
|---|---|
| Portal `unknown_00` | Purpose |
| Picture `flags`, `unknown_04` | Purpose of bit 0 and of `unknown_04` |
| Clear color | Which color is visible behind an open part of a sky? |

## Animation

| Subject | Question |
|---|---|
| `unknown_00` | Purpose of the value 0x50. The game does not read it. |
| Op 600 | Which value does it put in the node? No file uses it. |

## Sound

| Subject | Question |
|---|---|
| Sound flag 1000 | The game does not read it. What did the build tool mean? |

## Text

| Subject | Question |
|---|---|
| Command 10 | Meaning of the flags |
| Command 19 | Purpose of the layer |

## Collision

| Subject | Question |
|---|---|
| Polygon `unknown_14` | The game does not read it. Which measure did the build tool store? See [Rules](60-collision.md#rules). |
| Flags 20000, 80000 | The code and the scripts do not test them. What did the build tool mean? |
| `MGPR01`, `WDIPP01` | Some polygons are in many more leaves than they touch |
