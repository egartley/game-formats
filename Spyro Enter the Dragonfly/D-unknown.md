# Appendix D: unknown

Open questions, with what is already known. Remove a row when its question is answered.

## CNK archive

| Subject | Question |
|---|---|
| `unknown_00`, `unknown_04` | Meaning. 1 in all files. The header reader copies them to the file system object. |
| `unknown_06`, `unknown_08` | Meaning. 0 in all files. The header reader copies them. |
| `unknown_0C` | Meaning. 2 in all entries. The TOC reader copies it to the record as a `u16`. |
| Packing lists | Names of the six text members. Does the game read them? |
| Other text members | Format of the `.wdf` (weapons), string and font files. |
| `.pxh` members | Format. 128 bytes, probably the header of a PXT file with the same name: the font and the button pictures. |

## Preload cache

| Subject | Question |
|---|---|
| `flags` | Meaning of flags 1 and 2. They are set in all entries. |

## World definition

| Subject | Question |
|---|---|
| Keys | Exact effect of the keys that have a guess in their description, and of `Damage_Jump_Factor`, `RenderAllParticles` and `Animation_State_Amount` |

## Bundles

| Subject | Question |
|---|---|
| Scene graph bundle | Does the game read it, or only the MRB members of the CNK? The two copies are identical. |
| Trailing bytes of the texture bundle TOC | Purpose of the 16 bytes of 0 after the entries. |

## Scene graph

| Subject | Question |
|---|---|
| Attribute ids of `c6PS2Mesh` | Connections drive ids 15, 16 and 17 (`VisibleInReflections`, `VisibleInRefractions`, `CastsShadow` by the rule). Does `c6Mesh` add names to the chain, which would change these ids? |

## Transforms

| Subject | Question |
|---|---|
| `PreferredAngle`, `MotionSelector` | What are they for? The joint matrix does not use them. |
| Mirrored meshes | Does the game change the cull mode of meshes with a negative determinant? |

## Entities

| Subject | Question |
|---|---|
| `Data[6]` | Is it the collision graph near the entity? The game does not use the string, also not to find the collision. |
| `Data[5]` of entities, `Data[2]` of sublevels | Meaning. 0 or 1. The game does not use them. |
| Sublevel trigger volume | Exact size of the volume around the node |

## EDF files

| Subject | Question |
|---|---|
| Entries of the table in EDF files | The code that uses most of them is not read |
| `ALWAYS_ON` of projectiles | Meaning |
| `TargetValue`, `TargetWorldFlag`, `ADD_TO_COLLECTABLE_LIST` of pickups | Exact use |
| `Recoil` of minigame items | Exact use of `Acceleration` and `Max_Speed` |
| `PointCounter`, `LoseCounter`, `Start_Time`, `LevelTimer`, `Round` and `TagID` in `Minigame` | Meaning. The game reads them, but no file uses them. |
| Exits without `TransitionInfo` | Does the player stay in the level? |
| `SAVE_ENTRY_POINT` | Exact use |

## AGR files

| Subject | Question |
|---|---|
| `STATE_GRAPH`, `OVERRIDE`, `FUNCTION_ID` | Meaning |

## AI states

| Subject | Question |
|---|---|
| `Gravity`, `Vertical_velocity` | Meaning. The loader stores them. The AI code that moves the entity uses a fixed gravity and does not read them. |
| `Damage_Type` | Does the reaction of the tank use it? What does the extra call for `Flame` change in the picture of the player? |
| `RespawnDistance` | Default value when the entry is absent. Probably 0. |
| Distance of drawing | An entity also stops completely beyond a distance from the camera that depends on its size. Exact meaning of the size. |
| Conversation scripts | Exact effect of `CameraView`, `CameraRange`, `NoLook`, `ReverseTab` and `FaceHeight`. How are the animation numbers assigned? The mark of a field in a text. Which branch does the game use if two have the same number (`c9_danny.scr`)? |
| `demo1.scr` to `demo4.scr` | Format. Binary, probably the recorded input of the demos. |

## Other nodes

| Subject | Question |
|---|---|
| Camera fields | Units of `HorizontalFOV` and `VerticalFOV`. |
| Water geometry | How does the game make the geometry of `c6PS2Water`? |

## Meshes

| Subject | Question |
|---|---|
| `NumberTexCoords` | Purpose. Some meshes have 2, 3 or 4. Each batch has only one texture coordinate UNPACK. |

## MSH geometry

| Subject | Question |
|---|---|
| MSCAL address | Does the address of MSCAL select the VU program? It is 0 in the example. |

## Textures

| Subject | Question |
|---|---|
| PXT names | Source of the eight-digit names. |

## Texture node

| Subject | Question |
|---|---|
| `Format` 22 | Meaning. It is outside the name table. |
| `TotalGsMem` | Unit. 36 for a T8 texture of 64 × 64. |
| `MipGsOffset` | Unit and use. 4 for level 0 in the example. |
| `Refresh`, `IsManaged` | Effect on the game. They follow `IsHighlight`. |
| Flipbook start | Value of the global start time `t0`. |

## Shaders

| Subject | Question |
|---|---|
| Shader colors | Does the game use `AmbientColor`, `Color`, `SpecularColor` and the other material values? |
| Alpha test | The alpha test values of the phases for 0x100 and 0x20. |
| `HighlightTexture`, `c6SpecularEnvNode` | How the game uses them. |

## Lighting and fog

| Subject | Question |
|---|---|
| Fog trigger distance | Is it from the camera or from the player? Does the game square `ActivationDistance`? |

## Particles

| Subject | Question |
|---|---|
| Emitters with `Rate` 0 | Which game code starts them? |

## Collision

| Subject | Question |
|---|---|
| Property 1 of type 5 | Does it have an effect? Only in `BOSS`. |
| Lava as ground | In which states of the player does type 5 act as ground? |
| `VariableSurface` slots | Slots above 3: the game stores the flag of slot `n` in slot `n mod 4`. No file uses them. |

## Sound

| Subject | Question |
|---|---|
| `unknown_12` of the sound lists | Meaning. The game stores it. No code that reads it was found. 0 in all files. |
| `priority` | Effect. The name is from an error message. No code that reads it after the load was found. 0 in all files. |
| Wait for the music in cutscenes | The game stops waiting after a limit. Is it 2 seconds? The game cuts the counter to a whole number in each update, so it possibly never reaches the limit. |
