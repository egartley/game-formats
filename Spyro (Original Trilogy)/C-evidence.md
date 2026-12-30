# Appendix C: Evidence

Load address of all executables: 0x80010000. File offset = address − 0x80010000 + 0x800.
A number in parentheses after an address is the entry of the [overlay](12-overlay.md) that contains the address.

## Disc

| Check | Result |
|---|---|
| The two copies of the XA subheader are the same | 458625 of 458625 sectors in 8 files |
| Size of the `.STR` files is a multiple of 2336 | 8 of 8 files |
| All sectors of a `.TRD` file are the same | 2 of 2 files |
| All bytes of `3MN_BLNK.DAT` are 0 | 1 of 1 file |
| S1: `submode` 0xE4 is in the last audio sector of each channel | 48 of 48 channels in 6 files |
| S2 and S3: `submode` 0xE4 is only in the last sector of `SPEECH.STR` | 2 of 2 files |
| Stereo sectors of `SPEECH.STR` without a track have channel 255 and the same silent data | 1947 of 1947, 2336 of 2336 |

| Demo of another game | S1 | S2 | S3 |
|---|---|---|---|
| Test of the buttons | 0x8007AEEC (entry 3) | 0x8007A19C (entry 2) | 0x80075C98 (entry 2) |
| Held buttons, and the value | 0x80077380, 0x14 (mask) | 0x800683A0, 0x86 (equal) | 0x8006E538, 0x86 (equal) |
| Start the demo | 0x8002BAB8 | 0x8007CBD0 (entry 2) | 0x80078B88 (entry 2) |
| Stop the hardware | 0x8002BA68 | 0x8007CB80 (entry 2) | 0x80078B38 (entry 2) |
| LoadExec: A0, function 0x51 | 0x8005DB24 | 0x8005AB08 | 0x80064D9C |

Before LoadExec, the games call the functions 0x72 and 0x71 of A0: remove the CD driver of the system and start it again.

## WAD archive

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Load the table | 0x800127C0 | 0x80011B3C | 0x8002A7B4 |
| Table in memory | 0x8007A6D0 | 0x800676D8 | 0x8006D8D8 |
| Read and wait | 0x80016500 | 0x80013810 | 0x80050578 |
| Start a read | 0x80016698 | 0x80013918 | 0x80050680 |
| Load level or overlay | 0x80015370 | 0x8001D658 | 0x8002CA50 |
| Read a block of entry 97 | | | 0x80076610 (entry 70) |
| Level names | 0x8006F7F8 | 0x800649B4 | 0x80069CF8 |

S2 and S3 do not search the file on the disc. They read it from sector 500.

| Check | Result |
|---|---|
| Entries follow each other from 0x800 to the end of the file | 436 of 436 entries in 3 files |
| Number of level names = number of levels with an overlay | 35 of 35, 29 of 29, 37 of 37 |

## Music and speech

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Table of the music tracks | 0x8006EEDC (lengths), 0x8006F200 (files) | 0x80064DE4 | 0x800652B0 |
| Music of each level index | 0x8006EF9C | 0x80060140 | 0x80065734 |
| Read the table | 0x8001256C, 0x800567F4 | 0x80017474 | 0x80054908 |
| Start a speech | | 0x80015BE4 | 0x8005077C |
| Start an XA track | 0x800567F4 | 0x80012C1C, 0x80012C58 | 0x8004F984, 0x8004F9C0 |

| Check | S1 | S2 | S3 |
|---|---|---|---|
| First sector of the track has its channel, at most 7 sectors later | 48 of 48 | 38 of 38 | 29 of 29 |
| Every 8th sector of a music track has its channel, stereo | | 38 of 38 | 29 of 29 |
| Last audio sector is within 700 sectors of `length` | 47 of 48 | | |
| Every 32nd sector of a speech has its channel, mono | | 564 of 564 | 735 of 735 |
| Sector at first sector + `length` has the channel of the track | | 602 of 602 | 764 of 764 |
| Mono sectors that belong to a speech | | 17397 of 17397 | 25981 of 25981 |
| Size of a file = difference of the first sectors | 5 of 5 | | |

In S2 and S3, 1947 and 2336 stereo sectors do not belong to a track. See Disc.

## Overlay

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Start code, contains the load address | 0x8005B8E0 | 0x8005478C | 0x80059444 |
| Decryption | | | 0x8002CA50, state 12. It tests the word at 0x08 and that the level number is below 60 |

| Check | Result |
|---|---|
| Calls between the first and the last return are in the executable or in the overlay | 13195 of 13195 in 130 overlays |
| The word `id` is different in all overlays of a game | 3 of 3 games |
| Decrypted overlay contains function returns | 37 of 37 |
| Word at 0x08 of an encrypted overlay is not 0, all bytes behind `end` are 0 | 37 of 37 |
| Entry 15 of S2 is the same as the memory of the running game | 18944 of 18944 words |
| Entry 99 of S3, decrypted, is the same as the memory of the running game | 25088 of 25088 words, in two different states of the game |

## Copy protection

| Subject | Address (S3) |
|---|---|
| Effects of the wrong checksums | In the code of the class. Eggs, hits and flags: see the addresses below |
| Checks at the start of the game | 0x8002AB38 |
| One byte of the checksum | 0x8002AAFC |
| Checks of the title | 0x80074DEC (entry 2), the checksums at 0x8007543C to 0x800755B4 |
| Check of the level loader | 0x8002CA50. It uses the polynomial shifted by 7 bits, and pointers that are 0x473E too low. |
| Region of the BIOS | 0x8007AED8 (entry 2) |
| Steps of the console check | 0x8007AF44 (entry 2), called at 0x8007582C |
| Send a command, read the reply | 0x8007BA50, 0x8007B87C (entry 2) |
| Table of the commands | 0x8007F034 (entry 2): command, number of parameters, number of result bytes, number of interrupts |
| Screen of the console check | 0x8007BB40 (entry 2). It ends with the BIOS function B0 0x38. |
| Flag for Zoe | 0x800715B3, set by class 252 (0x8007F630, entry 101), read by class 272 (0x800782EC, entry 99) |
| Function that opens the menus | 0x8005663C. Class 575 writes `jr $ra` over it. |
| Eggs of each level index | 0x80070300, one bit for each egg |
| Collected mobys of each level index | 0x80071AB0, 0x20 bytes for each level |
| Hits of Sparx | 0x80065834, 0x8006580C |
| Second level check: pointer, checksum | 0x8006C54C, 0x8006C774. Set at 0x8002D02C and 0x8002D020 |
| Flag: do not subtract the payments | 0x80071573. Read at 0x80079090 (entry 2), set at 0x80081B44 (entry 123), 0x80085B78 (139) and 0x80082180 (161), cleared with its block at 0x80078A64 (entry 2) |
| Lowest height | Table 0x800676E8, used at 0x8003EAFC. Loss of a life: 0x800498C0 |
| Change of the lowest height | 0x80081428 (entry 105), 0x80081A40 (entry 137). The loop writes 40 times to the first value, so only Sunrise Spring changes |
| State of Spyro | 0x80070378. The values: 3 if he falls, 7 if he is hit, 8 if he has no health, 10 at the surface of water, 11 and 12 under water |

The part checks use the polynomial shifted by 16 bits. Some of their pointers are 0x1C4F to 0x80AD too low.

| Check | Result |
|---|---|
| Checksums of the start and the title are 0 | 2 of 2 |
| Checksum of the loader is 0 | 1 of 1 |
| Checksums of the levels are 0 | 25 of 25 |
| Checksums of the parts are equal to the value in the overlay | 8 of 8 |
| Instructions that write the pointer or the checksum of the second level check | 2, both in the level loader |
| The pointer in the memory of the running game is still the start value | 2 of 2, 3539 and 1185 frames after the level started |
| Instructions that use the polynomial, in all three forms | S1: 0, S2: 0, S3: 65. All belong to the checks above. |
| Programs with the text "MODIFIED" of the console check | S1: 0, S2: 0, S3: 1 (entry 2) |

Travel menu: 0x8005663C, kind 1. The flags of Midday Garden and Evening Lake are 0x80071586 and 0x80071587. The flying speeds are at 0x8006763C, 0x80067640 and 0x80067644,
read for example at 0x80089600 (entry 105).

The effects of a wrong checksum come from the code. They were not tested in the running game.

## Picture

| Subject | Address |
|---|---|
| Compressed picture (S1) | 0x80017F24 |
| Pages of the guidebook (S2, entry 5) | 0x8004DE1C |
| Loading screens (S2) | 0x80019364 |
| Epilogue graphics (S2, entry 10) | 0x8006D470 |
| Logo pictures: decompress | 0x8001C454 (S2), 0x8004F820 (S3) |
| Logo pictures: show | 0x800772A4, 0x80077374 (S2, entry 2), 0x80078848, 0x80074DEC (S3, entry 2) |
| Game over (S2, entry 2) | 0x80073510 |
| Game over (S1): start if no life is left, read the sky in entry 8 | 0x8002C85C, 0x8002EDF0 |
| Pictures with a header (S2, entry 10) | 0x8006D4E8 (entry 13), 0x8006D5B4 (entry 14) |
| Pictures with a header (S3) | 0x80058778 (loading), 0x800759CC, 0x80075CA8 (entry 179: small views, entry 182) |

| Check | Result |
|---|---|
| Pictures with a header fill the entry exactly | 30 of 30 entries |
| The three `zero` fields and the bytes behind the pixels are 0 | 257 of 257 pictures |
| Raw pictures of S1 and S2 have the size in the table | 6 of 6 entries |
| Compressed picture ends inside the output, and the rest of the input is 0 | 1 of 1 |
| Logo pictures have the size that the code expects, and the rest of the input is 0 | 8 of 8 |

The logo pictures, the game over picture and the Japanese font were also inspected as pictures. No instruction of S2 uses the address of
entry 3 in the table of the WAD.
The overlay of entry 179 has the texts of the atlas and the epilogue, and its function 0x80075CA8 shows the pictures of entry 182 (inspected as pictures). The overlay of entry 180 has the
texts of the memory card.
The functions for the pictures with a header copy the data from 0x1C (and 0x21C behind the palette) with a fixed size. None of them reads the header.

## Level

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Load the subfiles | 0x80015370 | 0x80070498 (entry 2) | 0x8007494C (entry 70) |
| Load a level of the credits | 0x8007AB00 (entry 82) | 0x8006D96C (entry 8) | 0x80074BA0 (entry 183) |
| Load the title, intro and endings | 0x80014564 | | |
| Load a dragon cutscene | 0x80014B70 | | |
| Play it: clock and end; camera and places of the models | 0x800331AC, 0x8007ABAC (3); 0x8002BFE0 | | |
| Such a scene: `camera` + 24 × `camera_count` = first `places`, only zeros behind `end` | 4 of 4 | | |
| Such a scene: number of places = number of frames of the model | 39 of 39 | | |
| Load a sublevel | | | 0x80052A84 |
| Load a character (subfiles 12 to 17) | | | 0x80039974 |
| Read the level data | 0x80012D58 | 0x8006FA98 (entry 2) | 0x800795BC (entry 70) |
| Read the level data of the credits | 0x80012D58 | 0x8006D368 (entry 8) | 0x8007458C (entry 183) |
| Read subfile 2 | 0x80015370, state 10 | 0x80070398 (entry 2) | 0x8002B31C (also tests the marker −2) |
| Read the scene | 0x8001364C | 0x8001C734 | 0x8002B810 |
| Relocate a model | 0x800133E0 | 0x80070018 (entry 2) | 0x8002AF9C |
| Relocate the animations of Spyro | 0x80013230 | 0x8006FEB0 (entry 2) | 0x8002AE34 |
| Relocate the sounds | 0x80012CF0 | 0x8001D5FC | 0x8002C9F4 |

| Check | Result |
|---|---|
| Subfiles cover the level from 0x800 to its end | 179 of 179 levels |
| All sections of level data, scene and sublevels are inside their subfile, all offsets are inside their section | 179 of 179 levels |
| Only zeros behind the last section of the level data | 179 of 179 levels |
| Offsets of the models ascend and are inside subfile 2 | 140 of 140 levels with models |
| Last class of the model list is 0 | 42 of 42 levels of S2, 58 of 58 of S3 |
| Size of the free space for characters = size of the largest of subfiles 12 to 17 | 57 of 57 levels of S3 |
| All numbers in the visibility lists are parts of the ground or the sky | 1454 of 1454 lists |
| Models of the credits levels at index 0 are valid (entries 93 of S1, 188 of S2, 184 of S3), every byte that is not 0 has a meaning | 4 of 4 models |
| Subfile 0 has 0x80000 bytes or more, except in the credits | 137 of 137 levels |
| An image without a size has 0 in the first four fields and −1 in `pixels` | 68 of 95 images; the other 27 have pixels |
| Camera of the credits, S1: `size` = 12 + 24 × `count` | 20 of 20 levels |
| Camera of the credits, S2 and S3: `size` = 12 + 12 × number of steps. The number of steps is `count` in 6 levels of S2, `count` + 1 in 4 levels of S2 and 12 of S3 | 22 of 22 levels |

The credits play the camera at 0x8007AE90 (S1, entry 82), 0x8006D96C (S2, entry 8) and 0x80074BA0 (S3, entry 183).
The loaders of the credits read 0x60000 bytes and copy them to 512 × 384 values at x = 512, also in the first credits level: 0x8007AB80 (S1, entry 82), 0x8006D96C (S2, entry 8), 0x80074BA0 (S3, entry 183).
The game tests the size of an image at 0x8002B31C (S3).

## Small sections

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Move a group of ground parts | | 0x8003C310 | 0x800865F4 (entry 105) |
| Address of `effects`, only written | | 0x800673F0 | 0x8006D064, copy 0x80071974 |
| Mix the water color | | 0x80013A14 | 0x8001D274 |
| Header textures of S1: the loader copies 0x10, 0x18 and 0x28, but not 0x20 | 0x80013B88 | | |
| Camera below the water | | | 0x80013084 |
| Angles of the camera: around the view axis 0x8006E03C, up or down 0x8006E03E, around the vertical axis 0x8006E040 | | | 0x80012168, 0x80012B34 |
| Start a camera path, step it | | | 0x80013CC4, 0x800144B4 |
| Path of Spyro | | | 0x80079F68 (entry 101) |
| Use a level sound | | 0x800506B0 | 0x8003BB10, 0x80081AA0 (entry 99) |
| Show the controls | | | 0x80020790 |
| Find a kind of screen picture, step it, draw it | | | 0x80027934, 0x80028378, 0x800289C8 |
| Frame, digits | | | 0x8001FD00, 0x800291B8 |
| Grid of mobys | 0x800529CC | | |
| Number of the character for the controls: 6 submarine, 7 Sparx | | | 0x800473E4 |
| Header textures: flame | 0x80058D64 | 0x80048F54 | 0x8002D314 |
| Header textures: shadow | 0x80059F8C | 0x80049A4C | 0x8002DE1C |
| Header textures: lightning, trails | | 0x8004B194, 0x8004B72C | 0x8002F5B4, 0x8002FB68 |
| Header textures: dots and eggs | 0x80019300, 0x80054988 | | |
| Sight | | | 0x8002A580 |
| Bar and sign of a power-up | | | 0x800854F8, 0x800855F0, 0x8007FF94 (entry 103) |
| Signs of the targets of a speedway | | | 0x8007D618, 0x80080E98 (entry 109) |
| Read a step of a demo | 0x800539FC | 0x800124C8 | 0x8003A2B0 |
| End of a demo | 0x800334D4 | 0x80015AE4 | 0x80051220 |
| Choose the next demo | 0x80032B08 | 0x8007A40C (entry 2) | 0x800777DC (entry 2) |

| Check | S1 | S2 | S3 |
|---|---|---|---|
| Moving ground parts exist | | 128 of 128 | 3 of 3 |
| All parts of a group give the same position | | 15 of 15 | 3 of 3 |
| The three lists of `effects` fill the section | | 41 of 41 | 95 of 95 |
| `light`: one item for each color, the same as the near color | | 17080 of 17080 | 40897 of 40897 |
| `water`: one item for each vertex, part with flag 1000 | | 11293 of 11293 | 11650 of 11650 |
| `sway`: the 4 bytes are the vertex of the part | | 4176 of 4176 | 6098 of 6098 |
| A camera path ends at the next one or at the end of the section | | 34 of 34 | 4 of 4 |
| A level sound exists | | 301 of 301 | 251 of 251 |
| `camera_path` is empty | | | 95 of 95 |
| Controls: number below 28, texts in pairs | | | 176 of 176 |
| Screen pictures are in `screen_textures` | | | 1383 of 1383 |
| Screen textures have the second corner behind the first | | | 5336 of 5337 |
| Grid has only zeros | 35 of 35 | | |
| `kind` is −1 in the character records without a subfile | | | 306 of 306 |
| `play` is 0 to 3 | | | 1383 of 1383 |
| Word at 0x0C of the scene header: only the byte 0x0E is read | 0x800137A8 | 0x8001CAA0 | 0x8002BAEC |
| Steps of a demo have status 0 and type 0x73 | | 4029 of 4029 | 5099 of 5099 |
| Levels with a demo are those of the list | 4 of 4 | 6 of 6 | 7 of 7 |
| `water`: same `value` and `size` at the same place in all parts | | 9124 of 9237 | 9682 of 9700 |
| `sway`: same `value` at the same place | | 3207 of 3207 | 4272 of 4272 |
| `water`: difference of `value` between a vertex and the nearest one, on average. In parentheses: a random vertex | | 42 (59) | 41 (58) |
| `sway`: the same | | 32 (58) | 39 (57) |

The kinds of the screen pictures were found from the numbers in all calls of 0x80027934 and 0x8002803C, and from pictures of all kinds.
The names of the pictures come from their look.

## Characters

| Subject | Address |
|---|---|
| Load the image and the model, copy them | 0x800821F8 (entry 99), 0x80039974 |
| Side of the name | 0x800527C4, 0x8001D424 |

| Check | Result |
|---|---|
| Model is valid, every byte that is not 0 has a meaning | 150 of 150 |
| Textures of the faces are inside `image` | 56722 of 56722 |
| `kind` is 0 | 48 of 150 |

The models were also inspected in pictures.

## Ground

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Read the visibility data | 0x8002B9CC | 0x80048D18 | 0x8002D0D8 |
| Draw the ground | 0x800258F0 | 0x80023BB4 | 0x80022378 |
| Select parts, copy animated vertices and colors | 0x800258F0 | 0x80023BB4 | 0x80022378 |
| Draw the high detail geometry | 0x80026788 | 0x80024534 | 0x80022D00 |
| Draw the parts with flag 1000 | | 0x80025434 | 0x80023BF8 |
| Divide near faces | 0x80027688 | 0x80025CC0 | 0x80024490 |
| Draw the low detail geometry | 0x80026200 | 0x80028B14 | 0x800272D8 |
| Step the ground animations | 0x8002A6FC | 0x800225F8 | 0x80020E74 |
| Set the first step | 0x8002B4AC | 0x800231F4 | 0x80021A70 |

All these functions of S3 have the same instructions as those of S2. Only addresses, and the place of a few instructions that load them, are different.

| Fact | Address |
|---|---|
| S1: limit of the high faces, 0x8000 = 16 × 0x800 ground units. The only code that writes it | 0x80012CC4 |
| Depth of a part | S1 0x80025B60, S2 0x80023DDC |
| Depth of a low face | S1 0x80026458, S2 0x80028CD0 |
| Depth of a high face, division | S1 0x80026CFC, S2 0x80024B88 |
| Depth and colors of a face with flag 1000 | S2 0x80025878, 0x80025918 |
| `near_colors` and `far_colors` | S1 0x80026DE0, S2 0x80024C80 |
| `sort` of low quads and triangles | S1 0x80026504, 0x800266BC; S2 0x80028F48, 0x80029084 |
| Extra triangles at a neighbor that is not divided | S1 0x80027BE4, S2 0x800262B4 |
| Number of the animation in `animations` | S1 0x80025BC4, S2 0x80023E98 |

| Check | S1 | S2 | S3 |
|---|---|---|---|
| Part ends at the start of the next part or at the end of the section | 9271 of 9271 | 5298 of 5298 | 9087 of 9087 |
| `low_words` is correct | 9271 of 9271 | 5298 of 5298 | 9087 of 9087 |
| All vertices are inside the bounding sphere (3 units of rounding) | 9271 of 9271 | 5298 of 5298 | 9086 of 9087 |
| Vertex, color and texture numbers of the high faces are valid | 275113 of 275113 | 252011 of 252011 | 354606 of 354606 |
| Vertex and color numbers of the low faces are valid | 120418 of 120418 | 130007 of 130007 | 219278 of 219278 |
| Numbers of the high faces have no gap | 59 of 59 | 51 of 51 | 107 of 107 |
| A neighbor exists and has the same edge | 1011989 of 1011989 | 905657 of 905781 | 1287571 of 1288187 |
| Texture section has 184 or 48 bytes for each texture | 59 of 59 | 51 of 51 | 69 of 69 |
| Texture references are squares of 16 or 32 texels | 75946 of 75946 | 19722 of 19722 | 23790 of 23790 |
| Frames of a vertex or color animation fill it exactly | 739 of 739 | 577 of 577 | 742 of 742 |

The part of S3 with a vertex outside its sphere is part 63 of entry 46. Its word at 0x04 is 0x5BC9. With the radius 0x1BC9, all vertices are inside.

| Check | S1 | S2 | S3 |
|---|---|---|---|
| `options` | 0 in 9271 | 0, 128; 2 or 3 in 150 parts, all with flag 8000 | 0, 128 |
| Bits 0 to 4 of the first word of a low face | 0, or 31 in 222 faces, all in parts with flag 8000 | | |
| Bits of the low faces without a meaning are 0 | 120418 of 120418 | 130007 of 130007 | 219278 of 219278 |
| Bits of the high triangles without a meaning are 0 | 43765 of 43765 | 46950 of 46950 | 56843 of 56843 |
| Triangles: byte 0x04 is the same as byte 0x05 (S1), bit 0 of it is 0 (S2 and S3) | 43765 of 43765 | 46950 of 46950 | 56843 of 56843 |
| Byte 3 of a color is 0 | 866487 of 866487 | 823008 of 823008 | 1200482 of 1200482 |
| Parts with flag 1000 and faces: all `near_colors` are the same | | 270 of 270 | 254 of 254 |
| Faces in these parts: both sides are visible | | 8647 of 8647 | 8820 of 8820 |

Neighbors without the same edge in the file:

| Neighbors | S2 | S3 |
|---|---|---|
| In a part with a vertex animation, same edge in a later frame | 101 | 599 |
| In a part with a vertex animation, difference of 1 or 2 units | 6 | 6 |
| Face at a part with flag 1000, difference of 1 unit in z | 17 | 5 |
| Other, difference of 2 units in z (entry 142) | 0 | 6 |
| Total | 124 | 616 |

For the first row, one frame gives the same edge for all neighbors between the two parts, also for those that are correct in the file. The one
exception is part 42 of entry 70 (S2), where each frame has one wrong neighbor of 166.
Neighbors that lead to a part with flag 1000: 259 in S2, 240 in S3. Neighbors of the faces in these parts: 0 in both games.

Parts with flag 1000 that have faces: 270 in S2, 254 in S3. In all of them: flag 2000, no low faces, no neighbors, no vertex animation.
In the list `water`: 259 of 259 and 250 of 250 (all levels that have the section).
10 of them have a steep face. Parts where all faces are translucent but without flag 1000: 17 in S2 (all have steep faces), 51 in S3 (19 with
a vertex animation, 17 others with steep faces, 15 flat). Outside the credits levels, 16 of the parts in S3 are almost flat (20 units or less) and have no animation: entries 100,
116, 118 and 138. All their 421 faces have ground below them. Of the parts with flag 1000, 64 of 259 (S2) and 72 of 250 (S3) have ground below all faces.

The order of the texture parts comes from a comparison of the pixels with the whole texture, in a sample of levels of each game.

Bits 12 to 15 of `page`:

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Order of the corners of a divided face | 0x80027E9C, 0x8002845C, 0x80029290 | 0x80026554, 0x80026B54 | 0x80024D18, 0x80025318 |
| Table: 8 bytes for each value | 0x8006D058, 16 values (bits 12 to 15) | 0x80062040, 8 values | 0x80065D08, 8 values |

- S1: bit 15 is 1 in all squares of 32 texels and 0 in all squares of 16 texels (75946 of 75946). `v1` is the same as `v0` in all of them. 1286 references have a value in bits 12 to 14.
- S2 and S3: bit 15 is the same in all six references of a texture (3287 of 3287, 3965 of 3965).
- The pixels of the parts were compared with the whole texture for all eight ways to turn them. Where the result was clear, the best way was the one of the table: values 1, 2, 3, 5, 6 and 7. Value 4 has
  too few parts for a comparison, so it comes from the table.

## Sky, portals and visibility

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Read the header of the sky | 0x80012D58 | 0x8001C5EC | 0x800795BC (entry 70) |
| Draw the sky | 0x8004EBA8 | 0x80029170 | 0x8001C368 |
| Select and cut the portals | 0x80050BD0 | 0x8004C66C | 0x8001EDEC |
| Draw the view of a portal | 0x8004F4BC, 0x80050240 (faded), 0x8004FEA0 (one color) | 0x800296D0 | 0x8001C8C8 |
| Level numbers | | 0x80064994 | 0x80067014 |
| Open a portal | | | 0x8007F650 (entry 153), 0x8007FD3C (entry 135) |

`animations` of a sky part (S1): 0x8004EBA8, 0x8004F4BC and 0x80050240 read the word at 0x14 and compare it with −1 after they
select the part. Both results continue at the same place, with the next part. The code of the ground (0x800258F0) compares the last word of the header of a ground part, at 0x18, with −1 in the same
way, and copies the animated vertices and colors if it is different. The word is −1 in all 6387 parts, and in the 72 parts of entry 8.

The code of S3 that draws the sky, draws the view and reads the visibility data is the same as in S2, except for addresses.

| Check | S1 | S2 | S3 |
|---|---|---|---|
| A sky part ends at the next part or at the end of the section | 6387 of 6387 | 1945 of 1945 | 2686 of 2686 |
| Vertex and color numbers of the sky triangles are valid | 243028 of 243028 | 137539 of 137539 | 200108 of 200108 |
| `limit` follows the formula with 43° or 45° (less than 0.5° of difference) | 6387 of 6387 | 1945 of 1945 | 2686 of 2686 |
| Portal ends at the next one (S3: or before it) | 29 of 29 | 69 of 69 | 71 of 71 |
| Meshes of the views have valid numbers | | 138 of 138 | 142 of 142 |
| The view is the same as in the level with the number `level` | 29 of 29 | 31 of 31 | 35 of 35 |
| `path` is a moby of class 398 | 29 of 29 | | |
| Nodes fill the visibility trees | | 45 of 45 | 83 of 83 |
| Part numbers in the trees are valid | | 45 of 45 | 83 of 83 |
| The ground part of a collision triangle is visible from its position, if the tree has the cell | | 98629 of 98641 | 125844 of 125918 |

Data behind the views of S3: 23 of the 26 different views have it, together 26696 bytes. 26616 of these bytes are in valid faces (control: 436 of
7717 pairs of vertices look like a face). 8 of the 23 views have the length of the view of level 15 (6604 bytes): levels 16, 21, 23, 25, 26, 32, 33 and 34. Their data is
the same as the view of level 15 at the same offset: all bytes in 6 of them, all except the first 8 (33) and 128 (32) in the others. In the other 15 views, the largest vertex number is
larger than or the same as in the new view, and the old faces are not in the new view (up to 2 are). The bytes were not found in another view.

Portals, more facts:

| Fact | Address or check |
|---|---|
| S1: distance to `points[0]`, colors at 0x3000 and 0x4000, levels 40 and 42 | 0x80050BD0, 0x8001364C |
| S1: haze of levels 40 and 42. The flag 0x8007591C is set by 0x8001364C. Read for the ground, animated models, models with shine, portals | 0x800261DC, 0x8001F798, 0x80020F34, 0x80050BD0 |
| S1: levels 40 and 42 have no low faces, and `far_colors` are the background color of the sky | Entries 47 and 51: all 254 and 248 parts. All other levels have low faces |
| S1: `path` below 0 | 0x80056F64. 0 of 29 portals |
| S2: distance, 0x540 below point 2, light color | 0x8004C66C |
| Point 2 is the highest | S2 39 of 39, S3 33 of 36 (2 in entry 58, 1 in entry 61) |
| `two_sided` is 0 or 1 | S2 69 of 69, S3 71 of 71 |

8 portals of S2 and 1 of S3 are not in the comparison of the views, because their level (a speedway) has no view of its own.

## Collision

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Pointer to the header in memory | 0x800785D4 | 0x800673FC | 0x8006D070 |
| Pointer to the surfaces in memory | 0x800785B8 | 0x800673E8 | 0x8006D05C |
| Read the corners of a triangle | 0x80017CB8 | 0x8001C214 | 0x8004F5DC |
| Test a line | 0x8004AE38 | 0x8003CE38 | 0x8001830C |
| Test a sphere | 0x8004BE4C | 0x8003DC64 | 0x80019138 |
| Find the ground below a point | 0x8004D5EC | 0x8003EE3C | 0x8001A310 |
| Find the visibility list | 0x8004DF24 | | |
| Effect of the surface types on Spyro | 0x80056F64 | 0x8002AAFC | 0x8003FD58 |
| Sound of the surface | | 0x80035D38 | 0x8004CCA0 |
| Type of the surface | 0x80057380 | 0x8002B078 | 0x80040954 |
| Type 7 in entry 156 (level number 42): no effect if the value is 0 | | | 0x8003FD58 |
| Type 2 in entry 104 (level number 13): bit 2 of 0x80070300 (eggs of the level) or of 0x8006C7B4 | | | 0x8003FD58 |
| Slippery slope: 0x8006A13C counts 1/60 second, limit 0x10 | | 0x8006E2FC (45), 0x8006F3DC (21) | |
| Lowest height: 0x8007037C adds 1 for each step (0x8004BDF0), limit 90 | | | 0x8003EAFC |
| Ladder: search for the types 8 and 12 | | 0x8002D328 | 0x80043194 |
| Mirror image on ice | | 0x8002A4C8, 0x8004C534 | 0x8003F194, 0x8001EC5C |
| Supercharge slope | 0x80040F68, 0x8003EA68 | | |
| Set the state of Spyro. States of S2: 9 ice, 0x31 slippery slope, 0x3D supercharge, 0x1B high jump | 0x8003EA68 | 0x800351D8 | 0x8004BEF8 |
| State code of a level, for example slippery slope, ice, ramp (S2), skateboard (S3) | | 0x8006E2FC (45), 0x8006F3DC (21), 0x8006EF64 (29) | 0x8008E030, 0x8008F910 (101) |
| Powers with a time limit | | 0x80031EAC | 0x800489CC |
| Moby is visible with its ground part | | 0x8004399C | 0x800305BC |
| Move the moving part | | 0x8004BE20 | |
| Step the collision animations | 0x8002A6FC | 0x800225F8 | 0x80020E74 |

| Check | S1 | S2 | S3 |
|---|---|---|---|
| The parts follow each other and fill the section, with less than 4 bytes between them | 35 of 35 | 41 of 41 | 95 of 95 |
| A cell leads to the start of a list | 64389 of 64389 | 45779 of 45779 | 71391 of 71391 |
| A triangle is in a list | 460654 of 460654 | 404576 of 404576 | 582396 of 582396 |
| A triangle in the list of a cell touches the cell (bounding box) | 1007571 of 1007571 | 791616 of 791616 | 1225924 of 1225959 |
| A corner is in a cell that lists the triangle | 1366644 of 1366644 | 1121933 of 1121934 | 1722818 of 1722900 |
| A corner is at a vertex of the ground (high detail) | 1030704 of 1366644 | 744928 of 1121934 | 1260856 of 1722900 |
| Surface index is below the count of `surfaces` | 125970 of 125970 | 17885 of 18115 | 24572 of 25720 |
| Size of a surface is that of its type | 112 of 112 | 100 of 100 | 146 of 146 |
| Ground part number is valid | | 133091 of 133091 | 171996 of 171996 |
| Triangle with the water flag and a ground part number: the ground part has flag 1000 | | 17992 of 18084 | 14989 of 15961 |
| Parts with flag 1000 that are not flat (more than 1 unit) | | 24 of 259 | 6 of 251 |
| Triangles that move or have an animation, without the water flag, in a part with flag 1000 | | Entries 26 and 40 | Entry 118 |
| Triangle without the water flag: the ground part does not have flag 1000 | | 101541 of 101541 | 147939 of 147939 |
| Textures whose triangles all have, or all do not have, the water flag | | 769 of 770 | 1259 of 1259 |
| Visibility list exists or is 0xFF | 34 of 35 | | |
| Collision is either in the level data or behind the marker −2 in subfile 2, never in both | | | 57 of 57 levels with a player |
| Collision animation: frames fill it, triangles exist | 64 of 64 | 88 of 88 | 216 of 216 |
| Ranges of the moving part are valid | | 151 of 151 | |

Water in ground parts without flag 1000: 92 triangles in 5 levels of S2 (entries 54, 70, 78, 82, 94) and 883 in 9 levels of S3 (entries 37, 58, 98,
100, 110, 116, 122, 160, 164). The 89 others of S3 are random data in subfile 4 of entry 156. All 883 and 58 of the 92 are faces of the
high detail ground, with 1 or 2 textures in each level. The same textures are on the ground parts with flag 1000 in 10 of the 14 levels. The one texture
with both values is 27 in entry 90 of S2: 1 of 90 triangles has the flag.

Moving part of S2: only the loader (0x8006FD4C, entry 2: makes a pointer of the offset) and the function 0x8004BE20 read the offset at 0x20 of the
collision header. The function has 5 calls: 0x80081E18 in entry 39 (overlay of 40), 0x8007F010, 0x8007F674, 0x80083D4C in entry 71 (overlay of 72), and
0x800740C4 in entry 2, only for the level number 33, which is entry 40. Each call follows a call of 0x8003C310, which moves a group of ground parts. In entry 26
the 11 groups of moving ground parts are the water, which is moved without this function. In entries 26 and 48, no difference between the triangles inside and outside
of the ranges was found (size, direction, surface, moving ground part).

Subfile 4 of entry 156 of S3, triangles 0 to 187: x and y of all 564 corners are at a vertex of the ground, each triangle is a part of a face of
its ground part, and the z of corner a is correct (188 of 188). The two z differences are random. The 10 ground parts are the same ones that the 10 vertex
animations of the scene change. Both frames of these animations are the same as the vertices in the file, so nothing moves. The scene has no
collision animation. The triangles are in the cells of the grid, so the game tests them.

Triangles that move or have an animation are not in the checks of cells, corners and flags. The 35 failures of the cells and all failures of the flag
"large" in S3 are in subfile 4 of entry 156. Entry 29 of S1 has numbers of visibility lists, but no lists.

## Models

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Table of the models by class, in memory | 0x80076378 | 0x80068C94 | 0x8006EE2C |
| Load the shared models | 0x8005B7D8 | | 0x8002B5EC |
| Select the visible mobys, turn them | 0x8001F158 | 0x80043858 | 0x80030478 |
| Draw animated models | 0x8001F798, 0x80020F34 (shine) | 0x80044504 | 0x80031124 |
| Draw static models | 0x80022A2C | 0x80046FD8 | 0x80033C5C |
| Draw Spyro | 0x80023AC4 | 0x80041DBC | 0x8003CDA0 |
| Draw the shadow of Spyro | 0x80059BC4 (inside) | 0x800496F0 (inside) | 0x8002D9BC |
| Directions of the shadow: 16 pairs (z, x), 4096 = 1 | 0x8006E268 | 0x800632CC | 0x80068C0C |
| Step the animations | 0x800522C0 | | 0x80055854 |
| Collision of mobys: triangles | 0x8004AE38 | 0x8003CE94 | 0x80018368 |
| Collision of mobys: shapes | 0x8004E3C8 | | 0x8001AD60 |
| Corrections of the vertex steps | 0x8006D614 | 0x80062674 | 0x80066274 |
| Color pairs | 0x8006E44C | 0x80064440 | 0x80066998 |
| Materials | 0x8006E3D8, 24 of them | | |
| Light of static models | 0x800770C8. Set by 0x80058C7C, turned by 0x80058CC0 | 0x80047010 | 0x80033C94 |
| Light of draw mode 2 | | 0x800455E0 | 0x80032200 |
| `time` + progress in the frame / 2 | | 0x800416A0 | 0x80055E84 |
| Ground at 8 points for the shadow of Spyro | 0x80049FAC | 0x8002F7A8 | 0x800458F8 |
| Reflection texture in memory | 0x800756F0 | 0x80066ED8 | 0x8006C4F4 |
| Draw mode "water" | | | 0x80032AB8 |
| Cutscene: header, chunk, movement | | 0x800739E0, 0x80073C64, 0x8007490C (entry 2) | |
| Dragon cutscene | 0x80014B70 | | |

The code of S3 that selects mobys and draws static models and Spyro is the same as in S2, except for addresses. The code for animated models
differs only in draw mode 0. The three tables of corrections are the same, and the color pairs of S2 and S3 are the same.

| Check | S1 | S2 | S3 |
|---|---|---|---|
| Models where every byte that is not 0 has a known meaning | 1624 of 1624 | 1866 of 1874 | 2535 of 2535 |
| Frames decoded, streams end where the format says | 66669 | 207851 | 105121 |
| Vertex numbers of the faces are valid | 632900 of 632900 | 2752509 of 2752509 | 1857980 of 1857980 |
| Color numbers are valid | 628816 of 628816 | 2713193 of 2713193 | 1775755 of 1775755 |
| A patched face list has the same faces and vertices | 1861 of 1861 | 1189 of 1189 | 316 of 316 |
| `radius` covers all vertices | 2880 of 2880 | 16840 of 16840 | 10398 of 10398 |
| A sound of a frame is in `sounds` | 66664 of 66669 | 207851 of 207851 | 105119 of 105121 |
| Triangles of collision models have valid vertices | 2904 of 2904 | 4016 of 4016 | 6185 of 6185 |
| Vertices of a collision model do not depend on others, in frames that use it | 873 of 873 | 2623 of 2644 | 6662 of 6871 |
| Animations of Spyro in the levels fill their block | 181 of 181 | 321 of 321 | 292 of 292 |
| Such an animation is absent in the shared model | 181 of 181 | 321 of 321 | 292 of 292 |
| Shadow of Spyro, front and back: correlation with the farthest vertex, all frames | 0.99 (5066 frames) | 0.98 (5050) | 0.98 (4182) |
| Every byte that is not 0 in the chunks of a cutscene has a known meaning | | 58 of 58 | 20 of 20 |

The table has the models of the credits levels too: entry 93 (S1), 188 (S2) and 184 (S3). The next counts are without them and without cutscenes.

| Check | S1 | S2 | S3 |
|---|---|---|---|
| Triangles with flag 4 that have valid color numbers or a normal with a length of 120 to 134 | | 12822 of 12822 | 32173 of 32173 |
| Those with valid color numbers | | 9664 | 29761 |
| Parts where `bounds` are 5/16, 1, 19/32 and 25/32 of `bounds[1]`, with a difference of at most 2 | | 1194 of 1194 | 2509 of 2509 |
| Animations where `time` increases by (`duration` + 1) / 2 in each frame | | 1636 of 1646 | 2973 of 2977 |
| `low` = `high` | 2878 of 2878 | 96 of 2430 | 314 of 5600 |
| Mobys with a negative `draw_range` in the file | 0 | 0 | 0 |

Materials of S1: 0x80023104 makes the colors of the `normals`, 0x8002353C the color of a face with flag 1. The code for flag 2 (0x80023720) uses the
color pairs. The bytes behind the 24 materials are another table (0x8006E438), which the code of some levels reads as single bytes. In the files,
mobys whose model has faces with flag 1 and without flag 2 have `shine` = 2 (19 of 19). The code sets it for new mobys.

`time`: only the overlays call the function that reads it, 168 times in S2 and 291 times in S3.

The directions of the shadow are the same in all three games. The other 6 radii have a correlation of 0.79 to 0.95 with the vertices.

Collision with vertices that depend on others: 21 frames of S2 and 209 of S3. The tests of triangles and shapes skip a moby if
the pointer at 0x08 is 0 (S3: 0x8001AF08). Two functions set this pointer from the current frame: 0x80041438 and 0x80041538 with bit 0 (S2),
0x80055C24 and 0x80055D24 with bit 0 (S3). The default branch of the function that makes a moby calls the first one (entry 167: 0x80087ABC), and
the function that sets the animation (0x80034F80) does not change the pointer.

| Pointer | S2 | S3 |
|---|---|---|
| Set to 0 | 11 frames. Classes 160 (0x80078904, entry 25) and 373 (0x8007A8DC, entry 65) | 74 frames. 0x800391E8 (classes 107, 121, 177, 324, 595), 0x8008849C (entry 137), 0x8007F7A4 (entry 127, class 673), 0x8007FBD4 (entry 167, class 445) |
| Not set to 0 | 4 frames. Class 33 (0x8007970C, entry 21) | 81 frames. Class 753 (0x8007CF38, entry 167), class 297 (state 6, in 0x80083760, entry 165), class 445 with animation 1 (0x8008CD50, entry 171) |
| No code of the class or its level selects the animation, and the mobys start with animation 0 | 6 frames. Classes 659, 688 | 54 frames. Classes 40, 140, 324 (animation 7), 445 (entry 166, animation 1), 746, 747, 757 |

The effect in the running game was not tested.

Angle of a reflection: 0x800222C0 (S1), 0x80045A60 (S2). The part that is the same for a moby is made at 0x80022714 (S1), 0x8004565C
(S2) and 0x8003227C (S3): (depth << shift) / 64 + camera angle / 8, the camera angle at 0x80076E20, 0x80067ECC and 0x8006E040 with 4096 for one turn.
S1 has the axes of the world in the axes of the camera at 0x800770E0 (made by 0x80058BD8). S2 and S3 turn the vertex with the matrix
of the moby. It was not compared with a picture of the game.

Bytes behind the colors of a cutscene model: the faces start at `color_table` + 8 × `colors` in all 557 + 159 animated models. The bytes were cut
into pieces of 16 bytes with at least 8 different values. 5474 of 6092 pieces (S2) and 1930 of 2030 (S3) are also at another place of the
same entry, nearly all in the chunks. Pieces with the same bytes in a random order: 0. The loader sets `low_faces` and `low_colors` to 0 (S2: 0x80073C64).

Second face list of Spyro: it is at 0x316B8 (S1), 0x20AEC (S2) and 0x20A28 (S3) in the shared model, and with its colors it fills
the model to its end. It uses all vertex numbers from 0 to 254 and all colors from 0 to 63. In S1, 99 of its 107 different textures are also in the
used list. The shapes agree: 188 edges with one face, 12 with 3, 1 with 4 and 1 with 6 in all three games; the number of edges with two faces is 321 and
296, and the difference of 25 is the number of additional quads. No other animated model has 255 vertices and 320 triangles.

`unused_06`: no load from the header of an animation in the code of S2 and S3 uses offset 6. The function that draws animated models
reads the fields around it one by one. The 49 animations with 0 are in entries 24 (class 44), 32 (class 143) and 72 (classes 688 and 732).
Their `radius` agrees with their vertices as in the other models of these entries, so the value does not change the size.

The 8 models of S2 with other bytes are in cutscenes. They have unused data. The kinds, sides and textures of the models were also inspected in pictures of
some levels of each game.

## Mobys

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Pointer to the mobys in memory | 0x80075828 | 0x80066F14 | 0x8006C550 |
| Read the mobys | 0x8001364C | 0x8001C734 | 0x8002B810 |
| Select the active mobys, also with their groups | 0x80051FEC | 0x80040E94 | 0x80055680 |
| Select the mobys to draw | 0x800521C0 | | |
| Put a moby in the grid of cells, take it out | 0x800526A8, 0x80052568 | 0x80041438 | 0x80055C24 |
| Test a sphere against the mobys of the cells, set `hits` | 0x8004E3C8 | 0x8004055C | 0x8001BA30 |
| Set `ground_part` when the level starts | | 0x8001C734 | 0x8002B810 |
| Pointer to the groups | 0x800757F8 | 0x800670E0 | 0x8006C730 |
| Set the model state of a moby | 0x800526A8, 0x800529CC | 0x80041438 | 0x80055C24 |
| Part and color of the gems | | 0x8006440C | 0x80066964 |

| Check | S1 | S2 | S3 |
|---|---|---|---|
| `data` is in the section behind the mobys or in the groups, and is in the list of pointers | 4877 of 4877 | 5200 of 5200 | 8386 of 8386 |
| Animation and frame, or part, exist in the model of the class | 4347 of 4347 | 4418 of 4418 | 6957 of 6957 |
| Moby with a `group` is in the list of that group | 270 of 270 | 584 of 584 | 1839 of 1839 |
| `ground_part` is a part of the ground | 2436 of 2436 | | |
| Moby with collision below it is at most 1 ground unit above or below it | 3331 of 4308 | 3381 of 4386 | 4995 of 6622 |

The rotation was compared with the matrices in the memory of the running game: 190 mobys of S2 and 264 of S3 are the same (difference of at most
12 / 4096). The 17 others were turning. The scale was tested with mobys whose origin is above their lowest vertex: with the scale 1, 371 of 1232
touch the collision. With half or twice the size, 72 and 40 do.

## Classes and items

The code of a class is in the overlay of each level. S1 and S2 have one loop with a comparison tree or a jump table on the class. S3
has a table of functions: its address is the third word of the overlay.

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Read the gems of a level | 0x8001C0E8 | 0x80039714 | 0x80029EF0 |
| Drop the content. S1: also the chance of a life or a butterfly. S2: `bounces` 3 or 0 | 0x8003ABC0 | 0x80039334 | 0x80036A68 |
| Count a gem | | | 0x80036E60 |
| Use `returns` when the level starts | 0x8001364C | 0x8001C734 | 0x8002B810 |
| Store that a moby was defeated | 0x8003B7C0 | 0x8004C3D4 | 0x8003BA00 |
| Mark as collected | 0x8003B7C0 | | 0x80036E60 |
| Flame | 0x80048D10 | 0x8002F08C | 0x800451C4 |
| Charge: mask 20000, fast charge 60000 | 0x8003FE40 | 0x800351D8, word 0x8006A128 | 0x8004BEF8, word 0x80070458 |
| Hit from above | | 0x80032AB4 | 0x800494A8 |
| Which character the player controls: 1 is Sheila | | | 0x80070574, set at 0x800473E4 |
| Point in a box | 0x80038C4C | | |
| Difficulty, counters of the eggs. The time counts in 1/60 second (0x8006C5F4, 900 for 1), the pause without the controller is 0x8006C584 | | | 0x80050B90, 0x80050F18 |
| Bit of the difficulty, content of collected mobys | | | 0x8002B810 |
| Shake table of S1 | 0x8006E638 | | |
| Seconds of the speedway: class 345 to 347 adds (class − 344) × 60 to the timer | 0x800804C4 (20) | | |
| Timer of the speedway, shown divided by 60 | 0x80075840 | | |
| Gems of each level index, collected | | | 0x80071A10, s32 |
| Prizes of entry 170: classes 117, 40, 224, 517 | | | 0x8007BD70, 0x8007EE20, 0x80081180, 0x80083CD0 (171) |
| Flags of these prizes, one byte each | | | 0x8007159E, 0x8007159F, 0x800715A6, 0x800715AD |
| Gems of a prize do not count: test of the class that dropped them | | | 0x800763AC (171) |
| Counters of the eggs, 6 bytes for each level index | | | 0x800716AC |

Gnasty Gnorc: no code reads the words 0x0C, 0x10, 0x24 to 0x4C and 0xB8 of his data. The words 0x3C to 0x4C are 28 to 32. His path 00 has 34 points, and he is
slower from point 29 on (0x8007E660, state 5).

Code of single classes, in the overlay of one level:

| Class | S1 | S2 | S3 |
|---|---|---|---|
| Gem | 0x8007F858 (10) | 0x800706D0 (17) | 0x80074C50 (99) |
| Spawn point | 0x8007E790 (12) | 0x80079618 (19) | 0x8007AE4C (101) |
| Respawner | 0x80083A94 (10) | 0x800712E8 (15) | 0x80079820 (99) |
| 194, 195, 174 | 0x800829FC (10), 0x80085630, 0x80084C68 (12) | | |
| 200, 201, 203 | | 0x80073464 (15), 0x800748E4 (19) | 0x80077488, 0x80077748 (99) |
| 206, 207, 209, 563 | | 0x8008106C, 0x800734C4 (35), 0x8007396C, 0x80075040 (15) | |
| 205, 206, 207 | | | 0x800781D0 (105), 0x800789F0 (125), 0x800793C4 (143) |
| Egg thief, egg | 0x8007F108 (12) | | 0x800821F8 (99) |
| Gnasty Gnorc (161) | 0x8007E660 (76) | | |
| Class 204 copies field 20 of a soldier (203) to its timer 14 | 0x80081DF8 (64) | | |
| Class 271 writes field 2C of class 253 | 0x800860D8, 0x8008624C (36) | | |
| Class 497: particles at moby 30 | 0x800839C0 (42) | | |
| Class 73: start values 30 and 4C are copied to the timers 34 and 50 of its group | | 0x8007C354 (35) | |
| Class 562: moby 28 | | 0x80083014 (19) | |
| Class 999: waits for the hits of the surface, makes the pieces | | | 0x80082590 (105), 0x80083124 (119) |
| Hits of a breakable surface: word 4 of the surface | | | 0x80042224, 0x80045754, 0x80049528 |
| Class 1022: fields 44 and 48 | | | 0x80052918, 0x80053374 |
| Class 993: ground animation for the first egg of a level | | | 0x8007ADE0 (101) |
| Class of the ice around a frozen moby | | | 0x8008838C (137) |
| Memory for the wave of an explosion (class 1020) | | | 0x8008D8F0 (107), 0x8008958C (165), 0x80088E08 (161), 0x80091FDC (171) |
| Class 91: moby 04 | 0x8007F550 (58) | | |
| Class 217: timer after 14000 gems | 0x800806CC (78) | | |
| Class 250: fields 1C and 24 | 0x80082B5C (10) | | |
| Class 339: list of mobys at 14 | 0x80083DFC (10) | | |
| Class 497: field 18 | 0x800837CC (42) | | |
| Class 9: field 0C | 0x8007DDAC (12) | | |
| Class 62: field 24 | 0x8007CDAC (62) | | |
| Class 66: field 18, read by class 285. Class 285: field 10 | 0x80083678 (40) | | |
| Classes 102, 170: field 14 | 0x8007E130 (54) | | |
| Class 122: field 00 | 0x8008077C (60) | | |
| Classes 142, 241: fields 20 and 30 | 0x8007FF28 (64) | | |
| Class 217: field 00 starts the ending 3 | 0x800806CC (78) | | |
| Class 250: fields 28 to 34, 3C and 40, read by the cutscene of the dragon | 0x8002F3E4 | | |
| Class 270: fields 20 and 30 | 0x80085590 (34) | | |
| Class 271: field 34 | 0x800866E4 (34) | | |
| Class 294: field 24 | 0x80082F30 (52) | | |
| Class 300: flags 08 | 0x800836E0 (10) | | |
| Class 403: field 00 | 0x80081D60 (50) | | |
| Class 1: field 14 | | 0x800707F8 (15) | |
| Class 38: field 24 | | 0x80076804 (35) | |
| Class 73: fields 60 and 74 | | 0x8007C998, 0x8007C9B0 (35) | |
| Class 92: field 00 | | 0x8007D394 (23) | |
| Class 97: field 84 | | 0x8007A954 (37) | |
| Class 147: fields 04 and 14 | | 0x8007D33C (37) | |
| Class 191: field 1C | | 0x8007CEF8 (41) | |
| Class 197: field 34 | | 0x8007ED20 (41) | |
| Class 269: field 30 | | 0x80079FB0 (65) | |
| Class 272: fields 18 and 1C | | 0x80073EE0 (15) | |
| Class 365: field 44 | | 0x80077C70 (15) | |
| Class 382: field 10 | | 0x80077FEC (45) | |
| Class 409: fields 10, 12 and 28 | | 0x80076EF8 (55) | |
| Class 440: fields 0C, 10 and 14 | | 0x8007DBC0 (23) | |
| Class 443: field 08 | | 0x8007FFD4 (37) | |
| Class 460: field 58 | | 0x80075600 (17) | |
| Class 559: field 18 | | 0x800772EC (17) | |
| Class 711: field 14 | | 0x80078C48 (63) | |
| Class 1043: field 00 | | 0x80081244 (59) | |
| Class 1052: field 22 | | 0x8007F1AC (69) | |
| Class 126: fields 68 and 104 | | | 0x8007A3F0, 0x8007ABA0 (111) |
| Class 17: fields 00 and 04 | | 0x80071DE0 (51) | |
| Class 40: field 10 | | 0x80077D0C (35) | |
| Class 392: list of the seeds and number in each round | | 0x8007CDFC (47) | |
| Class 422: field 34 | | 0x800787E4 (45) | |
| Class 1: field 10 | | | 0x80074C50 (99) |
| Classes 30, 83: fields 14, 18 | | | 0x80083BFC, 0x80085C4C (123) |
| Class 41: field 24 | | | 0x80079810 (153) |
| Class 43: field 34 | | | 0x8007B864 (139) |
| Class 44: fields 44, 90 | | | 0x8007C438 (139) |
| Class 45: field 07 | | | 0x8007CB70 (107) |
| Classes 48, 714, 268: roll on the path | | | 0x80084FE8 (145), 0x800835A4 (163), 0x800843A0 (135) |
| Class 61: field 44 | | | 0x80082D3C (125) |
| Class 75: field 44 | | | 0x80079D08 (147) |
| Class 88: field 00 | | | 0x8007C2C8 (105) |
| Class 138: field 2C | | | 0x8007BA74 (111) |
| Class 155: field 48 | | | 0x80084044 (139) |
| Class 174: field 0C | | | 0x8007CAA4 (165) |
| Class 188: field 40 | | | 0x80079A30 (103) |
| Classes 220, 975: field 12 | | | 0x8007DF90 (159) |
| Class 263: field 20 | | | 0x80087EEC (121) |
| Class 270: field 24 | | | 0x80085480 (139) |
| Class 376: field 44 | | | 0x8007A540 (145) |
| Classes 382, 521, 600: kind of a butterfly | | | 0x8007CC40, 0x8007DE90 (115), 0x8007D650 (133) |
| Classes 384, 545: field 5C | | | 0x80084D54, 0x8008B2DC (143) |
| Classes 420, 421, 422: side of the building, grid, turn | | | 0x80087104, 0x80087FC4, 0x80088F6C (107) |
| Class 536: field 30 | | | 0x8007A3C0 (131) |
| Class 576: field 38 | | | 0x8007EEF4 (161) |
| Class 589: field 00 | | | 0x80080BF8, 0x80080D88 (161) |
| Class 605: field 20 | | | 0x80082E98, 0x80082FCC (161) |
| Class 652: fields 58, 5C | | | 0x800807FC (157) |
| Class 710: field 14 | | | 0x80081F14 (115) |
| Classes 729, 732: field 3C | | | 0x800899A0 (139), 0x80082100 (119) |
| Classes 753, 757: UFO that Spyro rides | | | 0x8007CF38, 0x8007FBD4 (167) |
| Class 965: fields 04, 08 | | | 0x80081010 (157) |
| Class 985: field 04 | | | 0x8008E060 (143) |
| Class 1021: limit of the area where Spyro can fly | | | 0x8003F6F4, 0x800850F4 (121) |
| Class 1023: field 08 | | | 0x80081CAC (99) |
| Class 528: fields 10 and 28 | | 0x8007C9D0 (61) | |
| Counters on the screen: classes 103, 117 | | | 0x8007ECB4 (139), 0x8007CF98 (171) |
| Class 298: field 34 | | | 0x80083F9C (107) |
| Class 575: makes the bones; class 574: takes its place from two vertices of 575 | | | 0x8008E278, 0x8008DAF4 (121) |
| Class 1013: aims the beam | | | 0x80086514 (137) |
| Class 999: field 18 | | | 0x80083124 (119) |
| Characters at a gate of a sublevel: classes 15, 57, 89, 99, 233 | | | 0x8007A4D8 (107) |
| Class 33: field 34 | 0x8007F108 (12) | | |
| Class 194: field 04 | 0x80082A04 (10) | | |
| Spike: textures 0 to 9 at 0xA8 of his data, read by class 994 | | | 0x80082E44 (131) |
| Scorch: places at 0x60 of his data, read by class 697 | | | 0x8007E824 (149) |
| Scorch: directions at 0xB8 of his data, read by class 707 and given to class 361 | | | 0x8007FC30, 0x8007B3B4, 0x8007B4CC (149) |
| Class 56: code of the class, start values. No creation in the overlay has this class | 0x8007E3C0, 0x80084F90 (60) | | |
| Class 91 makes class 104, which makes the puffs of class 77 | 0x8007F550, 0x80080D60 (58) | | |
| Trail of class 104: list of points, code that draws it | 0x80078658, 0x800189F0 | | |
| Class 122 makes class 124 | 0x8008077C, 0x80080CA8 (60) | | |
| Class 203 makes the six pieces of class 215 | 0x8008121C, 0x8007CA5C (64) | | |
| Gnorcs that only a flame hurts (mask 90000): classes 66, 115, 147, 148, 166, 184, 198, 200, 467 | 0x8007EC70 (40), 0x8007DA98 (14), 0x8007ECAC (74), 0x8007F488 (74), 0x8007F9E8 (14), 0x80084470 (24), 0x8007F988 (28), 0x80080298 (72), 0x80083798 (48) | | |
| Gnorcs that a flame does not hurt (mask A0000): classes 28, 35, 231 | 0x8007BAE8 (50), 0x8007C92C (48), 0x80080DDC (28) | | |
| Gnorcs with a shield: classes 165, 186 | 0x8007EE48 (14), 0x80084B78 (24) | | |
| Gnorcs with barrels: classes 199, 200, 201 | 0x8007FEA0 (72), 0x80080298 (72), 0x800806C4 (72) | | |
| Classes 298, 161 | 0x80081768 (62), 0x8007E660 (76) | | |
| Dogs and turtles change their class with the lamp: classes 50, 51, 53, 54, 122 | 0x8007C840 (60), 0x8007D210 (60), 0x8007DA80 (60), 0x8007DDD4 (60), 0x8008077C (60) | | |
| Cannon shot changes the form: classes 92, 130 | 0x80080080 (58), 0x800840F0 (58) | | |
| Classes 45 and 46: one code, the mask depends on the class | 0x8007C480 (66) | | |
| Angle and number of the hits: classes 370, 371, 335 | 0x80081378 (30), 0x800821A0 (30), 0x80080814 (18) | | |
| Hits of the classes 203, 305 (mask 80000) | 0x8008121C (64), 0x80085874 (38) | | |
| Phases of Metalhead and the poles: classes 48, 65. Test if a group is gone | 0x8007CAD4 (54), 0x80080768 (54), 0x8003B0DC | | |
| Big apes break a pole: classes 101, 170 | 0x8007E40C (52), 0x8007F5F0 (54) | | |
| Hits that open the chests: classes 174, 194, 195, 312, 329, 390, 401 | 0x80084C68 (12), 0x800829FC (10), 0x80085630 (12), 0x80087EEC (24), 0x800851CC (16), 0x80085A74 (16), 0x80089388 (22) | | |
| Hits on the targets of the flights: classes 78, 299, 308, 397, 407, 408 | 0x8007E018 (20), 0x8007FEF0 (20), 0x80080098 (20), 0x80081580 (32), 0x80081D10 (20), 0x80081E70 (20) | | |
| Dragon pads set the new start point: classes 331, 332, 333 | 0x80083BB0 (10), 0x80088D40 (22), 0x80089A3C (34), 0x80059474 | | |
| Entrances of the home worlds: classes 49, 208, 350 | 0x8007F3CC (10), 0x800816C0 (70), 0x8008460C (10) | | |
| Orb, extra life or butterfly instead of a gem | 0x8003ABC0 | | |
| Class of each character of a text | 0x80018054 to 0x80018134, 0x800181AC | | |
| Splash and bubbles for each color of a liquid: classes 477, 363, 507 and 405, 364, 508 | 0x8006EA34 | | |
| Chest and dragon at the counters: classes 471, 473, 506 | 0x8001973C, 0x8001A40C | | |
| Seconds that a target adds: classes 345 to 347 | 0x800804C4 (20) | | |
| Fairy who catches Spyro: class 109 | 0x8007FD9C (38) | | |
| Class 197: made by class 186. Class 17: no code makes it | 0x80084B78 (24), 0x8007D79C (20) | | |
| Pieces that jump and fall, for example | | class 24: 0x8007065C (36), class 146: 0x80075DC4 (64), class 274: 0x8007642C (40) | class 29: 0x8007AD10 (120), class 306: 0x80079088 (98), class 235: 0x80081DBC (104) |
| Talismans: classes 109, 215 to 219 and classes 148, 212 to 214, 220 to 222, 252 | | 0x800719E4 (16), 0x80071D44 (34) | |
| Class of the pieces from the moby data | | classes 525, 526 | classes 945, 965, 999 |
| Balls that Spyro spits | | 0x80030720: classes 706, 624, 483, 504 | 0x80046A04: classes 483, 707 |
| No code makes the class: only the setup of a new moby has the number, or no code has it | | class 111: 0x8007EAB4 (46); class 713: 0x8008837C (70) | class 989: 0x80083C9C (130); classes 293, 752 |
| Classes 145, 146: made by class 106 | | | 0x80080AFC, 0x80080B28 (138) |
| Class 681: made by the classes 368, 382 | | | 0x8007A45C, 0x8007C1C8 (150) |
| Classes 400, 406; 403; 480; 802: code in the overlay of a cutscene | | | 0x800749E4 (19), 0x80074788 (19); 0x800747DC (61); 0x80074D94 (46); 0x80074788 (28) |
| Mobys that burn: classes 157, 206, 336, 475. Lamps 129, 205 | 0x8007ED70 (14), 0x80085E94 (24), 0x80083D10 (10), 0x80087CA0 (46), 0x8007ECF0 (14), 0x8007FE28 (28) | | |
| Class 466: runs into the trap, shocked by the floor, hit by a shot. Class 453 has the same code for the trap | 0x8008752C (46), 0x8008649C (52) | | |
| Class 461 switches the electric floor: table of the floors, 1 = on | 0x800777C0 | | |
| Class 28 closes the trap, class 487 | 0x8007BAE8 (50) | | |
| Class 181 (key) moves to its lock, class 185: the moby with the number in field 28 | 0x80080590 (76) | | |
| Content of a moby of class 351: dropped by the classes 314, 339, 371, 495 | 0x8007FCD8 (18), 0x80083DFC (10), 0x800821A0 (30), 0x80082824 (42) | | |
| Class 1042 only calls the function that makes particles (0x800670FC). Class 1058: 10000 gems, ground animation 3 | | 0x8007E268 (51), 0x8007BC78 (69) | |
| Classes 972, 981: test the mobys of the room or group, then start a ground animation. They make no mobys | | | 0x8008280C (151), 0x80082D50 (115) |
| Class 625: the group has only mobys of class 551 | | | 0x80080F30 (151) |
| Class 413 makes class 502 | 0x800865E4 (16) | | |
| Sound and particles in the shape of a moby that goes away | 0x800385BC, 0x800530C0 | | |
| Class 397 becomes class 399 | 0x80081580 (32) | | |
| Class 225 aims at class 417. Class 417 starts ground animation 0 and makes the pieces 454, 455, 456 | 0x80086964, 0x80089668 (22) | | |
| Class 220 makes 4 mobys of class 221. No model has class 220. Class 221 has a model in both levels | | | 0x8007DF90 (159), 0x80082FE0 (165) |

| Check | S1 | S2 | S3 |
|---|---|---|---|
| A class has code in all its levels, or in none | 205 of 205 | 421 of 421 | 506 of 506 |
| Sum of the gems is equal to the table | 30 of 30 | 21 of 21 | 33 of 33 |
| Owner of a spawn point exists | 253 of 253 | 190 of 190 | 575 of 575 |
| `counter` is behind a spawn point and 0 | | 190 of 190 | 575 of 575 |
| Data of a gem has 24 bytes | 1447 of 1447 | 1669 of 1669 | 2044 of 2044 |
| `content` is 56 | 0 of 4877 | | |
| `key` is a moby of the class of the key | 13 of 13 | | 4 of 4 |
| A path ends at the next moby data | 21 of 21 | | |
| Target of a rocket is a safe | 9 of 9 | | |
| A path with values that the class does not read is a copy (184, 186, 286, 100, 101; 80, 182, 192, 392) | 21 of 21 | 11 of 11 | |
| Value of a path is the point where the moby goes away (518, 667) | | | 3 of 3 |
| Shake table is the same as in S1 | | 301 of 301 | 398 of 398 |
| Class of a respawner is in the level | 19 of 19 | 23 of 23 | 31 of 32 (one is −1) |
| Number of an egg is unique and below the number of eggs | | | 70 of 70 |
| Egg with a counter is in the part of the level that the table gives | | | 16 of 17 |
| The code of the level adds to the counter of an egg of kind 2 | | | 29 of 29 |
| Number of a prize is unique in its class, from 0 | | | 19 of 19 |

## Dialogue and behavior

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Can Spyro talk to a moby | | 0x8003A98C | 0x80037BBC |
| Start a talk, read the text | | | 0x800512E4 |
| `start`: at any value except 0 the talk starts without the button | | 0x8003A98C | 0x80037BBC |
| Number of steps since the level started | | 0x80067008 | 0x8006C640 |
| Sergeant Tub (class 190): more than 3600 steps | | 0x800733A4 (41) | |
| Commands before a text | | 0x8003A0D8 | 0x80037324 |
| Command 3B: flag 0x8006C798, read at 0x80051C1C | | | 0x80037324 |
| Commands after a text | | 0x8003A568 | 0x80037768 |
| Speech of a text | | | 0x8005077C |
| Sign that Spyro can talk, `sign_height` | | 0x80074CF0 (entry 15) | 0x8008336C (entry 99) |
| `gives` as the number of a price | | class 119 | 0x8007ADE4 (entry 105) |
| `gives` agrees with the menus of Moneybags | | 12 of 12 | 14 of 14 |
| `gives` agrees with the commands 02 to 09 | | 231 of 231 | 296 of 296 |
| Dialogue in the entries 37, 40 and 67: all texts are empty, and a moby of the level has the same class, name, `speaker`, `gives` and number of texts | | | 20 of 20 |
| Code that reads byte 1 (`gives`) of a moby with dialogue | | classes 119, 174, 254, 329, all as a price | classes 180, 198, as a price |
| Code that reads `id` | | none, in the shared functions and in the 65 classes | |
| Speech records of entry 134, speaker 6 | | | Sectors 111158 (1568, channel 0) and 111164 (1664, channel 1). No other record has the same audio |
| Command 01 gives the talisman | | 0x8003A0D8: flag 0x80066F44; 14 texts in 14 levels, 14 classes | |
| Flags of the level | | classes 365, 292, 562, 49, 182, 1041, 198, 192, 190, 431, 138 | |
| Point in a box | 0x80038C4C | 0x8003873C | 0x80036220 |
| Wall of a fence | | 0x8003BE50 | 0x800382F4 |
| Point in a fence | | | pointer at 0x80074414, for example 0x800925C8 in entry 121 |
| Follow a path | 0x80039E94, 0x8003A420 | 0x80037FCC | 0x80035A80 |
| Read `value` of a path point | 0x800807E0 (entry 16, class 23) | 0x8007FF94 (entry 39, class 374), 0x8007AE24 (entry 61, class 487), 0x800794C4 (entry 17, class 578), 0x80079AA4 (entry 45, class 422) | 0x8008737C (entry 139, class 552), 0x8008247C (entry 171, class 379), 0x8007F274 (entry 121, class 560), 0x8007B11C (entry 111, class 126), 0x8007D4C4 (entry 171, class 117) |
| The same, more classes | | 0x80075B70 (entry 61, class 494) | 0x8007BEB4 (entry 147, class 135), 0x8007EAB0 (entry 99, class 432) |
| A spirit changes to another path | | class 104 | |
| Set `active` | | 0x80040E94 | 0x80055680 |
| Sound only for an active moby | | 0x80050648 | |
| Read `hit_angle` | | classes 122, 127 | 0x80038BF8, 0x80038F14 |
| Wander | 0x80039AA8 | 0x800399C0 | 0x80037168 |
| Spirits fly to the power-up gate | | 0x80037608 | |
| Code of the power-up gate (entry 17) | | 0x80075600 | |
| Count down the time of a power, by the time since the last step | | 0x80031EAC | 0x800489CC |
| Usual speed 0x1900 of the high jump | | 0x8006EEEC (21) | |
| Extra time of superfly on easy: bit 2 of 0x80070300 (eggs of the level) or of 0x8006C7B4 | | | 0x80079FBC (99) |
| Name of a portal: angle of the camera, `both_sides` | | | 0x80080E80 (99) |
| Use the gate of a sublevel; `state` and `flag`; state of Spyro | | | 0x80052918, 0x80053374 |
| `value` of the kangaroo (class 26), Shorty (393), trolley (371), flying saucer (594) | | classes 26, 393, 371, 594 | |
| Step of the hit block: bounce at a wall, `row`, `turn` | | | 0x80035194 |
| Movement flags 8 and 17: only the function that follows a path | | | 0x80035A80 |
| Start a ground animation | 0x8002B390, 0x8002B444 | 0x8002365C, 0x80023710 | 0x80021ED8 |
| Count down a timer | 0x80037F90 | 0x80037EF0 | 0x800359A4 |
| Fly away after a hit, `moby_radius` | 0x80039910, 0x80039688 | 0x800379F4 | 0x80035030, 0x80035194 |
| Go to the fight of the homeworld: level number + 16 | | 0x8001A290 | |
| A new shot takes a buffer of class 1031 | | 0x80083760 in entry 19, the same code in each level | |
| Start a beam | | 0x800505B8 | 0x80050B00 |
| Draw a beam. It reads the texture | | 0x8004BAA4 | 0x8002FEE0 |
| Start the hit block | | | 0x80038BF8, 0x80038F14 |
| Movement flags | | | 0x80035EE0, 0x80038000 |
| Fly with the flight block | | | pointer at 0x800743E8 |
| Pointers to functions of the level, at the start of the overlay | | | 0x800742DC to 0x8007447C |
| Mobys of each group | | 0x800670E0 | 0x8006C730 |
| Code of the power-up gate, portal, gate of a sublevel (S3) | | | classes 460, 988, 1022 |
| Spirit of an enemy | | 0x80037608 | |
| Start a sound with `sound_range` | 0x80055A78 | | |
| Time of the superflame from a moby: 0x80078768 loses the elapsed time in each step | classes 142, 227, 241 | | |
| Time of a power that Sparx gets: set by class 382, counted by class 368 | | | classes 368, 382 |
| Shared counter that gives a moby its number | | class 128 | class 1011 |
| Shared words of the racers | | | classes 303, 610, 680, 718 |
| Places on the model where fragments start (argument of the function that makes them) | | | classes 69, 140, 184, 254, 280, 291 |

The types of the fields in Appendix F come from the code of each class. Then each type was tested with all mobys of the class.

| Check | S1 | S2 | S3 |
|---|---|---|---|
| `moby`: the moby exists, or −1 | 1408 of 1408 | 1609 of 1609 | 3505 of 3505 |
| Path: header and points are valid | 917 of 917 | 1049 of 1049 | 647 of 647 |
| Way of a racer: the new path exists and has the point | | | 30 of 30 |
| Path of a spirit: the last `value` names an earlier path and one of its points | | 99 of 99 | |
| `substate`, `hit_angle` are 0, `active` is 0 (S2, S3) | 4877 of 4877 | 5200 of 5200 | 8386 of 8386 |
| Box: sizes and angle are valid | 370 of 370 | 245 of 245 | 2080 of 2080 |
| Hit block: `effect` is −1 or a class, speeds, `radius` and `gravity` are in the usual range | | | 1437 of 1438 |
| Wander: `zigzag`, `zigzag_step`, `zigzag_side` are 0. All 15 calls of the function are in the 8 classes with this block | 99 of 99 | | |
| Hit block: `flags` is 1, `turn` is 0 | | | 1436 of 1436. One moby of class 576 (entry 160) has zeros in place of the block |
| Flight block: angles, `speed`, `turn` and `reach` are in the usual range | | | 91 of 91 |
| Fence: order of the corners | | `side` 1: 15 clockwise. `side` 0: 8 counterclockwise | `side` 1: 41 clockwise. `side` 0: 44 clockwise, 8 counterclockwise |
| Power-up gate: 0x5C (S2), 0x04 (S3) are 0 | | 25 of 25 | 12 of 12 |
| Fence: each wall ends at the next corner, the normal has the length 1024, `distance` fits, all corners are inside `radius` | | 226 of 226 walls, 23 fences | 1115 of 1115 walls, 93 fences |
| Texture of a beam: corners, palette and page are valid | | 55 of 55 | 68 of 68 |
| Group: it has mobys in the level | | 10 of 10 | 77 of 77 |
| Dialogue: every prefix has exactly the size of its commands, all texts are ASCII | | 243, 768 texts | 330, 1244 texts |
| A command leads to a text of the same moby | | 755 of 757 | 920 of 940 |
| Mobys with dialogue where `last` is 0xFF | | 12 of 243 | |
| A menu has a line for each option | | 80 of 80 | 98 of 104 |
| A price exists | | 13 of 13 | 14 of 14 |
| Speech of a text exists | | 678 of 678 | |
| A speech record belongs to a text | | 563 of 564 | 733 of 735 |
| Number of a crystal dragon is one of the cutscenes of the level | 79 of 79 | | |
| Normal of a ring, an arch or a door has the length 1024 | 48 of 48 | 28 of 28 | |
| The plane of an arch or a door goes through its moby (distance below 70) | | 28 of 28 | |
| `level index` of a portal text is a level of that homeworld | 29 of 29 | | |
| `level index` of the portal titles is 0 to 28, and all 29 levels have one | | 39 titles | |
| Power-up gate: `path_count` is the number of offsets, the bytes up to 0x58 are 0 | | 25 of 25 | |
| Power-up gate: the enemies of the level have at least as many spirits as it needs | | 19 of 19 levels | |
| Power-up gate: `kind` and `content` always go together | | 25 of 25 | |
| Sum of the orbs of all levels is 64 | | yes | |

## Cutscene

| Check | Result |
|---|---|
| Number of the cutscene (S2): code 0x80073E48 (entry 2), table 0x80064914 | 58 of 58 entries have a number |
| Chunks cover the entry from `first_chunk` to its end | 78 of 78 |
| `chunk_count` = `tick_count / 60`, rounded up | 78 of 78 |
| Sound is behind the chunk header, the camera is behind the sound | 1742 of 1742 chunks |
| Animated models without data in some chunks: these are the last chunks, and the number of animations is the number of chunks with data | 19 of 19 models |
| Static models without data: they have none in all chunks | 6 of 6 models |
| First model is behind `model_offsets`, offsets ascend to `models_end` | 78 of 78 |

Dragon cutscenes: 0x80014CE0 copies the header to 0x80077030. No code reads the first word of the copy. It is 0 in 81 of 81 scenes.

Cutscenes of S2:

- 0x80073E48 has the parameter 0 (before the level) or 1 (after it). It adds the parameter to `v`, and the language at 0x80067118 if the level number is 70 or more.
  For level number 11 (Glimmer) and parameter 0 it does nothing. For level number 11 and parameter 1 it starts two ground animations.
- 0x80071E00 (entry 2) plays the cutscene after the level if the flag 0x80066FF4 is set. 0x80016328 sets it when the level is completed, and the level loader clears it. 0x80071BD4
  tests before that if level index 1 is left and the flag 0x8006B084 (Summer Forest was visited) is 0.
- The language at 0x80067118 is read 165 times in the executable and the overlays. No code was found that writes it. It is not in the file of the executable, so it starts as 0.
- The voices were heard: language 0 is English, language 1 is French.
- 11 pairs of entries for the languages 0 and 1: the ticks, the number of chunks and models, and all 423 chunks of the camera are the same. Only 21 of 423 chunks have the same sound. In
  parts of 0.1 seconds, 8 to 57 % of the sound is almost the same (correlation above 0.95), and 4 to 59 % is different (below 0.2).

## Texture animation

| Subject | S1 | S2 | S3 |
|---|---|---|---|
| Step the texture animations | 0x8002A6FC | 0x800225F8 | 0x80020E74 |
| Time since the last step, a count of vertical blanks. The step function gets it as its parameter | 0x800756CC, count 0x80075760 (0x800542C8) | 0x80067018, count 0x80067160 (0x80012468) | 0x8006C648, count 0x8006C7CC |

| Check | S1 | S2 | S3 |
|---|---|---|---|
| Texture frames: all textures exist | 44 of 44 | 2 of 2 | 18 of 18 |
| Scroll: the texture exists, `position` is below 128 | 26 of 26 | 27 of 27 | 40 of 40 |
| No step has flag 1: ground and textures | 52983 of 52983 | 40965 of 40965 | 34066 of 34066 |
| `next` is a step of the animation | 1941 of 1941 | 1892 of 1892 | 4308 of 4308 |

## Sounds

| Subject | S1 | S3 |
|---|---|---|
| Start a sound | 0x80055A78 | 0x8003BB50 |
| Send it to the hardware | 0x8005C7AC | 0x8003C428 |
| Volume by distance | | 0x8003C994 |

| Check | S1 | S2 | S3 |
|---|---|---|---|
| Entry of `numbers` is a sound or 0xFF | 8960 of 8960 | 10752 of 10752 | 14848 of 14848 |
| Blocks are valid up to the block with flag 1 | 2457 of 2457 | 2518 of 2518 | 3313 of 3313 |
| `way` is 0 in all sounds but one, where it is 2 | 2457 | | |
| `near` is not `far` | | 2518 of 2518 | 3313 of 3313 |
| `loop` is the same as flag 2 of the last block | 2457 of 2457 | 2518 of 2518 | 3313 of 3313 |

`volume` of a sound of S1: the code that starts a sound (0x80055A78) does not read it and uses the constants 0x2000 or 0x3CCC, or a value of the caller. The game also makes sounds
in memory (0x8002D3B4, 0x800308B4, 0x80033758, entries 3 and 82), with 50 or 80 in this field. The credits (0x8007B0A8, entry 82) decrease it by 10 for each step down to 0 while the picture becomes dark. No other
code was found that reads it.

Picture of the pause menu of S2: the level loader (0x80070498, entry 2) writes the 0x6000 bytes to the sound memory at 0x7A000. 0x8004DD94 reads them back and copies them to the
VRAM at 512, 128 with the size 192 × 64. 0x800145AC calls it at the start of the
pause, after it saves 256 × 224 values of the VRAM at 512, 0. It writes them back at the end of the pause. The menu (0x800176A4) and entry 69 call it after a page of the guidebook. In 29 levels, 22577 of the 24576 bytes are the same. The others are the name of the level, the icon and its colors. The
name was read in pictures of 5 levels.

The sounds of the epilogue of S2 are read at 0x8006D3E0 and started at 0x8006D6E8 (entry 10). All 3 are valid. Behind the last sample are
1036 bytes of other data.

## Travel scenes

| Subject | Address |
|---|---|
| Read a scene | 0x80071BD4 (S2, entry 2), 0x80076538, 0x80078678 (S3, entry 70) |
| Scene of each level number | 0x80064940, then 0x8006328C (S2), 0x80066FCC, then 0x8006668C (S3) |
| Is the level a homeworld | 0x80070498 (S2, entry 2), 0x80074A24 (S3, entry 70) |

| Check | Result |
|---|---|
| S2: the sky is the same as in the level that the table gives | 22 of 22 |
| S2: models are valid, every byte that is not 0 has a meaning | 44 of 44 |
| S3: the sky is the same as in a level | 28 of 28 |
| S3: models are valid, every byte that is not 0 has a meaning | 40 of 40 |
| Balloon, rocket and flying machine are the same as in a level | 12 of 12 |

- The 20 bytes in front of a model: the code adds 0x14 to the offset (S2: 0x80071BD4, S3: 0x80076538 and 0x80078678). The same 20 bytes are at no other place in the WAD files
  of the three games: 44 times in entry 6 of S2 and 28 times in entry 97 of S3.
- Letters: 0x8003ACD4 makes 7 mobys of class 311. The table at 0x80063500 gives the parts 0, 1, 2, 1, 3, 4, 5. No other code that makes this class was found. In all 30 levels, the
  model has 6 parts.
