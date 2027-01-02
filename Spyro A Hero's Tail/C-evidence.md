# Appendix C: evidence

The executable is `SLUS_208.84`. For its code and data, `file offset = address − 0x100000 + 0x1000`. The entry point is 0x00100008, and the register `gp` is 0x004FA9F0.

## File list

| Subject | Address |
|---|---|
| Opens a file list and adds it to the file manager | 0x003428D0 |
| Reads the file list: version, data files, names, entries | 0x003433D8 |
| Decryption loop for the names | 0x003436A0 |
| Loop that copies four locations | 0x003437E8 |
| Finds an entry by hashcode, in one file list | 0x00343A50 |
| Finds an entry by hashcode, in all file lists | 0x00342938 |
| Finds an entry by name, in one file list | 0x00343B38 |
| Sorts the entries by hashcode | 0x00343C88 |
| Path of the file list (string) | 0x004D9608 |

| Check | Result |
|---|---|
| `file_size` is the size of the file list | 1 of 1 |
| The entries end exactly at the name table | 1 of 1 |
| The decrypted name is a path in `x:\spyro\binary\_bin_ps2\` | 431 of 431 |
| The offset is a multiple of 0x800 | 431 of 431 |
| The next file starts at the next sector, and the last one ends in the last sector of the data file | 431 of 431 |
| All hashcodes are different | 431 of 431 |
| Type 0x01 files have the magic `MOEG`, and the same hashcode, version and base size as the entry. `test_sg.edb` is included. | 322 of 322 |
| MUSX files have the version of the entry, and the low 16 bits of its hashcode | 106 of 106 |
| MUSX files contain the size from the entry. `__musicdetails.sfx` and `eng__sounddetails.sfx` have 0 instead. | 104 of 106 |
| Other files have the hashcode `0x81000000 + i` | 3 of 3 |

## EDB

| Subject | Address |
|---|---|
| Finds the object of an EDB by hashcode, or creates it | 0x0034CE70 |
| After loading: first section, changes the size of the memory to `keep_end` | 0x0034CA88 |
| After loading another section: the same, and combines the masks of the sections | 0x0034C5E0 |
| Sets the addresses in all tables, selected by the mask | 0x0034AA68 |
| Clears the addresses when a section is removed | 0x0034AC08 |
| Sets the addresses in one table and creates the objects | 0x00344ED0 |
| Sets the addresses in one table without objects | 0x00345078 |
| Finds a record by hashcode or index | 0x00344C80 |
| Binary search in the records | 0x00344DC0 |
| Finds a record by type: gives the table and record size for each type | 0x0034B380 |
| Record size for each type | 0x0034B5E8 |
| Finds a reference | 0x0034B318 |
| Loads a section | 0x0034BE28 |
| Loads the sections in the `needs` lists, can remove those that no loaded section needs | 0x0034BB10 |
| Creates an object from its class | 0x00344B70 |
| Table of classes: function and class | 0x004FB8A0 |
| Creates the objects of the animated textures | 0x0034AFA0 |
| Updates the animated textures | 0x0034B1E8 |
| Looks for debug data. It always returns 0. | 0x0034C258 |
| Uses `debug_index` | 0x0034C2E8 |
| Debug page with the names of the tables ("Num AnimModes", "Num Swooshs") | 0x00356F58 |
| Selects the detail level without fading | 0x0037E498 |
| Selects the detail level with fading | 0x0037E5B8 |
| Blend value for flag 4 | 0x0037E7E0 |
| Draws an entity with its detail levels | 0x00363408 |
| Draws the split entities of a zone entity | 0x00347730 |
| Goes through the zones of a map | 0x0034EC40 |

The name of a class is in the type information of its method table. The second function in the table returns its address.

| Check | Result |
|---|---|
| `total_size` is the size of the file and equals `debug_start` | 322 of 322 |
| `flags` in the header equals `flags` in the file list | 322 of 322 |
| Flags 1, 2, 4, 8 and 40 agree with the tables of animations, entities, maps, scripts and fonts | 322 of 322 |
| The sections follow without gaps, from the base part to `total_size` | 322 of 322 |
| `keep_end` equals `end`, and the section lists are 0 | 543 of 543 sections |
| `types` has exactly the bits of the records and references in the section | 543 of 543 sections |
| The type byte of the hashcode is that of the table | 23828 of 23828 records |
| A local hashcode contains the index of its record | 23828 of 23828 records |
| `offset` is in the section of the record | 23828 of 23828 records |
| The hash tables and the order of the global records are correct | 2016 of 2016 tables |
| The tables, detail levels and lists fill the space before the first section, and the rest is 0 | 322 of 322 |
| The detail levels point to entity records, and the first one to its own record | 875 of 875 |
| The second block of an animation ends at the next data or at the end of the section | 3202 of 3202 |
| Width and height of a texture record equal those in the data | 6013 of 6013 |
| The zones and zone entities of the maps use each reference one time | 70 of 70 |

## Textures

| Subject | Address |
|---|---|
| Creates the texture object | 0x003DC640 |
| Connects a texture object with its record | 0x0039B278 |
| Calculates the registers from the texture and the render flags | 0x003DD410 |
| Writes the packets: copy of the palette and of each mipmap | 0x003DC9F0 |
| Writes the position in GS memory in the packets | 0x003DCF68 |
| Writes the header of a copy to the GS | 0x003F2ED8 |
| Mask for flag 8000 | 0x003DD1A8 |
| Movement and animation | 0x003DDB80 |
| Table of the GS pixel format for each `format`, u16 | 0x00440108 |
| Table of the size for each `format`, in units of 4 bits per pixel, u16 | 0x00440128 |
| Divisor of the movement, f32, 30000.0 | 0x004F9DC0 |

| Check | Result |
|---|---|
| The texture ends where the next data starts, or the rest of the section is 0 | 6013 of 6013 |
| The size of the packets agrees with `mip_count` and the palette, and the packets are 0 | 6013 of 6013 |
| The images follow without gaps, and the palette follows the last image | 6013 of 6013 |
| In the GS memory, each pixel is read from a position that was written | 6045 of 6045 mipmaps with 4 or 8 bits per pixel |
| A mipmap is a smaller version of the one before it. The largest mean difference is 4.4 of 255. | 199 of 199 |
| The list `animated_textures` has exactly the textures that move or have more than one frame | 6013 of 6013 |
| No alpha value in a palette is larger than 0x80 | 5846 of 5846 |
| `color` differs by less than 2 from the average of the pixels | 4649 of 6013 |
| Render flag 40000000 is set if more than 2% of the pixels are partly transparent | 794 of 794 |

## Entities

The addresses in micro memory are in units of 8 bytes, in the program that the packet at 0x00419060 loads.

| Subject | Address |
|---|---|
| Method table of `EXGeoEntity` | 0x004E4A10 |
| Method table of `EXGeoSplitEntity` | 0x004DC608 |
| Method table of `EXGeoInstanceEntity` | 0x004DC320 |
| Method table of `EXGeoMapZoneEntity` | 0x004DC578 |
| Draws a mesh: entity flags 1, 20, 400, 20000000, 40000000, 80000000, and the list | 0x003C8A60 |
| Selects the list and the key for sorting: `sort`, entity flag 2 | 0x003C9208 |
| Builds the packets for the strips: strip flags, blend modes, entity flags 10 and 1000 | 0x003C46D8 |
| Builds the packet with the state: entity flags 8, 800, 4000, 40000000 | 0x003C7468 |
| Sends the vertices | 0x003C6528 |
| Finds an extra block | 0x003C3E10 |
| Mixes two color sets | 0x003C6200 |
| Sends two blend shapes | 0x003C6A00 |
| Adds the vertex sets | 0x003C9E20 |
| Cloth: links, positions | 0x003A2710, 0x003A3160 |
| Random points on a mesh: order of the normal, entity flag 40 | 0x003C3E60 |
| Normals of the collision mesh | 0x003C4450 |
| Tests a ray with the collision mesh | 0x003C9A18 |
| Finds an attachment | 0x00345470 |
| Selects the entity for collision from the attachments 0 to 4 | 0x003365C8 |
| Finds a shape by its hashcode | 0x00363C18 |
| Draws the parts of a split entity, with and without the box tree | 0x00346D80, 0x00346C40 |
| Finds the parts at a position with the box tree | 0x00346F70 |
| Tests a ray with the sphere tree | 0x0034E2F0 |
| Vector unit program for most meshes (packet) | 0x00419060 |
| Vector unit program for entity flag 80000000 (packet) | 0x004220D0 |
| Micro memory: loop over the strip entries, bit 8000 | 0x07D |
| Micro memory: additional layer, strip flag 1 | 0x106 |
| Micro memory: lights, strip flag 2 | 0x19F |
| Micro memory: front side, bit 2000, strip flags 40 and 80 | 0x2A4, 0x031 |
| Micro memory: dynamic lights, strip flag 200 | 0x2CA, 0x022 |
| Micro memory: projected texture, strip flag 400 | 0x23A, 0x029 |
| Micro memory: environment map, render flags 10000, 40000, 80000 | 0x36C |

| Check | Result |
|---|---|
| All bytes of the entities belong to a known structure, or are 0 between two structures | 322 of 322 files |
| The strips end where the vertices start | 28519 of 28519 meshes |
| The indexes of the strips are smaller than `vertex_count` | 28519 of 28519 meshes |
| `textures` has exactly the textures of the strips, if entity flag 1 is not set | 28519 of 28519 meshes |
| `hidden_count`, `texture_changes` and `state_changes` agree with the strips | 28519 of 28519 meshes |
| Bit 8000 is set exactly after an entry with bit 4000 | 181065 of 181065 strips |
| A layer has the same indexes as the strip before it | 23633 of 23633 strips |
| The normals have a length of 127, and the last byte of a vertex is 0 | 28455 of 28455 meshes |
| The bounding box equals that of the used vertices | 28287 of 28455 meshes. It contains them in 99 others. |
| The radius equals the largest distance from the center to a used vertex | 28127 of 28455 meshes |
| Each collision triangle is the triangle at `entry` in the strips, with the same order of corners | 17938 of 17938 meshes |
| The triangles without the bits 1000 and 4000 are exactly those of the collision mesh | 17709 of 17709 meshes. `hogwarts.edb` and `test_bch.edb` are not in this count: bit 1000 is not always set there. |
| All triangles of strips with flag 100 have bit 1000 | 28518 of 28519 meshes. The exception is in `realm3b.edb`. |
| Meshes that are only for collision: the collision triangles are in the strip entries | 4095 of 4095 |
| The leaves of a box tree are the parts of the split entity | 1592 of 1592 |
| The boxes of the parts are in the box of the split entity | 6066 of 6066 |
| The first color set equals the colors in the strips | 2314 of 2314 meshes |
| The first blend shape is `vertices` | 268 of 268 meshes |
| The corners in the given order agree with the normals, in the first three strips of each mesh | 1343538 of 1357551 triangles |
| Textures are not mirrored if the axes are left-handed, in the same strips | 979909 of 1318055 triangles. Models often use a mirrored texture for one of their sides. |
| Letters on objects in `panel.edb` are readable with left-handed axes | Seen in a picture |

## Maps

| Subject | Address |
|---|---|
| Method table of `EXGeoMap`: set up after loading, zones | 0x0034EA00, 0x0034EC40 |
| Creates the run-time object: copies the settings of the zones and the placements | 0x00365B60, 0x00367118 |
| Matrix of a placement | 0x00350610 |
| Rotation matrix with a given order, order 6 | 0x003CD6A8, vector unit 0 program at 0x00418190 + 0x448 |
| Finds the zone of a position with the zone tree | 0x003508E0 |
| Finds the zones on a line | 0x00350998 |
| Goes through the portals from the zone of the camera: `hidden`, zone −1 | 0x00377200, 0x00366E68, 0x00377788 |
| Tests a portal: `distance`, `side` | 0x00376C78 |
| Draws the pictures of the portals | 0x0034FA08 |
| Draws a zone and its placements: placement flags 10 and 20, color sets and groups, entity flag 4 | 0x0034EDA0 |
| Color sequence, repeat modes | 0x0034F780, 0x0036C668 |
| Camera matrix for entity flag 4 | 0x003B1AD0 |
| Calculates the boxes of the box tree again | 0x0034E7D8 |
| Finds placements for collision in the box tree, flag 8 | 0x0034E528, 0x0034E680 |
| Collision tests of a map: line, sphere. They test entity flag 100. | 0x00364788, 0x00365068, 0x003655C0 |
| Fog | 0x003DA080 |
| Sky and background color | 0x00375978, 0x003756C0 |
| Sounds of the zone with the camera | 0x00366838 |
| Channel sounds: zones up to four portals away | 0x00378A40, 0x00378BA8, 0x00366368, 0x00366600 |
| Finds a path by its hashcode, or the nearest one | 0x0034FFE0, 0x0034FE90 |
| Reads a path value. Uses the speed of a point. | 0x00350D00, 0x0016F5C8 |

| Check | Result |
|---|---|
| All bytes of the maps belong to a known structure, or are 0 between two structures | 92 of 92 maps |
| The leaves of the zone tree are zones of the map | 92 of 92. In 91 of them, each zone is in a leaf. The exception is the first map of `realm1a.edb`. |
| The zone tree gives the zone that is stored in a sound | 1276 of 1276 |
| The zone tree gives the zone that is stored in a placement | 11773 of 12085 |
| The zone tree gives the own zone and the other zone on the two sides of a portal, as `side` says | 1124 of 1134. In none of the others, the two sides are exchanged. |
| Each portal is in the lists of both zones, or in one list if it leads to a different map | 606 of 606 |
| The portals of a zone are in its box | 642 of 642 zones with geometry |
| The box of a zone contains the box of its zone entity | 642 of 642 |
| `mask` of the map has exactly the bits of its zones | 92 of 92 |
| `channels` has exactly the bits of the ChannelSound array, and these sounds have flag 1 | 647 of 647 zones |
| The leaves of a box tree have the same placements and flags as the list, and the other nodes have all flags below them | 647 of 647 zones |
| The color groups agree with `color_group` in the placements | 92 of 92 |
| Flag 8 of a placement equals flag 100 of its entity | 12085 of 12085 |
| Flag 20 of a placement agrees with its color sequence | 12085 of 12085 |
| `distance` of the path points equals the length of the lines, and the box equals that of the points | 1701 of 1701 paths |
| The placed entities fit to the geometry of the zones | Seen in pictures of `realm1a.edb`, `realm4b.edb` and `mr1_blk.edb`. Not compared with the running game. |

## Levels of the game

| Subject | Address |
|---|---|
| Creates the objects of the minigames, then of the levels | 0x00184BF0, 0x00157400 |
| Static constructors, called from the last to the first | 0x00416638, list at 0x0044528C |
| Constructor of a level: takes the next index | 0x00105208 |
| Fields of a level object: realm, number, index, file, map | 0x8C, 0x90, 0xD0, 0xE4, 0xE8 |
| Virtual functions of a level: files, name, short name | 0x104, 0x10C, 0x114 of the table |
| Loads the files of a level, a list of files | 0x00105670, 0x00101BC0 |
| Finds a level by file and map | 0x00107498 |
| Selects the map of a level: intro map, objective at 0x12C of the object | 0x00105438 |
| Sets this objective: `realm1a`, `realm3a`, `realm2a` | 0x00125630, 0x00128520, 0x0013F490 |
| Stored state of the triggers of a level: row, fixed size at 0xCC of the object | 0x0010F778 |
| Set of a dragon egg (1 to 8) to its subtype | 0x0020EE18 |
| Name of a level, name of a realm | 0x00106C38, 0x00106CB0 |
| Picture of a level in the list of saved games | 0x001091A8 |
| Files and sound bank of a character | 0x00191DF0, 0x00191D78 |
| Name of a start point to its hashcode | 0x00106830, called at 0x00323924 |
| Map screen: kind 0 and 2, kind 1, shops | 0x0030D3B0, 0x0030D1E0, 0x0030D6B8 |
| Map screen: number of cells, cell of a position, sets the bit | 0x0030E418, 0x0030B768, 0x0030D998 |
| Goals of minigames: display, list on the pause screen | 0x002FB7F8, 0x002FC5B8, 0x002FF2E8 |
| Sets the goals of a minigame | 0x0016E7A8, 0x0016E9E8, 0x00173698, 0x00175990, 0x0017BBE0, 0x0017BFD8, 0x00180FB8, 0x001811E8, 0x001833F8, 0x00183628, 0x00183A10 |
| Menu of the minigames in the gallery | 0x00318128, 0x003181E8, 0x00318578 |
| Objectives: position of the bit, set, test | 0x00196078, 0x00195CF8, 0x00195EB8 |
| Tasks: position of the bits | 0x00196228 |
| Gem groups: index, number of gems, creates them | 0x002B0578, 0x002B0680, 0x002B01A0 |
| Divides a value into gems: in turn, largest gems | 0x002B0878, 0x002B0AF8 |
| Chests: value 25 | 0x0028F188, 0x002923D8 |
| Rewards: by chance and gems, objects | 0x0016DE00, 0x0022CA40 |
| Event 1600001D: finds it, reads the parameters, state | 0x002268A8, 0x00225E48, 0x002261F0 |
| Power-ups on the status screen | 0x003146C8 |

| Check | Result |
|---|---|
| The files and maps of the levels exist, and the lists of files too | 37 of 37 levels with a realm |
| Realm and number agree with the name of the file, such as `realm3b` and `mr2_sgt` | 37 of 37 |
| The name in the executable contains the name of the file, such as "(Realm3B)" | 37 of 37 |
| The value of a gem group is the sum of its gems | 9 of 9 |
| Textures and texts of the goals exist, and their types are in the table of triggers | 27 of 27 |
| The minigame has triggers of this type and subtype | 22 of 27. The others are reported by a gate or a nest. |
| Each level on the map screen has one entry of each kind | 15 of 15 |
| The scale of the map picture is the same for x and z, with an error of 2 units for each point | 14 of 15. The exception is `realm3c.edb`. |
| A file has the map 0500000A exactly if its level has an objective for the intro map | 62 of 62 |
| The shops of the level are in the map picture, on its transparent part | 37 of 37 |
| The files and texts of the minigame menu agree with the levels | 16 of 16 |
| The script of link 0 has an event 1600001D with the value 0 of the trigger 41000024 | 329 of 333 |

### Comparison with a played game

A game of SLUS-20884 with 40 dark gems, 81 light gems and 61 eggs, with 32 levels visited. It was played by a person, so it is independent of the code.

| Check | Result |
|---|---|
| Size of the row of trigger states = sum for the triggers of the map, or the fixed size | 32 of 32 levels |
| The first bit of each trigger is 1, which needs the correct order and number of bits of all triggers before it | All triggers of the 29 levels without a fixed size |
| Dark gems that are broken | 40 of 40 triggers, equal to the counter of the game |
| Dragon eggs of each subtype that are taken, against the counter of their set in this level | No contradiction |
| The egg of an egg thief is taken exactly if the counter of the set 1 is 1 | 10 of 10 levels with a thief |
| Number of cells of the map screen | 12020, equal to the space that the game reserves |
| Visited cells have floor of the map picture in them | 98% to 100% in 14 of 15 areas, and 43% to 63% of all cells. In `realm2c`, 68%, and 26% of all cells: the level is a group of islands in the sky. |
| The same, with the bits moved by 80 places | 28% to 76% |
| Each start point that the game has listed, by level index and trigger number, is a trigger 41000003 at the same position | 81 of 81, in the normal map or another map of the file |
| The five objectives that set an ability, and the ability | 5 of 5 |
| Tasks: the end condition is reached exactly if the task is done | 67 of 67. One more task needs the lock-pick, and was not compared. |

## Triggers

| Subject | Address |
|---|---|
| Trigger header, creates all triggers of a map | 0x00102D40, 0x0010F778, 0x0010FD30, 0x0010FC00 |
| Table of types, number of entries, search | 0x0043A650, 0x004FAD90, 0x0010E008 |
| Start of a trigger: type, values, options | 0x0010E708, 0x0010F4F8 |
| Option flags in a trigger | 0x0010E498, 0x0010E528, 0x0010EAE8, 0x0010EFA0, 0x0010ECA0, 0x0010EDD0, 0x0010F690 |
| Distance, creates and removes the object | 0x0010EC60, 0x0010EF38, 0x0010EF68, 0x0010DE68, 0x0010DD88, 0x0010EBC0 |
| Creates the object of a trigger | 0x0010E220 |
| Saved bits: space, load, save | 0x0010F6E8, 0x0010FCA0, 0x0010DBC8, 0x0010DC78 |
| Object of a link | 0x0010F038, 0x00116110 |
| Reads a trigger shape, tests a point in it | 0x0026A940, 0x002544A0, 0x00341698, 0x002882B8 |
| Model of an object: values 24 and 25, scale | 0x00209028 |
| Loads and unloads a level | 0x0026A550, 0x0026A590, 0x0026A670, 0x0026A720, 0x00269E70 |
| Chests, light gem, dark gem, gem | 0x00296440, 0x002A1EE8, 0x002A2BD8, 0x002A27C0, 0x002AE608 |
| Popup text, gates, switch, pad for a gadget | 0x00240CD0, 0x002ACD50, 0x002AD838, 0x00241C10, 0x002313E0 |
| Ball gate, birds, placements on paths, platform on a path | 0x001EE818, 0x001EEE58, 0x0028E480, 0x00121E70, 0x0022E0C8 |
| Character: start, each frame, wait conditions | 0x00226FA8, 0x00226E90, 0x002272A0, 0x00228A28 |
| Monitor: start, each frame, end | 0x00225290, 0x00225470, 0x00225570 |
| Trigger script: creates it, finds it, loads its header | 0x0020DC38, 0x0031B2A0, 0x0031B1B8 |
| Starts a function or an event, runs all functions | 0x0031B4A8, 0x0031B7F0, 0x0031B640, 0x0031CC10 |
| Variables, comparisons, operators | 0x0031B9E0, 0x0031BA28, 0x0031BB20, 0x0031BA68 |
| Instructions 02 to 3C | 0x0031BBA8 |
| Instructions 3D to B4 | 0x0020FD70, with functions from 0x0020DE88 to 0x0020FBA0 |
| Instructions of a character | 0x00228B00 to 0x00229570. The virtual functions 0x2CC to 0x3AC of its table. |
| Events 5, 6, 7 | 0x00227CE0 and 0x00227E34, 0x0020DD70, 0x00227AD8 and 0x002254DC |
| Variables 5 and 7 | 0x0020DDD0, 0x0020DD70 |

| Check | Result |
|---|---|
| `types` has exactly the types that the triggers use, and links are indexes of triggers | 92 of 92 maps |
| The types are in the table of the executable, with the rule for missing subtypes | 9458 of 9471 triggers. The others have 8 types that the game does not know. |
| The record of the value 24 exists | 7530 of 7603 triggers |
| The paths in the values 0 to 8 exist | 2357 of 2360 |
| All bytes of the block of the trigger scripts are explained, and the size of each script follows from its header | 264 of 264 scripts |
| Each script belongs to a trigger | 264 of 264 |
| The names of the functions for the events 0, 1, 5, 6 and 7 are those of the table | 347 of 347. Upper and lower case can differ. |
| All instructions are known, and jumps stay in their function | 10843 of 10843 |
| `if`, `switch` and `while` are complete and correctly nested | All 488 functions |
| Bytes `b`, `c` and `value` are 0 if the instruction does not read them | 10842 of 10843. The exception is in `test_ka.edb`. |
| Variables are less than `variable_count` | All, except two instructions in `test_pb.edb` |
| The hashcode in `value` has the type that the instruction needs | 1562 of 1565. The exceptions are in `realm4a.edb` and `test_ka.edb`. |

No trigger script was compared with the running game.

## Collision

| Subject | Address |
|---|---|
| Sets up a line test: kind of attachment, needed and excluded triangle flags | 0x00336ED0 |
| Sets up a vertical line test | 0x00336E60 |
| Line with the map, line with the objects, vertical line | 0x00376480, 0x00376528, 0x003765E8 |
| Line and vertical line with a collision mesh. Triangle flag 1 is in the second one. | 0x003C9A18, 0x003C9560 |
| Collects the entities near a moving object | 0x00346648, 0x003655C0 |
| Moving spheres with the triangles, writes the list of contacts | 0x00336CC0, 0x003B3B98 |
| Triangle flags of a line test | 0x003B4B18 |
| Surface flags of the texture of a contact | 0x00193910 |
| Uses both kinds of flags for the player: 4, 8, 10, 20, 40, 80, and the limit 0.8 | 0x00193968 |
| The same for other objects | 0x0019A1C8, 0x00326170 |
| Is the player on the ground | 0x0018CEF0 |
| Flag 2: climbing up of Spyro, Hunter, Blinky | 0x001C03F0, 0x001D5240, 0x001E6DE0 |
| Flag 8: Spyro, Hunter, Blinky | 0x001CA600, 0x001DC6B0, 0x001E9220 |
| Flag 10: height and depth of a liquid | 0x001ABFE8 |
| Flag 20: pushes an object away | 0x00154BF0, 0x00204EF8 |
| Flag 40: Blinky | 0x001EB5F8, 0x001EB640 |
| Flag 80: looks for an object of the class `Platform` | 0x001A99A0 |
| Flag 100: reflection of a moving object | 0x003A68B0 |
| Surface flags 1, 2, 20 | 0x001AAB38, 0x001D1870, 0x001E01D8 |
| Surface flag 4, 8, 40, 80, 8000 | 0x001D3260, 0x001AB7C0, 0x001E01D8, 0x0019A660, 0x0018C9C0 |
| Names of the attachments in a debug page | 0x00357ED4 |
| Shapes: all with a hashcode, one, test of two shapes | 0x00363D88, 0x00363C18, 0x00289C50 |
| Box, sphere, capsule of a shape | 0x00341C88, 0x00341A20, 0x00341A40 |
| Distance of a sphere to a capsule | 0x0028A1A0 |
| Attacks: bits of the shape and of the attack | 0x00194EC0 |
| Classes of the players: each sets its number | Spyro 0x001A72A8, Hunter 0x001D08D8, Sparx 0x001F6B20, Blinky 0x001DF2F0, Sgt. Byrd 0x001ED5F8, ball gadget 0x001FFCA8, Ember 0x00208188, Flame 0x002083A8 |

| Check | Result |
|---|---|
| The flags of the collision triangles are in the table | 22033 of 22033 meshes |
| Flag 1 is set exactly where flag 200 is set | 22033 of 22033 meshes |
| The flags of the textures are in the table | 6013 of 6013 textures, 42 are not 0 |
| The group of each triangle has a texture that exists | 22033 of 22033 meshes |
| Flag 10: the triangle is horizontal (y of the normal more than 0.95) | 12441 of 12515 triangles |
| Flag 8: the triangle is steep (y of the normal less than 0.3) | 2118 of 2380 triangles |
| Flag 40: the front side points down | 942 of 990 triangles |
| Surface flag 8000: the triangle is horizontal | 665 of 665 triangles |
| Flag 80 is in an entity of an object, not in a zone | 166 of 172 entities |
| Surface flag 1 is on ice, 2 on mud and dark water, 40 on lava | Seen in the textures |
| `index` of a shape counts the shapes with the same hashcode | 874 of 874 shapes |
| The sizes agree with the form, and the values that are not used are 0 | 874 of 874 shapes |
| Attachments have a collision mesh, or no vertices | 1490 of 1490, 5 have no vertices |
| Points on the floors of attachments of zones are less than 0.25 from a visible surface | 90% of 7992 points in 13 levels. 4% for the same points moved up by 3.0. |
| The collision agrees with the visible level | Seen in pictures of 6 levels |

## Movement and cameras

| Subject | Address |
|---|---|
| Class description: parent, name, size, function that creates it | `XItemPhysics` 0x004D6848, `XItemPhysicsPlayer` 0x0047A628, `XSEItemHandler_Camera` 0x004A2BD8 |
| Step of a normal object, of a player | 0x00325998, 0x00192840 |
| Gravity at the start | Normal 0x004F9604, Spyro 0x004F45A8, Blinky 0x004F56EC, Sgt. Byrd 0x004F5AB4. Hunter and Sparx in the code: 0x001D08D8, 0x001F6B20. |
| Sets the state of a player (object + 0x8B4) | 0x0018B1D0 |
| Calls the function of the state | Spyro 0x001A6BD8, Hunter 0x001D0578, Blinky 0x001DF038, Sgt. Byrd 0x001ED4B8 |
| Triangle flag 8 in the contacts of a player | 0x00193968 |
| Wall kick and climbing: conditions | Spyro 0x001CA600, Hunter 0x001DC6B0, Blinky 0x001E9220 |
| Horn Dive, tests the ability 20000 | 0x001C2B40 |
| Pole Spin, tests the ability 10 | 0x001CCDC0 |
| Instructions 67 and 70, 72: state 61, 63 | 0x0020DFD0, 0x0020E110, 0x0020E1B0 |
| Hunter: path 0B000116 | 0x001DE6B0 |
| Changes the camera, creates a camera of a kind | 0x0027F740, 0x0027F2B8 |
| A new camera takes the position of the old one | 0x0027F960 |
| Camera at the start of a level: paths 0B000041 and 0B000042 | 0x0018DB90, 0x0027C558 |
| Camera 2 and state 15 | 0x0018E290 |
| Camera for a talk | 0x0018EC10 |
| Camera for fights with bosses | 0x002667C0, 0x00259138 |
| End of a cutscene, event 1600003F | 0x00271058, 0x0020D398, 0x00270C18 |
| Shaking: sets the values, event 1600001F, trigger, calculation | 0x0027FAB0, 0x0018CB60, 0x00125480, 0x002769A0 |
| HintCamera: values, steps | 0x0027D248, 0x0027D430 |

| Check | Result |
|---|---|
| Modes that the code of a state uses are in the EDB of the character | 358 of 375 uses |
| A state that the code sets has a case in the function of the character | 257 of 259. The two others of Sgt. Byrd, 6 and 23, use the code of state 1. |
| Events 1600001F | 16. 15 have 0.2, 0.5, 25.0 and about 3.14. |
| Events 1600003F | 51. The first value is 3 in 38 of them, and 7 in two. |
| Files with a HintCamera trigger, with a CameraShaker trigger | 0, 1 |

## Particles and swooshes

| Subject | Address |
|---|---|
| Item of a script for a particle system: class, virtual table, loads the system | 0x00368138, 0x004DF300, 0x00368200 |
| Creates a system, with the special class if one is connected | 0x003ED8A0, 0x003859F8 |
| Connects a special class | 0x00385810. Called with the hashcodes by 0x0018AE40, 0x001ED5F8, 0x0020DBF8, 0x002585E0, 0x0025C720, 0x00261A90, 0x002A8240 |
| Finds the data, `kind` | 0x003866F0 |
| Reads most fields | 0x00386AD8 |
| One step: number by distance, new particles, movement | 0x00387228, 0x003878F0, 0x00387A38, 0x00387308 |
| New particle from a point, and from a vertex with a normal | 0x00387E50, 0x00388D58 |
| Start values: size, life, texture, color from the cycle | 0x00389998, 0x00389D68, 0x003883B8 |
| Curves: all, without the colors, 10 and 11 | 0x00388868, 0x003885A8, 0x003884D0 |
| Flags 2 and 4 | 0x00389418 |
| Flags 80, 2000, 4000 and 8000, `warm_up` | 0x003865B0, 0x00386650, 0x00386398, 0x00385F58, 0x00385CE8 |
| Draws pictures, flags 8 and 10 | 0x003D5018, 0x003D53E8, 0x003D6D78 |
| Program of vector unit 1 that makes the pictures: half of the size on each side of the center | 0x004210D0 |
| Draws entities, `facing`, `entity_flags` | 0x003D77D0 |
| `depth` and `layer` | 0x003D7660 |
| Sine and cosine, program of vector unit 0 | 0x00418190 |
| Length of a step: 60 in one second | 0x00334610, 0x004FB648 |
| Special classes: movement of the emitter, and touching the player | 0x00196EF0, 0x00267A78, 0x00267E48 |
| Swoosh: creates, reads most fields | 0x0018E148, 0x0039A1F0 |
| Swoosh: positions of the points, one step, width and colors | 0x00399C58, 0x0039A6E0, 0x0039A850 |
| Swoosh: `flags`, `texture` | 0x003EB918, 0x003EC408 |

| Check | Result |
|---|---|
| The data of a system ends at the next data, with zeros up to a multiple of 16 | 927 of 927 particle systems, 50 of 50 swooshes |
| `value + slope × (time of the next key − time)` is the value of the next key of the same curve | 15916 of 15916 pairs of keys |
| Each curve has keys at 0.0 and 100.0, and the list is in the order of time | 11124 of 11124 curves |
| Textures and entities exist | 918 of 918, 58 of 58 |
| The box is not 0 exactly if flag 4000 is set | 927 of 927 |
| Flag 20 is set exactly if flag 8 is not set | 927 of 927 |
| Colors are less than 256, and alpha is less than 128 | 927 of 927 |
| `start_size` equals the first keys of the curves 3 to 5 | 525 of 927. The curves replace it. |
| The effects look like flames, ice, smoke and waterfalls when the rules are calculated | Seen in pictures of 34 systems from 4 files. The system with the class `ParticleSys_Snow` is not correct there. |

## Spreadsheets, texts and fonts

| Subject | Address |
|---|---|
| Finds a spreadsheet, by file and hashcode | 0x00288170, 0x002881F8 |
| First row, number of rows of a table | 0x00351650, 0x00351630 |
| Finds a text, with a table of the texts that it found before | 0x0031EFA8 |
| Takes the version for the console and region, gives speaker and flags | 0x0031F1B8, 0x0031F318, 0x0031F388 |
| Section of a language, section of a level (table at 0x0043F4A8) | 0x0031F6D0, 0x0031FBA8 |
| Changes the language | 0x0031F8C8, 0x0014D990 |
| Name of a speaker (table at 0x0043E9D8) | 0x002FD8B8 |
| Help text, flag 1 | 0x002FEC10 |
| Selects a font, size of a character | 0x0039E638, 0x0039E6F0 |
| Lines, one character, draws a character or a button | 0x00324EB0, 0x003242C8, 0x00324A00 |
| Table of buttons (0x0043F658), height of a line | 0x003241A8, 0x003241F0 |
| Enemies: tables 0, 1, 2 | 0x002192E0, 0x002194F8, 0x002B9E18 |
| Enemies: loses the armor | 0x00219618 |
| Enemies: notices, follows, attacks, second attack, far attack, home, range | 0x0021DF30, 0x0021E168, 0x0021E4C0, 0x0021E868, 0x0021ED70, 0x0021F310, 0x0021E6F8 |
| Generators: reads, creates | 0x00217CD8, 0x00217EB0 |
| Sequencers: reads, one step | 0x002C3C68, 0x002CDB80, 0x002C3D60, 0x002CDC78 |
| Shop: rows, conditions, prices | 0x00302E60, 0x00302D50, 0x003022D8, 0x00302700 |
| Tasks: reads, conditions | 0x00304ED8, 0x003051F8, 0x003053A8 |
| Help texts | 0x002F7DE8, 0x002F8138, 0x002F8650 |
| Totals and limits | 0x00197530 |
| Minigames | 0x0016C018 |
| Ball gadget, Jupiter, bosses | 0x00206F30, 0x002BD800, 0x0013D268, 0x00254E50 |
| Credits, galleries, 1400000A | 0x0011C428, 0x003177D0, 0x00317C80, 0x001261A0 |

| Check | Result |
|---|---|
| The tables of a spreadsheet follow each other without space, with the row sizes from the code | 207 of 207 tables |
| Each reference of `text.edb` and `gamestat.edb` is in exactly one part | 52 of 52 |
| The strings of a list follow each other in the order of the texts, without space | 11831 of 11831 texts |
| All languages have the same hashcodes in the same order | 9 of 9 groups |
| Each text has a version for this console and region | 11399 of 11399. 12 have two: Language and Options, in six languages. |
| Each character of a text in `text.edb` is in font 07000001 | 9936 of 9936 texts |
| The coordinates of a character are whole pixels, and agree with its width and height | 279 of 279 characters |
| The hashcodes of texts and files in the rows exist | 1947 of 1948. 2800018D is missing. |
| Enemies with bit 1000 in `state` have a value in `armor` | 111 of 112, and no others |
| The sums in 14000028 are 40, 100 and 80 | The known numbers of the game. They were not counted in the maps. |
| The texts are readable with the fonts | Seen in pictures |

## Screens

| Subject | Address |
|---|---|
| Names of the files and first screen, in the constructors of the screens | 0x002FC890, 0x002FFCD0, 0x00304718, 0x00315CA8, 0x0011CB50, 0x00317B98, 0x00318018, 0x00318A28 |
| Loads the file | 0x00313BD0, 0x00313FF0 |
| Finds a screen, finds an item: sizes of all structures | 0x00313428, 0x003134B0 |
| Creates the items: switch over `class`, style 2, `parent` | 0x00313638 |
| Changes to another screen | 0x00313AB0 |
| Settings of an item: `visual`, `text`, corners, styles | 0x003123F0 |
| Finds the two keys, mixes them, color 128 = 1.0 | 0x003122E0, 0x00312690 |
| Time of a track: `rate`, `length`, repeat | 0x00312910 |
| Starts a track in an item, in a screen | 0x00312B98, 0x00314268, 0x00312C50, 0x003142F0 |
| Box, `sides` | 0x00312A20, 0x00321B58, 0x0030AFB0 |
| Finds an item by `name`, by `class` and value | 0x00313568, 0x003135B8 |
| Hides and shows an item and the items attached to it | 0x00312570, 0x00312600 |
| Position and size, relative to the parent, 1/1280 and 1/960 | 0x00308248, 0x003083A0, 0x00308190, 0x003082E8, 0x00308440, 0x003085B8 |
| Size of the picture, 512 × 448 | 0x003203B0 |
| Draws picture or text, position of a text in its box (table at 0x004D6810) | 0x0030A9F8, 0x0030A428, 0x00325308 |
| Panel items: start, update, drawing | 0x002F8DC8, 0x002F9A18, 0x002FB7F8 |
| Selects the display (table at 0x0043E978) | 0x002FC980 |
| Status screens: change, texts | 0x00316008, 0x00315E38 |
| Status items | 0x003146C8, 0x00315000, 0x003153B0 |
| Shop: names of its items | 0x00303080 |
| Goals of a minigame | 0x002FF2E8, 0x002FFD78 |
| New task | 0x00196108, 0x00196290 |

| Check | Result |
|---|---|
| The structures fill the file to the last byte | 2 of 2 |
| `size_without_tracks` agrees with the formula | 2 of 2 |
| The screens in the files are exactly those in the code | 18 of 18 |
| Pictures exist in `panel.edb`, texts in `text.edb` | 259 of 259 items |
| The items are sorted by `layer`, and the parents have no circle | 18 of 18 screens |
| The frames of the keys increase, and are not larger than `length` | 605 of 605 tracks |
| A side of a box without a line touches another box | 76 of 78. The exceptions are in track 61000044 of 61000023. |
| Only items with style 4 have `sides` | 1168 of 1168 keys |
| Widths and heights of items without parent and box are whole pixels with 512 × 448 | 735 of 747 keys |
| The screens look complete: icons, bars, buttons and boxes fit together | Seen in pictures |
| Positions of the boxes and pictures, lines of a box, dark to light from the outside | 61000024 agrees with a screenshot of the running game. The other screens were not compared. |
| Lines of a text: "Map Screen" is 2 pixels too wide for its item in 61000024, and the second line does not fit | The screenshot shows only "Map", as the rules say |

## Sound

Addresses of the audio driver are positions in the loaded part of `EXAUDVD.IRX`: `file offset = address + 0xA0`. Its debug texts give the names of most functions.

| Subject | Address |
|---|---|
| Loads the driver: `EXAuDVD.irx` or `EXAudCD.irx` | 0x003B0400 |
| Loads the sound list. Checks the magic. | 0x003971A0, 0x00396D38 |
| Record of a sound in the sound list: `near`, `far`, `looped`, `kind`, `streamed`, `placed` | 0x00397110. Users: 0x00397B00, 0x00397C28, 0x00371E78, 0x0024A200, 0x0034EA00 |
| Loads a sound bank, and the project, streams and sound list before the first one. Hashcodes of the files. | 0x003981A0, 0x003975E8 |
| Removes a sound bank | 0x003982F8 |
| Sound bank of the character | 0x00191D78, 0x00191EE8 |
| Starts music: hashcode, start marker | 0x00398358, 0x00398840 |
| Starts music from a map or a script: flag 10000 | 0x00376630, called by 0x00366600, 0x00366838, 0x00371E78 and 0x00116440 |
| Kinds 1A, 1B and 1C | 0x00366600, 0x00366838, 0x00371E78 |
| Strength of the reverb | 0x00397F88 |
| Commands for the driver | 0x003985F0 |
| Driver: commands | 0xE1C8, loop of the sounds 0x5190 |
| Driver: loads a sound bank | 0x09D4 |
| Driver: loads the project. `version`, `codec`. Loads the table of the streams. | 0x34FC |
| Driver: slot of a bank | 0x3350 |
| Driver: starts a sound: flags 2, 400 and 8000 | 0x4900 |
| Driver: starts a sample: pitch, volume, pan, `kind` 3 and 5 | 0x4200. Table of the pitch at 0x169F8: 1000 × 2^(i / 120) for i from −240 to 240 |
| Driver: selection and order of the samples, flags 8, 20 and 80 | 0x66D4 |
| Driver: `voices`, `group`, `priority`, flags 1, 800, 2000 and 4000 | 0x611C |
| Driver: flag 40 | 0x74A0 |
| Driver: delays | 0x1578, 0x486C |
| Driver: volume, flags 4, 100 and 1000 | 0x71A0 |
| Driver: distance | 0x6B20, 0x107C4 |
| Driver: directions of the kinds | 0x1110C, 0x10C9C, 0x10E50 |
| Driver: `duck`, `duck_time` | 0x1AA4, 0x1B40 |
| Driver: fade of the sound effects, flag 200 | 0x2148, 0x6E9C |
| Driver: reverb | 0x1E84, 0xE698, 0xE774 |
| Driver: starts a stream or music. Rates and sizes. | 0x92E4, 0x9580, 0xB7F4 |
| Driver: markers, jumps | 0xB29C |
| Driver: copies the two sides of music, changes the flags of the blocks | 0x13BD8 |
| Driver: times to fade, change of music | 0xBA80, 0x200C, 0x24F8 |

| Check | Result |
|---|---|
| Each byte of the files is in a known structure, or is 0xAB or 0 between two parts | 106 of 106 files |
| The ADPCM blocks have a filter from 0 to 4 and a shift from 0 to 12 | 6929 of 6929 samples, streams and sides of music |
| The flags of the blocks are as described | 6929 of 6929 |
| Decoded values that are outside 16 bits | 34 of 492512384 |
| Samples follow each other, and each sample is used | 5420 of 5420 |
| `duration` of a sample agrees with `used` and `rate`, within 5 ms at the end | 5420 of 5420 |
| Samples, streams and sounds that a sound uses exist | 6025 samples, 1506 streams, 68 sounds, all exist |
| Banks fit in their slot | 40 of 40 |
| `looped` in the sound list agrees with flag 40, the samples and the streams | 3312 of 3313. The exception is 1AF006CD. |
| `kind` in the sound list is that of the bank | 3277 of 3313 |
| `streamed` in the sound list agrees with the bank | 3309 of 3313 |
| `duration` in the sound list is that of the first sample, within 2% and 0.03 seconds | All, except 41 sounds |
| `duration` in the music list agrees with the size of the data and 32000 Hz | 57 of 62 |
| Markers are in order, and not after the end of the data | 1447 of 1447 lists |
| The last marker is at most 1024 bytes before the end of the data | 1382 of 1385 streams, 33 of 62 pieces of music. The others have a loop: the data continues after the jump. |
| `time`, counted from the start of 2000, is between 30 July and 9 September 2004. The times of the EDB files, counted from 1970, are in the same months. | 106 of 106 |
| Text commands of scripts that start within 2 frames of a sound with a stream | 379 of 406 |
| Sounds of maps, scripts and animations are in a bank | 4908 of 4920 |
| Value 0 of the trigger 410000BE is the hashcode of a sound bank | 59 of 59 |

## Videos

| Subject | Address |
|---|---|
| Starts the player: buffers, callbacks, file | 0x003D3B30 |
| Makes the file name and opens the file | 0x003D34A0 |
| Extension `pss` and the form of the name | 0x0031E980, strings at 0x004FB458 and 0x004FC2D8 |
| Reads blocks of 0x4000 bytes | 0x003D3908, 0x003D3138 |
| Sound: removes the 4 bytes at the start of each packet | 0x003D2EA0 |
| Sound: copies the 40 bytes of the header to 0x005302C0. No code reads them there. | 0x003D4370, 0x003D4420 |
| Sound: starts when the buffer of 0x6000 bytes is full | 0x003D44B8, 0x003D4028 |
| Volume: percent × 0x7FFF / 100, from the setting for the music | 0x003D4250, 0x00287F60 |
| One picture for two fields | 0x003B6CD8 |
| Class `MoviePlayer`, a button stops the video if 0x90 is not 0 | 0x0031E7B0, 0x0031EA30 |
| List of the start screens: the two logos are the first items | 0x0032BC10, 0x0031E380, 0x0032EEC0 |
| The list waits while flag 80 of a screen is set. A video clears it only at its end. | 0x0032EF58, 0x001050C0, 0x0031EA30 |
| Title screen: 30 seconds, then `NSpyro`; menu line 1 of the extras, then `NCrash`. Both set 0x90 to 1. | 0x0014BC10 |
| Lines of the extras: texts 280005BF, 280005C0, 280005C1 | 0x00157400 |

| Check | Result |
|---|---|
| Every byte belongs to a pack header, system header, packet or end code | 4 of 4 files |
| Packs start at multiples of 0x4000, and the size is `packs × 0x4000 + 4` | 4 of 4 files |
| Sound packets start with FF A0 00 00 | 8653 of 8653 |
| The header of the sound has the values of the page, and `data_size` is the size of the samples | 4 of 4 |
| The times of the sound packets agree with the formula, within 3/90000 s | 8653 of 8653 |
| The times of the video packets agree with the number of the picture, within 1/90000 s | 5495 of 5495 |
| Sequence headers have the same size, rate and bit rate | 368 of 368 |
| Groups are complete | 372 of 372 tests |
| A standard decoder decodes all pictures without an error | 4 of 4 files |
| Blocks of 512 bytes for each side: no jumps at the borders of the blocks in the decoded sound | 4 of 4 files, first 60 seconds |

## Skins

| Subject | Address |
|---|---|
| Method table of `EXGeoAnimSkin`: name of the class | 0x004DC058 |
| Debug page with the names of `bone_count`, `weight_count`, `set_count` and `code` ("NumBones", "NumMorph", "Skin Remap Code") | 0x00357C60 |
| Creates the objects of the bones: `parent`, `last` | 0x00379D90 |
| Copies `offsets` as the start of a pose | 0x0037C058 |
| Calculates the vertices of all meshes of a skin | 0x003CA098 |
| The same for one mesh, with vector unit 0: slots, `positions` | 0x003CA488 |
| Weights in vector unit 0: slot, bit 6, normal | 0x00418190 + 0x9D0 |
| The same for one mesh, with vector unit 1 | 0x003CA758 |
| Adds the vertex sets, types 0 and 1 | 0x003C9E20 |
| Smallest weight of a vertex set, f32, 0.0001 | 0x004F9D90 |
| Draws the meshes, and the attached entities with the matrix of their bone | 0x0037AD48 |
| Hides meshes: hashcodes of entities, hashcodes 0E00xxxx | 0x0037A540 |
| Compares the codes of two skins, connects different skeletons | 0x0037AA68, 0x0037A890 |
| Finds a bone by its number with the second list | 0x0037D9B8 |
| Finds a shape by its hashcode | 0x0037C8D8, 0x0037CB78 |
| Matrix of a bone from `chain` | 0x0037C388 |
| Position, rotation and size of a shape | 0x00341698 |

| Check | Result |
|---|---|
| All bytes of the skins belong to a known structure, or are 0 between two structures | 275 of 275 |
| `last` agrees with the tree of the parents | 275 of 275 |
| `positions` is the sum of `offsets` from bone 0 to the bone | 275 of 275 |
| Skins with the same code have the same tree, in all files | 133 of 133 codes |
| The sum of the weights is 1.0, they are sorted, and the slots are in the list | 170289 of 170289 vertices |
| The vertices use all slots of their part | 1257 of 1257 parts |
| Deformed meshes have a part with more than one bone, rigid meshes do not | 958 of 958 |
| The main bones of the vertices are on average nearer than the other bones of the part | 588 of 631 parts with more than one bone |
| `count` of the vertex sets agrees with the offsets in the mesh | 280 of 280 |
| `weight_count` is the sum of the counts | 275 of 275 |
| `chain` agrees with the tree, and the rotations are unit quaternions | 737 of 737 shapes |
| Models keep a smooth surface when bones are turned, and the eyes of the pig are in the correct place | Seen in pictures |

## Scripts

| Subject | Address |
|---|---|
| Class of the script item, virtual table | 0x00368A58, 0x004DF668 |
| Loads a script: tracks, counters, flag 8 | 0x00368D58, 0x00368C78 |
| Runs the commands until a time: switch over the type | 0x00369EA0 |
| Jumps to a frame: `start + length` | 0x0036A428 |
| Goes backward, with `previous_size` | 0x0036A238 |
| Creates an item, switch over the kind | 0x00369D48, 0x00369270 |
| Animation, entity and particle, script, sound, light | 0x003695D8, 0x003693B0, 0x003694B8, 0x003697E8, 0x003699A0 |
| Empty item, camera, collision item | 0x00369AB0, 0x00369C10, 0x003EFC00, 0x003EFDE0 |
| Parent and track of an item | 0x00369118 |
| Removes an item | 0x00368F60, called by 0x0036AC38 (stop) |
| Loop, event, text | 0x0036AB28, 0x0036A9D0, 0x0036AAC8 |
| Time relative to the parent, calculates the channels 1 to 80 | 0x00368540, 0x00368610 |
| Channels 100 to 2000, 4000 to 20000 | 0x0036C700, 0x0036D100 |
| Keys: 1 value, 3 values, rotation, `n` values | 0x0036BEE0, 0x0036C010, 0x0036C228, 0x0036C4B8 |
| Smooth curves: all cases, 2 keys, 3 keys, 4 keys | 0x0036D2B8, 0x0036BCB0, 0x0036BD58, 0x0036BE00 |
| TimeRange, `repeat` | 0x0036C610, 0x0036C668 |
| Channels 200 and 400, color groups of maps | 0x0036C8F8, 0x0036CB90 |
| Script in an object with an animation set: animation, other commands, flags 1 and 4 | 0x00371A48, 0x00371E78, 0x00372628 |
| Animation command, mixture, extra animations | 0x0036F0C8, 0x0036FB38, 0x003713F0 |
| Movement flags of an animation command | 0x0036FC70 |
| Commands for the object: the default code only knows sound and text | 0x001164C0 |
| Camera: angle, direction | 0x00270C48 |
| Finds an item with its `name` | 0x0036B640 |
| Events in cutscenes | 0x00249770, 0x0020D398 |
| Events of Spyro | 0x0018CBF8 |
| Event 1600001F, event 16000046 | 0x0018CB60, 0x002665C0 |
| Text | 0x0020D710 |

| Check | Result |
|---|---|
| All bytes belong to a known structure, or are 0 for alignment | 3291 of 3291 scripts |
| Each command has the size from the formula of its type, and `previous_size` is the size of the one before it | 20094 of 20094 commands |
| `used` agrees with the types of the commands | 3291 of 3291 |
| `length` is the start of the last command | 3291 of 3291 |
| Commands are in the order of their start | In all except 15 pairs, in 5 scripts |
| Animations, entities, scripts and particles in the commands exist | 7147 of 7147 |
| Skins of animation commands exist | 388 of 390. The exceptions are in `cs_r1a06.edb`. |
| The frames of a ScriptAnimation are those of the complete animation | 3497 of 3519 |
| The fields of the tracks are the largest values of their controllers, `state_count` is their sum | 3291 of 3291 |
| `channel_count` in the header | 3153 of 3291. The others are lower. |
| `channel_count` and `value_count` of a controller agree with the bits | 9005 of 9005 |
| `channels_2` equals `channels` | 8988 of 9005 |
| The times of the keys increase, or the last key is there two times | 8233 of 8233 channels with keys |
| Rotations have the length 1 | 1565 of 1565 |
| Indexes of color sets, blend shapes and color groups are valid | 337 of 337 |
| Script flag 8 is 1 exactly if a sound has flag 100 | 3291 of 3291 |
| The box equals that of the moved entities, with a tolerance of 1% of its size. Only scripts without animations, particles and other scripts. | 481 of 497, 232 of them with position, rotation or scale. Two of the others have the default box of an entity without vertices. |
| Smooth curves go through their keys without a jump | 2301 of 2301 parts |

## Animations

| Subject | Address |
|---|---|
| Debug page with the names of `frames`, `bone_count` and the movement flags | 0x00357C60 |
| Calculates the channels of the bones for a frame: polynomials, `index`, sign of w | 0x003C0CC8 |
| The same for two frames, and mixes them | 0x003C1A00 |
| Calculates the channels of the weights | 0x003C3070, called by 0x0034A2B0 |
| Calculated frames are kept in groups of 32, addresses at 0x90 | 0x0034A330, 0x0034A440 |
| Calculates a complete frame | 0x0034A4D0, 0x00349608 |
| Position and rotation of bone 0 at a time. Reads tag 0. | 0x003498A0, 0x00349710 |
| Movement flags: removes the movement from the pose, or keeps only it | 0x00349CE0, 0x00349B68 |
| Angles from a quaternion, and back, with a given order | 0x00393900, 0x003D95E8 |
| Order of the angles for each combination of rotation flags | 0x004FB948 |
| `move` | 0x003493A0 |
| Movement of an object between two times: `end_position`, `end_rotation` | 0x0036FCA8 |
| Time of a pose, rounding to half frames, repeat, weights from another animation | 0x00370DA8 |
| Mixes one or two animations with the old pose | 0x0037B2D0, 0x0037B848 |
| Mixes the weights | 0x0037B6F0, 0x0037BD00 |
| Spherical interpolation | 0x003D9CB8 |
| Matrix of a quaternion | 0x003CD5E0 |
| Finds a tag | 0x00345470 |
| Sounds | 0x0036F7D8, 0x0036F920 |
| Bones, tag 3 | 0x00349360, 0x001967E8 |
| Shapes of an animation, `active`, then those of the skin | 0x003705A8, 0x0034A098, 0x00349E70 |
| Duration and speed: `rate`, 60 ticks in a second | 0x0036F368, 0x0036F648 |
| Change of the mode, commands | 0x0035D780, 0x0035D8B0 |
| Plays a set, play flags 4, 8 and 20 | 0x0035D3A0, 0x0035D028, 0x0035D670 |
| Plays a set without a change | 0x0035D530 |
| Stops all tracks and holds the pose | 0x0035D1B8 |
| Play flag 2 | 0x003716E8 |
| `time`, curve | 0x0036DF10, 0x0036DFB0, 0x0036E7E0 |
| Selects a transition with the flags of its command | 0x00301300 |

| Check | Result |
|---|---|
| All bytes of both blocks belong to a known structure, or are 0 between two structures | 3202 of 3202 animations |
| The number of values of each channel is the number of bits in its segments | 328334 of 328334 channels |
| The sum of the lengths of the segments is `frames − 1` | 328333 of 328334 channels. The exception is in `c69_r4z.edb`. |
| The entries of `index` agree with the segments before them | 157010 of 157010 |
| `position_mask` has `position_count` bits | 3202 of 3202 |
| `bone_count` and `weight_count` equal those of the skin | 2867 of 2867 animations with a skin in the same file |
| x² + y² + z² is not larger than 1.0, in four frames of each bone, with a tolerance of 0.01 | 3202 of 3202 animations |
| Tag 0 equals the calculated position and rotation of bone 0 at frame 0 | 901 of 901 |
| `end_position` is the calculated position of the last frame, or one step after it | 3202 of 3202 |
| The box equals that of the moved model, with a tolerance of 5% of its size. 31 frames of each animation, without vertex sets and without the movement of bone 0. | 2722 of 2867 animations with a skin in the same file. It contains the model in 2762. |
| The sounds start before the end | 2249 of 2258 |
| The transitions, commands and sets have valid indexes, and fill their part of the file | 2113 of 2113 transitions, 1757 of 1757 sets |
| Models move without visible errors | Seen in pictures of Spyro, Hunter and Gnasty Gnorc. Not compared with the running game. |
