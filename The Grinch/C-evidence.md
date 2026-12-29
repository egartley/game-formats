# Appendix C: Evidence

Addresses are in `SLUS_011.97`. File offset = address − 0x80010300 + 0x800.

## Conventions

| Fact | Source |
|---|---|
| Tick = 1/30 second | Streamed animations play one frame per tick and deliver 30 frames per second |
| Normal 0x4000 = 1.0, y points down | All polygons of the [collision](60-collision.md) have a unit normal. It is negative in y for a floor. |
| Angle 0x1000 = full turn | The sine and rotation functions use `angle & 0xFFF`: 0x80075D40, 0x80075380 |
| Scale 0x1000 = 1.0 | Unit matrix, for example at 0x80034BA4 |
| The axes are right-handed | The camera matrix is a product of rotations: 0x80074CD0, 0x800749F0. On the screen, x points right, y down and z away from the camera. |

## Disc

| Subject | Address |
|---|---|
| File table | 0x800839E4 |
| Image table | 0x80083C1C |
| Conversion of the tables at the start | 0x80070504 |
| Start of a music track. The drive mode 0x4A is single speed, 75 sectors in each second. | 0x80064BF0, 0x80064CAC |
| Screens at the start, level numbers 53, 54, 55 | 0x8001185C |
| Use of the image table | 0x80069148 |
| Lengths of music groups and tracks | 0x80085790, 0x800857A0 |

| Check | Result |
|---|---|
| Sizes in the file table are the sizes of the archives | 41 of 41 archives, all different |
| Sum of the music groups is the size of the file | 57208 sectors |
| The image table agrees with the files in alphabetical order on the disc | 8 of 8 images |

## BZZ archive

| Subject | Address |
|---|---|
| Archive loader | 0x8006A840 |
| LZSS | 0x8006D7A0 |
| Checksum function | 0x8006926C |
| Checksum comparison | 0x8006AAD4, 0x8006AC44 |
| Load again after an error | 0x800120B0, 0x8006D674, 0x8006D710, 0x8006D74C |
| `compressed`: test for member 4, for speech | 0x8006B35C, 0x8006B510 |
| `reservation`: start of member 3 | 0x8006ABC0, 0x8006AD1C |
| LZSS: limit, lengths | 0x8006D814, 0x8006D844 |
| Language setting | 0x80010093 |

| Check | Result |
|---|---|
| Checksum is correct | 41 of 41 files |
| `padded_size` is `packed_size` rounded up to 0x800 | 263 of 263 members |
| Padding after a member is zero | 263 of 263 members |
| `packed_size` is a multiple of 4 | 263 of 263 members |
| The LZSS stream ends at most 3 bytes before `packed_size` | 263 of 263 members |
| The last token is missing or not complete | 65 of 263 members |
| Method 0x0B | 263 of 263 members |
| `reservation` is more than the size of member 1 | 41 of 41 files |
| File ends after the last member | 40 of 41 files; `MGBB01` has zeros after it |
| Type B is the same as type 6 | 20 of 20 files |
| Types 5 to A are all different | 19 of 20 files. In `CCMCCAVE` they are all the same. |

The language names come from the text, which uses the same language setting. Nobody has listened to the speech.

## Level script

| Subject | Address |
|---|---|
| Interpreter | 0x8006AD6C |
| Group table | 0x8008E398 |
| Group 3A | 0x8006C184 |
| Group 20 | 0x8006B894 |
| Group 22, op table | 0x8006B5F8, 0x8008E528 |
| Object groups, op table | 0x8006C508, 0x8008E678 |
| Test for a world model | 0x8006B6E0 |
| Behavior ops | 0x800699D0 |
| Links, search of the linked object | 0x800692CC, 0x800282AC |
| Type 03: loads the image in L[140] | 0x8001DAD0, 0x800690D8 |
| Update of types 02, 03, 04, 0A | 0x8001DBB8, 0x8001D484, 0x8001E40C, 0x8001F4C0 |
| Update of types 10, 14, 1F, 21, 23 | 0x8001F1FC, 0x8001E6B4, 0x8001F3B0, 0x8001E82C, 0x8001F37C |
| Empty update function, types 01, 05, 08 and others | 0x8001F6FC |
| Mirror: objects in the box, reflection | 0x8001F4D0, 0x8005E35C |
| Change of the collision box, flags of op 61 | 0x8002364C, 0x8004D764 |
| Object becomes a child after a landing (`flags_0` 8) | 0x80033990, 0x8001B80C |
| Float on an object (`flags_0` 100000, 800000) | 0x80019E94 |
| Stop at a surface (`flags_2` 80, 800000) | 0x80034494, 0x800345C0 |
| No collision (`flags_2` 2000) | 0x80034988 |
| Ops 38 and 42 of a section: only the low byte of 38 is read | 0x800147E4 |
| The u16 of op 2A is only written | 0x8006C34C, 0x8004E82C |
| Start pose | 0x8005678C, 0x8001FBC8 |
| Object matrix | 0x80021050 |
| Object update by type, function table | 0x80014800, 0x80083C5C |
| Zones | 0x80022410 |
| Water tint | 0x80012F0C |
| Player flags | 0x8006D198 |
| State loader | 0x8006CE04 |
| Transition loader | 0x8006CFD0 |
| Animation playback | 0x80056F9C |
| Start of a state: speed, jump, jump to an object, first transition of a hit | 0x8001FBC8, 0x80020A84, 0x80020608, 0x8001FD78 |
| Update of an object with states | 0x800150DC |
| Turn to an object, follow a path, stay near a path | 0x80015C84, 0x80017DF8, 0x80054D70 |
| Wanted speed: side, hover, forward, up, swing | 0x80016084, 0x80016100, 0x80016248, 0x80017B14, 0x800187D8 |
| Stick control, swim | 0x80017204, 0x800169E4 |
| Speed in the air | 0x800352B4 |
| Factor 2 of the wanted speed | 0x8008FB48, set at 0x8001198C |
| Attack: contact, sphere and line, damage | 0x800195FC, 0x8001BB10, 0x800157BC |
| State flag 4 (`flags_0`) | 0x8001C498, 0x8001D938 |
| State flag 20000 (`flags_1`) | 0x80018490 |
| State flag 400000 (`flags_2`) | 0x800561DC |
| State flag 400000 (`flags_1`) | 0x8003532C, 0x80030474 |
| Play flags | 0x80056F9C. Flag 40: 0x80020264. Flag 80 replaces the others: 0x80057130. |
| Bounce: state flag 10000000 (`flags_0`) | 0x800349F4, 0x80034370 |
| Attack by a carried object: state flag 20000 (`flags_0`) | 0x8001BE48 |
| State flags 40, 800, 1000, 4000 (`flags_2`) | 0x8001826C, 0x80016914, 0x8001679C, 0x80019438 |
| Pick up: state flags 40000, 80000, 100000 (`flags_2`) | 0x800213E0, 0x8001C578, 0x8002130C |
| State flag 200 (`flags_1`) | 0x8004F5A8 |

| Check | Result |
|---|---|
| Script is read to its end code without an error | 41 of 41 scripts |
| The two groups 3A are equal | 41 of 41 scripts |
| Resource ids are unique | 41 of 41 scripts |
| Depth bias of a world section is 0 | 77 of 79 sections |
| Op 42 of a world section is 1 | 79 of 79 sections |
| Op 15 is 2. No instruction reads the byte in the object. | 3957 of 3957 objects that have it |
| `flags` of a collision box (op 61) are 0 | 1872 of 1902 boxes; 24 have 2, 6 have 1 |
| Object flags that no file uses | `flags_0` 20, 80000, 100000, 800000; `flags_1` 2, 100, 2000; `flags_2` 2000 |
| Height of a jump, calculated tick by tick with gravity 10 | At most 2% from the stored height, 7 heights from 50 to 1000 |
| Object positions fit in s16 | 1832 of 1832 placed objects |
| "Not used" fields of a state are zero, and the loader does not copy them | 7228 of 7228 states, offsets 0x06, 0x0A, 0x0E, 0x2E |
| State flags that no file uses | `flags_0` 20, 40, 20000, 100000, 10000000; `flags_1` 2, 40, 200, 400, 40000, 800000; `flags_2` 20, 40, 100, 800, 1000, 4000, 20000, 40000, 80000, 100000 and all bits that the pages about states do not name |
| No code tests flag 1 in `flags_1` of a state | Search for all tests of the flag words |

## Behavior

| Subject | Address |
|---|---|
| Loader of the ops 4D to 60 | 0x800699D0 |
| Interpreter | 0x8002C540 |
| Conditions, table of 79 | 0x80083D30 |
| Conditions 14, 46, 48; object conditions 08, 09 | 0x8004AF04, 0x8004B458, 0x8004B598; 0x8004E4F4, 0x8004E530 |
| Push directions, progress (actions 51, 88) | 0x8004D53C, 0x800608AC |
| Actions, table of 139 | 0x80083E6C |
| Object conditions, table of 14 | 0x80084098 |
| Object actions, table of 31 | 0x800840D0 |
| Compound action (op 56) | 0x8002920C. With 80000000: flags 1000, 2000, 100000 at 0x80029838, 0x8002987C, 0x800299A8. Flag 2: 0x8002A550. |
| Control bit 40 | 0x8002D704, 0x8002D11C, 0x8002D030 |
| Object test (op 57) | 0x80028AC8. Type 84000000 has no test: 0x80028C38. Flag 40: 0x80029040. |
| Controller test (op 58) | 0x8002CA60 |
| Button configuration | 0x80066D80 |
| Analog stick to directions | 0x80067104 |
| Frame effect (op 5E) | 0x8002B690 |
| Camera command (op 5F) | 0x8002AD28 |
| Camera update, selection of the mode | 0x8004F40C, 0x800501A8 |
| Camera modes: angle, path, follow | 0x800505E4, 0x80052A18, 0x80050ADC |
| Follow values: defaults | 0x80050934 |
| Paths: selection by a camera, by a state, creation of the points | 0x800528CC, 0x80017EAC, 0x80015358 |
| Permission to turn the camera | 0x8005122C |
| Surface mark | 0x8002C03C |
| Sound at a frame (op 60) | 0x8002C4C4 |
| Events | 0x8001FBC8 |
| Object references | 0x800282AC. Active player 0x8008FA2C, other player 0x8008FA30, player 1 0x8008FAF4, player 2 0x8008FB08. |
| Start and stop of a sound | 0x80065948 |
| Particle emitter (action 76) | 0x80024D80 |
| Race clock | 0x800644D8 |
| Snowfall | 0x80023D2C |
| Level variables, saved variables | 0x8009529C, 0x80010058 |
| Clear the saved variables, keep the settings | 0x800115F4, 0x8001166C |
| Commands for the memory card (L[41]) | 0x800110DC |
| Black bars, G[70] | 0x8005D710 |
| Demo (G[50]), second controller (G[60]) | 0x8006C15C, 0x800677E8 |
| Items on the screen (G[83]), countdown (G[91]), hearts (G[149]) | 0x800614C0, 0x80061B0C, 0x80062568 |
| Gadgets: selection, built gadgets | 0x8005F6C4, 0x80063F28 |
| Selected gadget and `status_2` 2000 | 0x80060E44 |
| Direction of a projectile, G[73] bit 4 | 0x8001DEFC |
| Look-around view: start test, end | 0x8004F7F0, 0x8004F160 |
| Condition for G[179] | 0x8006080C |

| Check | Result |
|---|---|
| All condition and action numbers in the files are in the tables | 41 of 41 scripts |
| All lists can be read as rules | 9895 of 9895 lists |

## Graphics

| Subject | Address |
|---|---|
| Texture loader | 0x80069004 |
| Transparent colors | 0x80068E44 |
| Fog rows | 0x80068E8C, mix without a limit 0x80078DF8 |
| Load of an archive without a clear of the texture area | 0x8006D728 |
| Clear of the screen area only (x from 512) | 0x8006D574 |
| Load of the three screens at the start | 0x8001185C |
| World model renderer | 0x80058460 |
| Octree node visibility | 0x800586A4 |
| Leaf, near and far lists | 0x80058808 |
| Polygon distance, texture and fog tests | 0x80058AB0, 0x80058E70 |
| End distance of the fog, near and far | 0x80058868, 0x800588D0 |
| World quad: second triangle, flag 0200 | 0x80058DD4, 0x80058CA4 |
| Division: conditions, limit of 96, polygons | 0x80058B0C, 0x80058B18, 0x8005AFE4 |
| Object quad: second triangle, flag 2000 | 0x8005A07C |
| Polygon flags 0100 and 8000: no test in the renderers | 0x80058460 to 0x8005C4E0 |
| Distances with a zoom, bias of 128 | 0x80059AD0, 0x80059A70 |
| Polygon division | 0x80059298 |
| Portals | 0x80059078 |
| Draw distances of an object | 0x80059AF0 |
| Object model renderer | 0x80059E9C |
| Vertex groups and joints | 0x80057680 |
| Alternative model by distance | 0x800133D8 |
| Shadow | 0x8005CAA0 |
| Sprite picture | 0x8005EAA8 |
| Semi-transparent pictures: bit 3 of `flags`, GPU command 0x2C or 0x2E | 0x800279F0, 0x8005D598 |
| Sprite animation loader | 0x8006B7F4 |
| Sprite animation playback | 0x80027B64 |
| Picture and position of a sprite object | 0x80027934 |
| Animated texture: positions, copy in video memory (GPU command 0x80) | 0x80027A44, 0x8005D288 |
| Particles | 0x80024B88 to 0x80027000 |
| Emitter defaults | 0x80024BC4 |
| Emitter settings | 0x80024D80 |
| Emitter of an object, 0 if there is none | 0x80024B88 |
| Emission, movement and drawing of particles | 0x800258A4, 0x800265E0 |
| Free particles: list of 120, oldest particle | 0x80024BC4, 0x800255FC |
| Emitter setting 13 (0x92 of the emitter): no read | 0x80024638 to 0x800270B8 |
| Sky | 0x8005980C, 0x8001DB3C |

| Check | Result |
|---|---|
| Bounding box of a world model is equal to its vertices | 70 of 71 sections in level archives; 1 unit difference in `WDCA01` |
| All polygon indexes in the lists are correct | 79 of 79 sections |
| Near polygons in `always_count` have flag 2000, the others do not | All |
| Object models end at their size | 1838 of 1838 models |
| Sprites end at their size | 510 of 510 sprites |
| Polygons whose image is not loaded are in the target of an animated texture, with the same color table | 2743 of 2743 polygons |
| Targets of animated textures that a polygon uses | 144 of 144 objects of types 02 and 14 |
| Pictures in the sprite of an animated texture have the same size | 144 of 144 objects |
| Near image of a world polygon is a copy: the far image is also a copy | 74 of 583 polygons |
| Pictures with a blend mode other than 0 have bit 3 in `flags` | 1328 of 1328 pictures |
| Pictures with a value in `unknown_04` | 3687 of 10920 pictures, in 10 archives, one value for each archive |
| Pictures that are not empty are one whole loaded image | 10773 of 10773 pictures |
| Sprite animations use only pictures that the sprite has | 390 of 390 animations of objects with a sprite |

## Animation

| Subject | Address |
|---|---|
| Animation loader | 0x8006B754 |
| Frame decoder | 0x80055410 |
| Playback | 0x80056F9C |
| End frame | 0x80057204 |
| Node commands, op 600 | 0x80056570, 0x800566A4 |
| Node matrix | 0x80075AB0 |
| Stream playback | 0x80027650 |
| Empty data sectors | 0x80027340 |
| Buffer size, frame checksum | 0x800273AC, 0x80026FA4 |
| Table of stream lengths, u16[65] | 0x800857D4 |
| Audio channel of a stream | 0x80064DDC |

| Check | Result |
|---|---|
| Animations end at their size | 6171 of 6171 animations |
| Animations with `duration` 1 have one frame | 1313 of 1313 animations |
| Stream frame count and checksums are correct | 65 of 65 streams |
| Sum of the stream lengths is the size of the file | Yes |

## Sound, text and input

| Subject | Address |
|---|---|
| Tone loader | 0x800667F4 |
| Sound op 04 | 0x800654A8 |
| Volume and range | 0x80065620 |
| Start of a sound | 0x80065948 |
| Text interpreter, command table | 0x8006F074, 0x8008E7E4 |
| Automatic lines | 0x8006E9EC |
| Text movement slots | 0x8006E698 |
| Message object | 0x8007028C |
| Text in one frame | 0x8007047C |
| Button configurations, 4 × 14 | 0x80086088 |
| Characters of the 14 buttons, 14 × 3 | 0x800860C0 |
| Picture and width of each character | 0x80085DB0, 0x80085EB0 |
| Pictures with their own palette, for each font | 0x80085FB0, 0x80085FBC |
| Fonts and style palettes: load, draw | 0x8006E004, 0x8006E4CC |
| Recorded input | 0x800679A0 |
| Demo: start after 900 ticks, list of levels, use of op 47, end | 0x80012704, 0x8008F678, 0x8006C138, 0x800678E0 |
| Command 1C with more than 50 | 0x8006FC88, 0x8006EE90 |

| Check | Result |
|---|---|
| ADPCM blocks have a valid filter and shift; samples have an end flag | 2906 of 2906 samples |
| Texts can be read to the end command | 24247 of 24248 texts |
| The largest picture number is the number of pictures in the font on paper | 177 |

## Objects and physics

| Subject | Address |
|---|---|
| Object ops, range of the code | 0x8006C508 to 0x8006D28C |
| Alternative models | 0x8005690C |
| Projectile: damage, target, template at the hit | 0x8001E258, 0x8001DF74, 0x8001E2B0 |
| `surface_friction` | 0x80033B48 |
| `bounce` | 0x8003437C |
| Speed factor (action 58) | 0x80020664 |
| Reference node: attached objects, spawned objects | 0x8001B5FC, 0x80029DF0 |
| Collision with other objects | 0x8002DB30, 0x8002DFA4 |
| Collision shapes: calculation, search for near objects | 0x8002F784, 0x8002ED8C |
| Pool of collision shapes: first record, last record, free records | 0x8008F7BC, 0x8008F7B8, 0x8008F7C4 |
| Object flags, `flags_0`: 2, 800, 2000; 1000; 8000 | 0x80019DF8; 0x80012BF0; 0x80029470, 0x8002A9A4 |
| Object flags, `flags_0`: 200000; 01000000 | 0x80056FD4; 0x8001CBD0, 0x8001E378 |
| Object flags, `flags_1`: 8; 200; 400, 800 | 0x8005E25C, 0x8005E6DC; 0x800154D0; 0x80014400, 0x800151A8 |
| Object flags, `flags_1`: 10000, 40000; 80000; 200000 | 0x80019E40; 0x80059DF4, 0x8005A40C; 0x8005C624 |
| Object flags, `flags_1`: 400000; 800000; 01000000 | 0x8001B5CC; 0x80059D28; 0x8001B32C |
| Object flags, `flags_1`: 08000000; 10000000; 20000000; 40000000 | 0x80021F6C; 0x8001EB8C; 0x80059D94; 0x80014A14 |
| Object flags, `flags_2`: 1; 8; 10; 20, 40, 40000 | 0x8001B150; 0x8003FCE4; 0x80020AB8; 0x8005CE7C |
| Object flags, `flags_2`: 400; 800; 1000; 4000 | 0x8005E0DC, 0x8001F7B8; 0x80033BC0; 0x80017804; 0x800359D0, 0x80041EC8 |
| Object flags, `flags_2`: 10000; 20000; 200000; 01000000; 02000000 | 0x800323EC; 0x8001AFF0; 0x8005E020; 0x8002F41C; 0x8005C638 |
| Emitters whose particles hit objects | 0x800245B8 |
| Activity: 20; 2; 400; 1 | 0x8001324C; 0x800132A8; 0x80013410; 0x800136B8, 0x80014070 |
| Activity: 4, 8; 80; 10, 40 | 0x80013730, 0x80013D70; 0x80013FE4, 0x8005DFC4; 0x80014048, 0x800142C8 |
| Activity: 4000; 800; 1000, 2000 | 0x80014508; 0x80014588; 0x800148FC, 0x8005CEDC |
| Activity: `range` as the draw distance | 0x80059DA0 |
| Search for the zone of an object | 0x8002E848 |
| Object flags 400, 02000000, 40000000 (`flags_0`), 400000 (`flags_2`) | 0x8002FDB0, 0x800382D8, 0x80040C58, 0x80041200 |
| Status bits after a hit | 0x800338A4 |
| `status_0`: 8000, 10000, 400000 | 0x8001C69C, 0x80018B58, 0x8002ABA8 |
| `status_0`: 800000, 01000000 | 0x800169E4 |
| `status_0`: 10000000, 40000000, 80000000 | 0x800128B8, 0x80034478, 0x80015218 |
| Flags that the game clears in each tick | 0x8001CB90 |
| `status_1`: 4, 10, 20 | 0x80012BF0, 0x8001AEC8, 0x8001CC80 |
| `status_1`: 80, 2000, 8000, 10000 | 0x8001A13C, 0x8001F650, 0x800154A0, 0x800500DC |
| `status_1`: 01000000, 02000000, 40000000 | 0x80028758, 0x80028900, 0x800293BC |
| `status_2`: 2, 4, 10, 20, 80, 200 | 0x8003346C, 0x8003347C, 0x800203BC, 0x800149E4, 0x80029C48, 0x8001579C |
| `status_2`: 800, 10000, 20000, 40000 | 0x8004FCEC, 0x800163E4, 0x80019744, 0x80027538 |
| Type of the last hit | 0x80041FE8 |
| Movement and collision, range of the code | 0x80030000 to 0x80044200 |
| Caller of the movement function | 0x800192E4 |
| List of collision candidates, maximum 198 polygons | 0x80091F78 |
| Surface below an object | 0x80033A8C |

## Scene and effects

| Subject | Address |
|---|---|
| Group 05, empty function | 0x80065560 |
| Depth bias of the player in a section | 0x800147DC |
| Texture group 28 | 0x8006BC3C |
| Op 3C | 0x8006C358 |
| Op 3D | 0x8006C1E0 |
| Op 66 | 0x8006C2D8 |
| Values of the draw settings, in order | 0x8008FB9C, 0x8008FB98, 0x8008FA40, 0x8008FA48, 0x8008FADC, 0x8008FA44, 0x8008FA6C |
| Test of `press_buttons` | 0x80067444 |
| Test for polygon division | 0x80058B0C |
| Object drawing loop | 0x8005E068 |
| Selection of the renderer | 0x800597C8 |
| Projection distance | 0x80076850 |
| Depth bias in the depth list | 0x800593D0 |
| Vibration, setting | 0x80098CD8, 0x80010099 |
| Camera shake | 0x8004F294 |
| Fade: in and out, flash, end | 0x8005DC34, 0x8005DC60, 0x8005DE28 |
| Look-around view | 0x8004F554 |
| End of a streamed animation | 0x800270BC |
| Font: select, draw text on a model | 0x8004DC04, 0x8004EB08 |
| Path follower: allocate, follow, stay near | 0x80055284, 0x80017E60, 0x80054048 |
| Vibration: count down, send | 0x80066F50, 0x80067040 |
| Snowfall, range of the code | 0x80023D2C to 0x80023E2C |
| Sound pitch and repetition | 0x80065E64, table of semitones 0x80085858, 0x800668C8 |
| Sound flags 1000 and 2000: no effect | 0x800654A8 to 0x80066980 |
| Pan of a tone: copied, but not read again | 0x80066898, 0x8006645C |

## Collision

| Subject | Address |
|---|---|
| Script op 36 | 0x8006C090 |
| Header setup. It does not read `node_count`, `polygon_count` and the u16 at 0x1A. | 0x80035C70 |
| Pointers to the mesh in the file, to the header in memory | 0x8008FAC8, 0x8008F7CC |
| Leaf: read of the count and the indexes by movement, by a line query | 0x80043B30, 0x80042BE4 |
| Mark of a tested polygon | 0x80043B6C, 0x80042C4C |
| Octree point lookup | 0x8004202C |
| Movement: entry, polygon search, resolution | 0x800347F0, 0x800439F8, 0x80032BB0 |
| Movement: flag filter | 0x80043CAC |
| Movement: solver for the shape point, capsule, sphere, box | 0x80036378, 0x8003B0B4, 0x80038644, 0x8003F478 |
| Movement: test of one polygon with a point, capsule, sphere, box | 0x80035D00, 0x80039E98, 0x80036D98, 0x8003DBD4 |
| Movement: other objects, for a capsule, sphere, box | 0x8003ACCC, 0x8003824C, 0x8003F080 |
| Movement: selection of the shape | 0x80034930, 0x80034D64 |
| Movement: gravity | 0x80034B7C |
| Movement: move out of a polygon | 0x80032590 |
| Sphere of the camera | 0x8003F994 |
| Line query of the camera | 0x800513C4 |
| Line query of the shadows | 0x8005C79C |
| Points of the climb test, s16[4] each | 0x8008E244 |
| Line query, flag filter | 0x80042968, 0x80042C74 |
| Floor and ceiling limit | 0x80030524 |
| Friction: sum, state value | 0x80033B20, 0x800348A8 |
| Flag 1 | 0x80030380, 0x800309BC, 0x80031264 |
| Flag 8 | 0x80031B4C, 0x800320D4 |
| Flags 10 and 20: movement, camera | 0x8003641C, 0x80051444, middle of the polygon 0x8005166C |
| Flag 40: ground, slope | 0x80034110, 0x80034218 |
| Flag 80: test, change of the brightness, mix with the fade color, fade color black | 0x8005C92C, 0x8005E190, 0x8005A518, 0x8005DE98 |
| Flag 200 | 0x80035EC0, 0x80039FD0, 0x80036EA4, 0x8003DD4C |
| Script tests of flags and id | 0x8004E430, 0x8004E464 |
| Script changes of flags and friction | 0x8004E838, 0x8004E8AC, 0x8004E920 |

| Check | Result |
|---|---|
| All bytes of the mesh are used | 38 of 38 meshes |
| `node_count` = 1 + 8 × inner nodes | 38 of 38 meshes |
| `polygon_count` is correct | 38 of 38 meshes |
| No script tests a surface flag other than 10000 | 41 of 41 level scripts |
| `unknown_14` × smallest width is less than 33500 | 28381 of 28972 polygons, equal meshes counted once |
| `unknown_14` is 0 | 18 % of the polygons |
| `unknown_03` of the root is 0 | 27 of 38 meshes. The others have 0x3C, 0x4A, 0x5A, 0x6C, 0x75, 0x80 or 0xCD, possibly not initialized (guess). |
| `unknown_03` of all other nodes is 0 | 30359 of 30359 nodes |
| `unknown_02` of a surface is equal to `friction` | 398 of 404 surfaces |
| `unknown_06` of a surface is equal to `id` | 404 of 404 surfaces |
| Code that reads a "Not used" field: node `parent`, `unknown_03`; polygon `unknown_14`; surface `unknown_02`, `unknown_06` | None. All reads through the pointers to the mesh were followed, also with a different width. |
| Code that tests a surface flag of more than 8000 | None |
| Friction of a surface with flag 40 is less than 0x1000 | All surfaces with this flag |
| Vertices are at most 3 units from the plane | All but 19 of 36850 polygons, without the dummy meshes |
