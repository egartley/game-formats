# Appendix D: unknown

## Disc

| Subject | Question |
|---|---|
| `EXAUDIO.IRX` | What is different in this version of the audio driver? |
| `EXAUDVD.IRX`, `EXAUDCD.IRX` | The executable compares a value with 2 to select one of them. Which call of the system gives this value? |

## File list

| Subject | Question |
|---|---|
| `unknown_0C` | Purpose. The value is 1. The function that reads the file list does not read it. |

## EDB

| Subject | Question |
|---|---|
| Flag 10 in `flags` | Meaning. The flag is set in files such as `credits.edb`, `gameinfo.edb`, `hogwarts.edb`, `realm1a.edb` and `realm2a.edb`. It does not agree with the presence of records in a table. |
| Flag 20 in `flags` | Meaning. The flag is set in files such as `c06_r1a.edb`, `c18_r1b.edb` and `c25_r2a.edb`. It does not agree with the presence of records in a table. |
| `debug_start`, `debug_end` | Does the game read them? The purpose is a guess from the values: `debug_start` is the end of the file, and `debug_end` is larger. |
| Table at 0xBC | Name and contents. The code supports it, but the table is empty in all files. |
| `unknown_14` in a detail level | Purpose. The value is −1 in all levels. |

## Textures

| Subject | Question |
|---|---|
| Render flags 2, 4, 20, 100, 400, 800, 80000000 | Meaning. The functions that load, update and select a texture do not test them, and the functions that draw a mesh do not either. |
| Render flag 1 | Which effect does it have? The strips get a different blend formula, and the alpha test is off. Only `test_bch.edb` uses it. |
| Render flags 20000000, 40000000 | Which code reads them? The pixels agree with the guess in nearly all textures. |
| `color` | Which code reads it? It is the average color of the first image in most textures, but not in all. |
| `unknown_10`, `unknown_11`, `unknown_1E`, `unknown_22` | Are they two lists that are empty in all files? |

## Entities

| Subject | Question |
|---|---|
| Entity flag 80 | Meaning. Only the two meshes with cloth have it. |
| Entity flag 4000, strip flag 400 | What is the projected texture? The vector unit program draws the strips a second time, with texture coordinates from a matrix. |
| Entity flag 20000000 | Which meshes have it, and what is the order of the lists? |
| `area` | Formula. For a right-angled triangle with equal sides, it is 0.838 of the exact area. |
| `unknown_48` | Purpose. Only `test_bch.edb` has it. The data is an s32 with the value −1. |
| `unknown_10` in a zone entry | Purpose. The value is 10000.0 in all files. It looks like a distance. |
| Instance entity | Did an older version of the game draw it? The methods of the class do nothing. |
| Shapes: `unknown_01`, form 5 | Meaning. Only `realm4d.edb` has a shape of form 5. |
| `unknown_00` in a collision mesh | Is it a number of groups? It is different from `group_count` only in a few meshes. |
| Strip flag 800 | Meaning. |
| Cloth | Meaning of `unknown_04` in a point, and of the links |

## Maps

| Subject | Question |
|---|---|
| `mask` in a map and in a zone | Purpose. Large levels have a different bit for groups of zones. No code that reads the field was found. |
| Structures of `unknown_1C` (44 bytes) and `unknown_24` (76 bytes) | What are they? No code that reads them was found. The first could be a camera (two positions), the second a box. |
| Light | Meaning of the fields. Only `test_dp.edb` has one. |
| `count_28` | What is in the array? The game allocates 24 bytes for each element. |
| `empty_list` and `unknown_28` in a zone | Purpose. The list is empty in all files. |
| `fog_method` | Difference between 1, 2 and 3. The code of the fog only tests for 0. |
| `unknown_14`, `unknown_30`, `unknown_34`, `unknown_3C` in the zone settings | Purpose |
| `unknown_00`, `render_flags` in a PortalPicture | Meaning. The function that draws the picture does not read them. |
| `unknown_10` in a placement | Purpose. The value is 0 in nearly all placements. |
| Placement flags 1, 2 and 4 | Meaning. Entities with detail levels nearly always have flag 1. Flag 4 sets an option in the collision test of a sphere. |
| `unknown_10`, `unknown_14`, `count_40` in a path | Purpose |
| Path values | Meaning of the bits other than 3 |
| `unknown_0C`, `unknown_10`, `unknown_14`, `unknown_18`, `flags` in a path point | Purpose. They probably depend on the object that uses the path. |
| Sound flags 2 and 80 | Meaning. Flag 80 occurs only with sounds of the kind 1B, flag 2 only with the kind 1A. The code that starts music does not use flag 80. |
| `unknown_18` in a sound | Meaning |
| Zone 22 of `realm1a.edb` | Why does it exist? It has no geometry, and no leaf of the zone tree leads to it. |

## Levels

| Subject | Question |
|---|---|
| Goals of minigames: flags 4, 8, 80, 200, 400 | Meaning. The display selects a different counter with flag 4. |
| Goals: flags 10, 20, 40 | What is the exact difference between the three counters? |
| `realm3c.edb` on the map screen | Why do the two reference points give a scale that is 8% different for x and z? In a played game, 98% of the visited cells are on the floor of the picture, so the effect is small. |
| Minigames with two maps | Which code selects 05000003 or 05000004? Is 05000004 the map for "Hard"? |

## Triggers

| Subject | Question |
|---|---|
| `unknown_02` in a trigger, `unknown_04` in a TriggerEntry | Meaning. No code that reads them was found. |
| Values 0 to 8, links and `flags` of most types | Meaning. The code of each type reads them in its own way. Only the types in [Trigger values](24-trigger-values.md) were studied, and some of their values are open. |
| Values 9 and 13 | Meaning. The type 41000051 uses the value 9 if it is from 20000044 to 2000004B. No code that reads the value 13 was found. |
| Option 100 | It sets a flag in the object. What does the flag do? |
| Option 200 | The code of several types hides the object at first. What makes it appear? |
| Option 4 and value 12 | Which table has the handlers? |
| Distance without option 2 | Where is the setting of the level? |
| `unknown_04` in a ScriptEntry | Meaning. It could be the number of the trigger in an earlier list (guess). |
| `unknown_21` in a TriggerScript | Meaning |
| Hashcodes 50000007, 50000008, 50000009 | They are in some triggers, but the code that creates rewards ignores them. Which code reads them? |
| Hashcodes 5100000C, 51000015 | They are in many triggers, but not in the table of gem groups. Did they have a different effect in an older version? |
| Triggers 41000024 without an event | Four of them have a 55xxxxxx that is not in their script: two in `hogwarts.edb`, one each in `realm1a.edb` and `realm1c.edb`. Are they errors? |
| Monitor | Links 0 to 7 can lead to a character. What does the character do with the numbers? This depends on its own script. |
| Instructions 2C, 2D, 84, 96, B2, B4 | Meaning of the values |
| Instructions 68 and B3 | Difference for a character. They set different flags. |
| Counter on the screen | Meaning of the kinds |
| Objectives and tasks | Meaning of each hashcode |

## Particles and swooshes

| Subject | Question |
|---|---|
| `unknown_38` | Purpose. It is 1 only in a system with an entity in `test_nb.edb` and `test_nb2.edb`. No code that reads it was found. |
| `unknown_DC` | Meaning. It is 0 in 138 systems, such as waterfalls. Only the kinds 1 and 3 read it, and systems with this value have kind 0. |
| Flag 80000 | Meaning. The game copies the upper half of `flags`, but no code that reads it was found. |
| Kinds 1, 3 and 5 | How do they move and draw the particles? Only two test files have kind 1. |
| `layer` and the groups of drawing | Which group does the game draw first? |
| Special classes | The exact movement of each class. What did 17000003 (`sgtbird.edb`) and 17000010 (`ineptune.edb`, `mutntwrm.edb`) mean? |
| `unknown_00` and `unknown_04` in a swoosh | Purpose. No code that reads them was found. |

## Collision

| Subject | Question |
|---|---|
| Triangle flag 4000 | Meaning. No code that tests it was found. It is set mostly on floors and walls of `realm3a.edb`, `realm3b.edb`, `realm3c.edb` and `realm1c.edb`. |
| Triangle flag 200 | Meaning. It is set exactly where flag 1 is set, in two old files. |
| Triangle flag 2 in a liquid | The game stores it for Spyro. Which code reads it? |
| Surface flags 4, 40, 80 | Names. Flag 40 starts the same state as flag 2 with another animation. Flag 80 works for one class of moving objects: which one? |
| Attachments 1 and 2 | Which tests ask for them? |
| `flags` of a shape | The kind of attack for each bit. Objects with the hashcode 10000005 use 8, 2000, 4000, 8000 and others. The bits 1 and 2 also change how the code calculates a capsule. |
| Hashcodes of shapes, except 10000002, 10000004 and 10000005 | Purpose |

## Movement and cameras

| Subject | Question |
|---|---|
| States with "(guess)" | Names. The pictures of the animations and the order of the states gave them, not the running game. |
| States 2, 3, 4, 36, 40, 50, 60, 75, 77, 104 of Spyro, and those of the other characters that are not in the tables | Meaning. Some have no code of their own or only stand. 75 leads to 34. |
| Numbers of the moves | Heights, lengths and speeds of jumps, glides and the charge are in the code. They were not studied: no file has them. |
| Event 1600003F, flag 4 | The exact movement of the camera in the time of the second value |
| Path 0B000042 | Is it for the point at which the camera looks, or for the player? |
| Class `Trigger_CameraSpecial` | It reads a path, the type 4100008A and a distance, for the camera 7. No entry in the table of types and no file has it. Left from an older version? |

## Skins

| Subject | Question |
|---|---|
| `unknown_08` | Purpose. It is 0x100 in one skin of `test_bch.edb`. |
| `unknown_4C` | Purpose. It leads to an offset of the bone numbers and a 0. No code that reads it was found. |
| `code` | How is it calculated? The game only compares it. |
| `unknown_04` in the vertex sets | Is it an index of the mesh in an earlier order? The code that adds the sets does not read it. |
| Bone numbers | Which part of the body does each number mean? |
| Box | Why are parts of some meshes outside? |
| Hashcodes of shapes | Names and use of each one. Two shapes have a hashcode that starts with FFFF. |
| Normals | Does vector unit 1 also use only the first bone? This is confirmed for vector unit 0. |

## Animations

| Subject | Question |
|---|---|
| `move`, movement flag 4000 | The code moves the origin with it. No file has the data, so this is not tested. |
| `unknown_04` in a shape | Meaning. The code gives it to the user of the shape, together with the byte of `active`. |
| `active` | Meaning of the values 10 and 40 |
| Tag 2, and tags 4 to 7 | The code reads tag 4, and gives it to the function that calculates the frame. No file has these tags. |
| Tag 3 | Which actions use it? Only three animations have it, in `blinky.edb` and `spyro.edb`. |
| Box | Why does it not fit in some animations? |
| `end_position` | Which animations have one more step, and which have the last frame? |
| Flags 100, 200, 400 and 8000 of a command | Meaning. The code of an object selects one of several transitions with the flags, and 8000 changes the repeat setting of this object. |
| `time` in scripts and commands | The unit. It is a number of frames (guess). |
| Mode 09000004 | Is it always the list for other cases? Most code uses this number. |
| Names of the modes and sets | Which hashcode is which state? |

## Scripts

| Subject | Question |
|---|---|
| `groups` and `group` | Purpose. Only three cutscenes in `c25_r2a.edb` and `cs_r1a01.edb` have the list, with two values 0. No code that reads it was found. |
| `channel_count` in a script | Why is it lower in some cutscenes? The game does not read it when it loads a script. |
| Script flag 2 | Meaning. The code sets a flag in the object, only together with flag 1. |
| Channel 100 | What does the color change? The code writes one value to a global color. |
| Channel 1000 | Meaning. The code gives three values to all parts of a model. |
| Entities in scripts of objects | Scripts with flag 0 have animations and also entities or particles. Who plays them? The default code of an object with an animation set ignores these commands. |
| Sound flags 8, 10, 80 and 20000 | Meaning. No code that reads them was found. |
| Light `flags`, `form` | Meaning. They are 0 in all files. |
| Events without a description | What does each one do? Most of them set a bit in the object, and the code of each type of object reads it. |
| Event 1600001D | Which state uses the parameter 5? |
| Names of the scripts | Which global hashcode is which script? |

## Spreadsheets, texts and fonts

| Subject | Question |
|---|---|
| `section` in a part | Why is the language divided by 2? The game does not read the field. |
| `unknown_0C` in a text | Purpose. It is 0xFFFFFFFF in all texts. |
| Text flags 100, 400 and 800, 1000 | Which platforms and regions are they? The names are a guess from the words in the texts. |
| Value 0x1900000 in the flags of 280000C8 | Meaning. No code that reads the bits was found. |
| Spreadsheets 14000001, 14000005, 14000007, 14000016, 1400001C | Purpose. No code uses them. |
| Spreadsheet 1400002A | Which object of `realm4d.edb` uses it? No code that reads it was found. |
| Spreadsheet 1400000A, table 2 | Which object uses it, and for what? |
| Enemies: `state`, `attacks`, `unknown_39`, and two columns of table 2 | Meaning of each bit, and of the values |
| Ball gadget, bosses, Jupiter | Meaning of most columns |
| Spreadsheets 14000025, 1400002B, 1400002C | Exact size of a row. Each file has one table with too few rows to confirm it. |
| Minigames: flags 40 to 400, tables 1 and 2 | Meaning |
| Generators: `values` | Which values of the new object do they set? |

## Screens

| Subject | Question |
|---|---|
| Power-ups: flag 1 | Meaning. Only the keychain has it. |
| Options 8 and 40 | Purpose. No code that reads them was found. |
| `value_2` 1 of the eggs in 61000023 | Purpose. No code that reads it was found. |
| `layer` | Does the game use it? The code copies it to the position of the item, but the order of the file already gives the order of drawing. |
| Bars of Blinky, Sgt. Byrd and Sparx | Which value of the character do they show? |
| `text` of an item with a `visual` | The game ignores it. Were the texts only forgotten in the file? |

## Sound

| Subject | Question |
|---|---|
| Flag 10 of a sound | Purpose. Many sounds have it. The audio driver does not read it. |
| Sounds in the list, but in no bank | Scripts and animations use a few of them, such as 1AF000E7 and 1AF001AE. Do they stay silent? The code shows no other source. |
| Names of the sounds | Which hashcode is which sound? The files have no names. |
| Short samples of 6 ms, such as in 1AF00006 | Are they a way to play nothing in some cases? The game selects one of the samples at random. |
| Sound list | Why do a few records differ from the banks in `kind`, `streamed` or `duration`? The list was probably made at a different time. |
