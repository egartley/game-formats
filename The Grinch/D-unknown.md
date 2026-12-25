# Appendix D: Unknown

## Disc

| Subject | Question |
|---|---|
| `LS.TIM` | It is not in the image table. Is it used? |
| Level codes | Names of the levels that have no name in Appendix A |

## BZZ archive

| Subject | Question |
|---|---|
| Member type A | Which language is it? |

## Level script

| Subject | Question |
|---|---|
| Scene settings, pool 0x1C | What are the records of 0xA0 bytes? |
| Object types 03, 04, 0A, 1F, 23 | Purpose |
| Object flags | All flags that are not in the table |
| Zone flag 100 (`flags_0`) | Purpose. In 4 zones. |
| Activity | All flags that are not in the table |
| State flag 1 (`flags_1`) | Purpose. In 158 states. The code that moves objects does not read it. |
| Play flag 40 | Purpose |

## Behavior

| Subject | Question |
|---|---|
| Camera flag 80000 | Purpose. Flag 40000000 of the [camera command](35-camera.md) sets it. No file uses it. |
| Paths of `WRSX01` | States use path 87. What are 88, 89 and 91 for? |
| Camera path 272 | A command in `MGPR01` uses it, but the archive does not have it. Why? |
| Op 5E | Flags 4, 8, 20, 80, 200, 400, 1000, 20000. No file uses them. |
| Actions 65, 70 | Is the effect a trail or a beam? |
| Action 88 | Meaning of the total |
| Action 51, condition 42 | Meaning of the bits |
| Status words | Meaning of most bits of `status_0`, `status_1`, `status_2` |
| Variables | Meaning of all other variables |

## Graphics

| Subject | Question |
|---|---|
| Polygon flags 0100 (world) and 8000 (object) | Purpose |
| Portal `unknown_00` | Purpose |
| Picture `flags`, `unknown_04` | Purpose of bit 0 and of `unknown_04`. Is bit 3 the semi-transparent flag? |
| Emitter setting 13 | Purpose |
| [Missing images](40-textures.md#missing-images) | Why did the build of the game omit them? |
| Clear color | Which color is visible behind an open part of a sky? |

## Animation

| Subject | Question |
|---|---|
| `unknown_00` | Purpose of the value 0x50 |
| Op 600 | Which event is it? No file uses it. |

## Sound

| Subject | Question |
|---|---|
| Sound flags 1000, 2000 | Purpose |
| Member type A | See [BZZ archive](#bzz-archive) |

## Text

| Subject | Question |
|---|---|
| Command 10 | Meaning of the flags |
| Command 1C | Effect of values more than 50 |
| Command 19 | Purpose of the layer |
| Fonts | Which code selects the font of template 104? |

## Collision

| Subject | Question |
|---|---|
| Node `unknown_03` | Values in 11 roots: 0x3C, 0x4A, 0x5A, 0x6C, 0x75, 0x80, 0xCD. The game does not read them. Possibly not initialized (guess). |
| Polygon `unknown_14` | 519 different values. The game does not read them. Which measure is it? |
| Surface `unknown_02` | The game does not read it. Different from `friction` in `WDOPP01`, `CCWFCA`, `WFCA01`, `WLCC01`, `WRSX01`, `WVCH01`, one surface each. |
| Surface `unknown_06` | The game does not read it |
| Flags 20000, 80000 | The code and the scripts do not test them. What did the build tool mean? |
| Shade | How does the brightness value change the colors? |
| `MGPR01`, `WDIPP01` | 28 polygons in each are in many more leaves than they touch |
