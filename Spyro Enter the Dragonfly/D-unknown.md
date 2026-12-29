# Appendix D: unknown

Open questions, with what is already known. Remove a row when its question is answered.

## CNK archive

| Subject | Question |
|---|---|
| `unknown_00`, `unknown_04` | Meaning. 1 in all files. The game copies them to memory and does not read them there. |
| `unknown_06`, `unknown_08` | Meaning. 0 in all files. The game does not read them. |
| `unknown_0C` | Meaning. 2 in all entries. The game does not read it. |
| Packing lists | Names of the six text members. The game does not read them, and no name in the executable or the text files has their ids. |
| Other text members | Format of the `.wdf` (weapons), string and font files. |

## Preload cache

| Subject | Question |
|---|---|
| `flags` | Meaning of flags 1 and 2. They are set in all entries. |

## World definition

| Subject | Question |
|---|---|
| `InCinematics` | What does the game leave out? It does not call `PreExecute` before the level starts. |
| `Animation_State_Amount` | Does the game use it? |
| Skip and cancel | Which buttons are they? The game has one input for each. |

## Bundles

| Subject | Question |
|---|---|
| Trailing bytes of the texture bundle TOC | Purpose of the 16 bytes of 0 after the entries. |

## Transforms

| Subject | Question |
|---|---|
| Back faces | Does a VU program leave out triangles that face away from the camera? The game does not use `CullMode`. If it does, what happens to meshes with a negative determinant? |

## Entities

| Subject | Question |
|---|---|
| `group` | Is it the collision graph near the entity? The game does not use the string, also not to find the collision. |
| `group` of a gem with the value 37 | What is different in this gem? The game passes a flag to the gem manager. No file uses it. |
| `unknown_5` of entities, `unknown_2` of sublevels | Meaning. 0 or 1. The game does not use them. |

## EDF files

| Subject | Question |
|---|---|
| Entries of the table in EDF files | The code that uses most of them is not read |
| `Force` | Which option of the menu is the setting that turns the messages off? |
| `ADD_TO_COLLECTABLE_LIST` of pickups | Which code reads the list? No file uses the entry. |
| `PointCounter`, `LoseCounter`, `Start_Time`, `LevelTimer`, `Round` and `TagID` in `Minigame` | Meaning. The game reads them, but no file uses them. |

## AGR files

| Subject | Question |
|---|---|
| `FUNCTION_ID` | Meaning of the numbers |
| `LOCKTOSURFACE`, `FILTER`, `FIXEDSPEED`, `PERSISTENT` | Meaning. No file uses them. |

## AI states

| Subject | Question |
|---|---|
| `Gravity`, `Vertical_velocity` | Meaning. The loader stores them. The AI code that moves the entity uses a fixed gravity and does not read them. |
| `Damage_Type` | Does the reaction of the tank use it? What does the extra call for `Flame` change in the picture of the player? |
| `RespawnDistance` | Default value when the entry is absent. Probably 0. |
| Distance of drawing | An entity also stops completely beyond a distance from the camera that depends on its size. Exact meaning of the size. |
| Conversation scripts | How are the animation numbers assigned to the animations of the AGR file? |
| `Target_Transform` | Does this node turn to the target? |
| `demo1.scr` to `demo4.scr` | Format. Binary, probably the recorded input of the demos. |

## Other nodes

| Subject | Question |
|---|---|
| `Form` of a curve | Does the game use it? |
| `AquaBitMap` | Which bit is which part of the cluster? Does 1 mean water? |
| Water geometry | How many vertices does each level of detail have, and how do the waves start? |

## Textures

| Subject | Question |
|---|---|
| PXT names | Source of the eight-digit names. They are not the hash of the node name and not a CRC-32 of the file. |

## Particles

| Subject | Question |
|---|---|
| Emitters with `Rate` 0 | Some have no clip or curve that drives `Rate`. Does game code start them? |

## Animation

| Subject | Question |
|---|---|
| Connections to the ids 15 and 20 of `c6StaticTransform` | The class has no such attributes. The game does not test the id and reads the type and the place of the attribute after the end of its lists. What does it read there? In `MG_CC_P`, `MG_LI_M` and `DEMO3`. |

## Sound

| Subject | Question |
|---|---|
| `unknown_12` of the sound lists | Meaning. 0 in all files. The game does not read it. |
