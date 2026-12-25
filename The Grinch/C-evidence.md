# Appendix C: Evidence

Addresses are in `SLUS_011.97`. File offset = address − 0x80010300 + 0x800.

## Conventions

| Fact | Source |
|---|---|
| Tick = 1/30 second | Streamed animations play one frame per tick and deliver 30 frames per second |

## Disc

| Subject | Address |
|---|---|
| File table | 0x800839E4 |
| Image table | 0x80083C1C |
| Conversion of the tables at the start | 0x80070504 |
| Start of a music track | 0x80064BF0 |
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
| Language setting | 0x80010093 |

| Check | Result |
|---|---|
| Checksum is correct | 41 of 41 files |
| `padded_size` is `packed_size` rounded up to 0x800 | 263 of 263 members |
| Padding after a member is zero | 263 of 263 members |
| File ends after the last member | 40 of 41 files; `MGBB01` has zeros after it |
| Type B is the same as type 6 | 20 of 20 files |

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
| Links | 0x800692CC |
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
| State flag 4 | 0x8001C498, 0x8001D938 |
| State flag 20000 | 0x80018490 |
| State flag 400000 | 0x800561DC |

| Check | Result |
|---|---|
| Script is read to its end code without an error | 41 of 41 scripts |
| The two groups 3A are equal | 41 of 41 scripts |
| Resource ids are unique | 41 of 41 scripts |
| Depth bias of a world section is 0 | 77 of 79 sections |
| Height of a jump, calculated tick by tick with gravity 10 | At most 2% from the stored height, 7 heights from 50 to 1000 |
| Object positions fit in s16 | 1832 of 1832 placed objects |
| "Not used" fields of a state are zero | 7228 of 7228 states, offsets 0x06, 0x0A, 0x0E, 0x2E |

## Behavior

| Subject | Address |
|---|---|
| Loader of the ops 4D to 60 | 0x800699D0 |
| Interpreter | 0x8002C540 |
| Conditions, table of 79 | 0x80083D30 |
| Actions, table of 139 | 0x80083E6C |
| Object conditions, table of 14 | 0x80084098 |
| Object actions, table of 31 | 0x800840D0 |
| Compound action (op 56) | 0x8002920C |
| Object test (op 57) | 0x80028AC8 |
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
| Object references | 0x800282AC |
| Start and stop of a sound | 0x80065948 |
| Particle emitter (action 76) | 0x80024D80 |
| Race clock | 0x800644D8 |
| Snowfall | 0x80023D2C |
| Level variables, saved variables | 0x8009529C, 0x80010058 |

| Check | Result |
|---|---|
| All condition and action numbers in the files are in the tables | 41 of 41 scripts |
| All lists can be read as rules | 9895 of 9895 lists |

## Graphics

| Subject | Address |
|---|---|
| Texture loader | 0x80069004 |
| Transparent colors | 0x80068E44 |
| Fog rows | 0x80068E8C |
| Load of an archive without a clear of the texture area | 0x8006D728 |
| Clear of the screen area only (x from 512) | 0x8006D574 |
| Load of the three screens at the start | 0x8001185C |
| World model renderer | 0x80058460 |
| Octree node visibility | 0x800586A4 |
| Leaf, near and far lists | 0x80058808 |
| Polygon distance, texture and fog tests | 0x80058AB0, 0x80058E70 |
| Polygon division | 0x80059298 |
| Portals | 0x80059078 |
| Draw distances of an object | 0x80059AF0 |
| Object model renderer | 0x80059E9C |
| Vertex groups and joints | 0x80057680 |
| Alternative model by distance | 0x800133D8 |
| Shadow | 0x8005CAA0 |
| Sprite picture | 0x8005EAA8 |
| Sprite animation loader | 0x8006B7F4 |
| Sprite animation playback | 0x80027B64 |
| Picture and position of a sprite object | 0x80027934 |
| Particles | 0x80024B88 to 0x80027000 |
| Emitter defaults | 0x80024BC4 |
| Emitter settings | 0x80024D80 |
| Sky | 0x8005980C, 0x8001DB3C |

| Check | Result |
|---|---|
| Bounding box of a world model is equal to its vertices | 70 of 71 sections in level archives; 1 unit difference in `WDCA01` |
| All polygon indexes in the lists are correct | 79 of 79 sections |
| Near polygons in `always_count` have flag 2000, the others do not | All |
| Object models end at their size | 1838 of 1838 models |
| Sprites end at their size | 510 of 510 sprites |
| Position of a missing image and of its color table is free | 2743 of 2743 polygons |
| World polygons without a near image also have no far image | 74 of 583 polygons |
| Pictures with a blend mode other than 0 have bit 3 in `flags` | 1328 of 1328 pictures |
| Pictures that are not empty are one whole loaded image | 10773 of 10773 pictures |
| Sprite animations use only pictures that the sprite has | 390 of 390 animations of objects with a sprite |

## Animation

| Subject | Address |
|---|---|
| Animation loader | 0x8006B754 |
| Frame decoder | 0x80055410 |
| Playback | 0x80056F9C |
| End frame | 0x80057204 |
| Node matrix | 0x80075AB0 |
| Stream playback | 0x80027650 |
| Empty data sectors | 0x80027340 |
| Table of stream lengths, u16[65] | 0x800857D4 |
| Audio channel of a stream | 0x80064DDC |

| Check | Result |
|---|---|
| Animations end at their size | 6171 of 6171 animations |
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
| `bounce` (guess) | 0x8003437C |
| Speed factor (action 58) | 0x80020664 |
| Reference node: attached objects, spawned objects | 0x8001B5FC, 0x80029DF0 |
| Collision with other objects | 0x8002DB30, 0x8002DFA4 |
| Status bits after a hit | 0x800338A4 |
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
| Pool of 0xA0-byte records | 0x8002F784 |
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
| Trail effect | 0x8004EB08 |
| Snowfall, range of the code | 0x80023D2C to 0x80023E2C |
| Sound pitch and repetition | 0x80065E64 |

## Collision

| Subject | Address |
|---|---|
| Script op 36 | 0x8006C090 |
| Header setup | 0x80035C70 |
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
| Flags 10 and 20: movement, camera | 0x8003641C, 0x80051444 |
| Flag 40: ground, slope | 0x80034110, 0x80034218 |
| Flag 80: test, change of the brightness | 0x8005C92C, 0x8005E190 |
| Flag 200 | 0x80035EC0, 0x80039FD0, 0x80036EA4, 0x8003DD4C |
| Script tests of flags and id | 0x8004E430, 0x8004E464 |
| Script changes of flags and friction | 0x8004E838, 0x8004E8AC, 0x8004E920 |

| Check | Result |
|---|---|
| All bytes of the mesh are used | 38 of 38 meshes |
| `node_count` = 1 + 8 × inner nodes | 38 of 38 meshes |
| `polygon_count` is correct | 38 of 38 meshes |
| No script tests a surface flag other than 10000 | 41 of 41 level scripts |
| `unknown_14` × smallest width is less than 33500 | 28376 of 28966 polygons, without equal meshes |
| `unknown_14` is 0 | 18 % of the polygons |
| `unknown_03` of the root is 0 | 27 of 38 meshes |
| `unknown_02` of a surface is equal to `friction` | 398 of 404 surfaces |
| Vertices are at most 3 units from the plane | All but 19 of 36850 polygons, without the dummy meshes |
