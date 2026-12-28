# Appendix F3: Moby data of S3

The fields of the [moby data](55-mobys.md#moby-data) of each class. The [names of the classes](E-classes.md#s3) are in Appendix E.

- **Offsets:** they count from the start of the moby data, and are hexadecimal. "Moby 04", "path 1C" or "box 30" is the field at this offset.
- **Types:** Home, Box, Wander, Hit and Flight are blocks of [Behavior of mobys](58-behavior.md). The paths and fences are on the same page.
The type Dialogue is a [dialogue](57-dialogue.md). A class without code can also have the blocks Hit and Wander with their usual values.
- **"Offset of":** the field has the offset of other data, from the start of the scene. Mobys can share this data.
- **"It":** the moby that has the data.
- **Units:** speeds, distances and heights are in position units. For a [step](58-behavior.md), see the same page. 256 units of an angle are one turn, if the text does not have another number.
- **"The game does not use it":** the field has a value in the files, but no code of the level reads it.
- **Classes that share data:** many mobys whose code does not use the data share the block of another class. For example, 130 shares the block of class 72 or 126.
- Classes without a value in their data are not in the table. [Gems, containers and eggs](56-items.md) has the details of the classes for gems and eggs.

## Fields

| Class | Offset | Type | Description |
|---|---|---|---|
| 1 | 10 | u8 | Phase of its rocking on the ground |
| 3 |  |  | The game has no code for this class, and does not use the data |
| 4 | 00 | Home | Start position |
| 4 | 10 | s16 | Distance at which it notices Spyro |
| 4 | 12 | s16 | Attack distance |
| 4 | 14 | s32 | Farthest distance from home |
| 4 | 18 | u32 | Offset of a path, or 0 if there is none |
| 4 | 1C | Hit | What happens after a hit |
| 5 | 00 | Home | Start position |
| 5 | 0C | s16 | Attack distance |
| 5 | 0E | s16 | Length of its reach. Added to the attack distance |
| 5 | 18 | u16 | Timer, in 1/60 second |
| 5 | 1A | s16 | State that it takes after the present animation, or 0 if there is none |
| 5 | 1C | s32 | Number of a moby of class 11, or −1 if there is none |
| 5 | 20 | s32 | Number of a moby. It is −1 in the files: there is none |
| 5 | 24 | Hit | What happens after a hit |
| 7 | 00 | s32 | Number of a moby of class 4, or −1 if there is none |
| 7 | 04 | u32 | Offset of a path, or 0 if there is none |
| 7 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 7 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 7 | 30 | s32 | Number of a moby of class 7 or 4, or −1 if there is none |
| 7 | 34 | s32 | 0 or 128 in the files. The game does not use it |
| 7 | 38 | s32 | Number of a moby of class 13 |
| 7 | 3C | s32 | Number of a moby of class 4 |
| 9 |  |  | The class has code, but its code does not use the data |
| 11 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 11 | 24 | u8 | Kind, 0 to 3. If the value is 3, it is not there |
| 11 | 25 | u8 | Value for the shared counter 5C |
| 11 | 26 | s16 | Point of path 28. The value 0 means not set |
| 11 | 28 | u32 | Offset of a path, or 0 if there is none |
| 11 | 2C | u32 | Offset of a path, or 0 if there is none |
| 11 | 38 | s32 | Number of a moby of class 5, 17 or 553, or −1 if there is none |
| 11 | 3C | s32 | Number of a moby of class 553, or −1 if there is none |
| 11 | 40 | s32 | Number of a moby of class 11, or −1 if there is none |
| 11 | 44 | s32 | Number of a moby. It is −1 in the files: there is none |
| 11 | 48 | s32 | Animation before the talk, or −1 if there is none |
| 11 | 4C | u32 | Offset of a path, or 0 if there is none |
| 11 | 50 | u32 | Offset of a path, or 0 if there is none |
| 11 | 54 | u32 | Offset of a path, or 0 if there is none |
| 11 | 5C | u32 | Offset of a counter that a group shares |
| 11 | 60 | u8 | State before the talk, or 255 if there is none |
| 11 | 62 | u8 | Animation before the talk, or 255 if there is none |
| 11 | 64 | s32 | Number of a moby of class 27, or −1 if there is none |
| 11 | 68 | u32 | Offset of a path, or 0 if there is none |
| 11 | 6C | s32 | −1 in the files. The game does not use it |
| 11 | 70 | s32 | Number of a [ground animation](42-ground-animation.md): −1, 2, 5 in the files |
| 11 | 74 | s32 | Number of a moby of class 11, or −1 if there is none |
| 11 | 78 | s32 | Number of a moby of class 11, or −1 if there is none |
| 11 | 7C | u32 | Offset of a path, or 0 if there is none |
| 11 | 80 | u32 | Offset of a path, or 0 if there is none |
| 11 | 88 | s32 | Number of a moby of class 635, or −1 if there is none |
| 11 | 90 | s32 | Number of a moby of class 582, or −1 if there is none |
| 12 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 12 | 24 | u32 | Offset of a path |
| 13 | 00 | s32 | Number of a moby of class 7 |
| 13 | 04 | s32 | Number of a moby of class 4 |
| 14 | 00 | Home | Start position |
| 14 | 0C | s32 | Number of a moby. It is −1 in the files: there is none |
| 14 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 15 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 15 | 34 | s32 | Angle at which it stands for the talk |
| 15 | 38 | Home | Start position |
| 15 | 44 | s32 | Number of a moby (class 991), or −1 if there is none |
| 15 | 5C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 17 | 00 | Home | Start position |
| 17 | 10 | s16 | Distance at which it notices Spyro |
| 17 | 12 | s16 | Attack distance |
| 17 | 14 | s32 | Farthest distance from home |
| 17 | 18 | u32 | Offset of a path, or 0 if there is none |
| 17 | 1C | Hit | What happens after a hit |
| 18 | 00 | Home | Start position |
| 18 | 0C | s32 | Timer, in 1/60 second |
| 18 | 10 | s16 | Attack distance |
| 18 | 12 | s16 | Farthest distance from home |
| 18 | 14 | u32 | Offset of a path, or 0 if there is none |
| 18 | 18 | s32 | Number of a moby of class 26, or −1 if there is none |
| 18 | 20 | Hit | What happens after a hit |
| 19 | 04 | s16 | Distance at which it notices Spyro |
| 19 | 06 | s16 | Attack distance |
| 19 | 08 | s32 | Number of a moby of class 20 or 26, or −1 if there is none |
| 19 | 0C | Hit | What happens after a hit |
| 20 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 20 | 28 | u32 | Offset of a path, or 0 if there is none |
| 20 | 2C | s32 | Number of a moby of class 26 or 19, or −1 if there is none |
| 20 | 3C | s32 | −1 in the files. The game does not use it |
| 20 | 40 | s32 | Number of a moby of class 182, or −1 if there is none |
| 21 | 00 | Home | Start position |
| 21 | 0C | s32 | Timer, in 1/60 second |
| 21 | 10 | s16 | Attack distance |
| 21 | 12 | s16 | Farthest distance from home |
| 21 | 14 | u32 | Offset of a path |
| 21 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 21 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 22 | 00 | s32 | Number of a moby. It is −1 in the files: there is none |
| 22 | 0C | s32 | Bits: the parts that are left, 10 in all |
| 24 | 00 | Home | Start position |
| 24 | 0C | s16 | Speed after a hit |
| 24 | 10 | s32 | Vertical speed after a hit |
| 24 | 14 | s32 | Distance at which it runs from Spyro |
| 25 | 00 | u32 | Offset of a path |
| 26 | 00 | Home | Start position |
| 26 | 0C | s16 | Distance at which it starts to follow Spyro |
| 26 | 0E | s16 | Attack distance |
| 26 | 10 | s16 | Farthest distance from home |
| 26 | 12 | u8 | State that it takes after the present animation, or 0 if there is none |
| 26 | 14 | u32 | Offset of a path, or 0 if there is none |
| 26 | 24 | s32 | Number of a moby of class 26, 20 or 18 |
| 26 | 2C | u32 | Offset of the places where it can go |
| 27 |  |  | The game has no code for this class, and does not use the data |
| 30 | 00 | s32 | Timer, in 1/60 second |
| 30 | 0C | s32 | Hits that it can take |
| 30 | 10 | s32 | Number of a moby of class 1022 |
| 30 | 14 | s32 | Number of a moby (class 1020) with the memory for the wave of its explosion |
| 30 | 18 | s32 | 1 in the files. The game copies it to field 10 of class 83, but this has no effect |
| 30 | 1C | u32 | Offset of a fence |
| 30 | 20 | u32 | Offset of a fence |
| 30 | 28 | s32 | Number of a moby of class 132 |
| 31 | 14 | s32 | Timer, in 1/60 second |
| 31 | 18 | s16 | 0 in the files |
| 31 | 1A | s16 | Kind, 0 to 3 |
| 31 | 1C | u32 | Offset of a path |
| 31 | 20 | u32 | Offset of a path, or 0 if there is none |
| 31 | 24 | Box | Space that the code compares with the position of Spyro or of a moby |
| 31 | 3C | s32[2] | Numbers of mobys (class 43) that it brings |
| 31 | 44 | Box | Space that the code compares with the position of Spyro or of a moby |
| 38 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 38 | 24 | u32 | Offset of a path |
| 38 | 28 | u32 | Offset of a path |
| 38 | 3C | Box | Space that the code compares with the position of Spyro or of a moby |
| 38 | 54 | u32 | Offset of colors: u8[4] for each one |
| 38 | 58 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down |
| 38 | 5C | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 38 | 68 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 39 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 34 |
| 39 | 38 | Box | Space that the code compares with the position of Spyro or of a moby |
| 39 | 54 | s32 | Number of a moby of class 114 |
| 39 | 58 | s32 | −1 in the files. The game does not use it |
| 40 | 00 | u32 | Offset of a path |
| 40 | 18 | s32 | Attack distance |
| 40 | 1C | Hit | What happens after a hit |
| 40 | 34 | Flight | How the moby flies |
| 40 | 60 | s32 | Timer, in 1/60 second |
| 40 | 64 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 40 | 68 | s32 | Number of the enemy. The gems for it are given only once |
| 40 | 6C | s32 | Gems that Spyro gets for it |
| 41 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 41 | 24 | s32 | 0 or 1, which of her two talks she uses. Each talk has a flag in the saved game, and she is gone after it |
| 41 | 28 | u32 | Offset of a path |
| 41 | 2C | u32 | Offset of a path |
| 41 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 41 | 58 | s32 | Number of a moby of class 950, or −1 if there is none |
| 41 | 5C | u32 | Offset of colors: u8[4] for each one |
| 41 | 60 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down |
| 41 | 64 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 41 | 70 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 43 | 0C | u32 | Offset of a path |
| 43 | 10 | Hit | What happens after a hit |
| 43 | 34 | s16 | If the value is 2, it is hidden at the start. The game then sets 1, and the moby does nothing until the field is 0 |
| 44 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 38 |
| 44 | 3C | u32 | Offset of a path |
| 44 | 44 | s32 | What he does. See [Values](#values) |
| 44 | 54 | s32[2] | Numbers of mobys that must be gone, one after the other, or −1 if there is none |
| 44 | 60 | Box | Space that the code compares with the position of Spyro or of a moby |
| 44 | 78 | Box | Space that the code compares with the position of Spyro or of a moby |
| 44 | 90 | s16 | 1 if he belongs to the task of moby 94, else 0 |
| 44 | 94 | s32 | Number of a moby of class 114, or −1 if there is none |
| 44 | 98 | s32 | Number of a moby of class 398, or −1 if there is none |
| 44 | 9C | u32 | Offset of a path |
| 44 | A0 | s32 | Number of a moby of class 182, or −1 if there is none |
| 45 | 04 | u8[3] | Set by the game |
| 45 | 07 | u8 | 0, or another value if it swims once to the end of path 1C when Spyro is 0x1000 to 0x1800 away |
| 45 | 08 | s32 | Number of a moby of class 360 or 271, or −1 if there is none |
| 45 | 0C | Flight | How the moby flies |
| 45 | 1C | u32 | Offset of a path, or 0 if there is none |
| 45 | 20 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 46 | 00 | Wander | How the moby walks around its home |
| 46 | 18 | Hit | What happens after a hit |
| 48 | 04 | u32 | Offset of a path |
| 48 | 24 | s32 | Factor for the roll in a turn, 64 = the angle of the turn |
| 48 | 28 | s32 | Largest roll, 4096 = full circle |
| 48 | 2C | u32 | Offset of a path |
| 48 | 30 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 48 | 34 | Box | Space that the code compares with the position of Spyro or of a moby |
| 48 | 4C | u32 | Offset of a path |
| 48 | 58 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 48 | 5C | s32 | −1 in the files. The game does not use it |
| 50 |  |  | The game has no code for this class, and does not use the data |
| 54 | 04 | s32 | Number of a moby. It is −1 in the files: there is none |
| 54 | 08 | s32 | −1 in the files. The game does not use it |
| 54 | 28 | s32 | Sound |
| 54 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 54 | 48 | Box | Space that the code compares with the position of Spyro or of a moby |
| 54 | 100 | u32 | Offset of a list of offsets. The game does not use it |
| 54 | 104 | u32 | Offset of pairs s16[2]. The game does not use it |
| 54 | 108 | u32 | Offset of records of 16 bytes. The game does not use it |
| 54 | 14C | s32 | 0x3C0000, in the dialogue at 148 |
| 54 | 15C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 54 | 160 | s32 | −1 in the files. The game does not use it |
| 57 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 57 | 34 | s32 | Angle at which it stands for the talk |
| 57 | 38 | Home | Start position |
| 57 | 44 | s32 | Number of a moby (class 991), or −1 if there is none |
| 57 | 48 | s32 | Timer, in 1/60 second |
| 60 | 00 | Wander | How the moby walks around its home |
| 60 | 1C | Hit | What happens after a hit |
| 61 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 61 | 2C | u32 | Offset of a path, or 0 if there is none |
| 61 | 30 | u32 | Offset of a path, or 0 if there is none |
| 61 | 34 | s32 | First behavior, or −1 if there is none |
| 61 | 38 | s32 | Number of a moby of class 64, or −1 if there is none |
| 61 | 3C | s32 | Number of a moby of class 25 |
| 61 | 44 | u8 | Point of the path of moby 3C. The camera looks from 0x2000 above it, or 255 if there is none |
| 61 | 46 | u8 | Point of the path of moby 3C at which it acts, or 255 if there is none |
| 61 | 48 | u8 | Number of the animation, or 255 if there is none |
| 61 | 4A | s16 | Speed up |
| 61 | 4C | u32 | Offset of a shared counter: the number of mobys of class 64 that have a hit. This moby waits for 16 |
| 61 | 50 | Box | Space that the code compares with the position of Spyro or of a moby |
| 61 | 68 | u32 | Offset of a path, or 0 if there is none |
| 62 | 00 | u32 | Offset of a path |
| 62 | 14 | s16[2] | Class of the ice around it when it is frozen; a value that the game sets |
| 62 | 18 | Hit | What happens after a hit |
| 64 | 00 | u32 | Offset of a path, or 0 if there is none |
| 64 | 08 | s32 | Number of a moby of class 61 |
| 64 | 0C | s32 | Point of the path of moby 10 at which it starts, or −1 if there is none |
| 64 | 10 | s32 | Number of a moby of class 25, or −1 if there is none |
| 64 | 14 | u32 | Offset of a shared counter: the number of mobys of class 64 that have a hit |
| 67 | 00 | Home | Start position |
| 67 | 0C | Box | Space that the code compares with the position of Spyro or of a moby |
| 67 | 24 | u32 | Offset of a path |
| 67 | 28 | u32 | Offset of a path |
| 67 | 2C | s32 | Number of a moby of class 1013 |
| 67 | 30 | s32 | Number of a moby of class 1013, or −1 if there is none |
| 67 | 38 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 69 | 04 | s32 | Number of a moby of class 203 or 136 |
| 69 | 10 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 70 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 70 | 2C | s32 | Number of a moby of class 988 |
| 70 | 30 | u32 | Offset of a path |
| 70 | 3C | s32 | Number of a moby (class 514). The game does not use it |
| 72 |  |  | The class has code, but its code does not use the data |
| 73 | 04 | s32 | Number of a moby of class 178 |
| 73 | 14 | s32 | Angle at rest |
| 73 | 20 | s16[2] | Class of the ice around it when it is frozen; a value that the game sets |
| 73 | 24 | Hit | What happens after a hit |
| 73 | 3C | u32 | Offset of a path, or 0 if there is none |
| 74 | 00 | u8[24] | Its movement: speed, time and fall. The game sets it |
| 75 | 00 | s32 | 1 in the files. The game does not use it |
| 75 | 04 | s32 | Margin of box 08 |
| 75 | 08 | Box | Space that the code compares with the position of Spyro or of a moby |
| 75 | 20 | Home | Start position |
| 75 | 44 | s32 | Place when the task is done. See [Values](#values) |
| 75 | 48 | u32 | Offset of a path |
| 75 | 4C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 76 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 76 | 18 | s32 | Chance of a particle in one step, of 1024 |
| 79 | 00 | s32 | 1 in the files. The game does not use it |
| 79 | 04 | s32 | Margin of box 08 |
| 79 | 08 | Box | Space that the code compares with the position of Spyro or of a moby |
| 79 | 20 | Home | Start position |
| 79 | 48 | u32 | Offset of a path |
| 79 | 4C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 85 | 00 | Home | Start position |
| 85 | 1C | s32 | Number of a moby of class 229, or −1 if there is none |
| 85 | 20 | Box | Space that the code compares with the position of Spyro or of a moby |
| 87 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 88 | 00 | s32 | Behavior. See [Values](#values) |
| 88 | 04 | u32 | Offset of a path |
| 88 | 08 | s32 | Number of a moby of class 132 |
| 88 | 1C | Hit | What happens after a hit |
| 89 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 89 | 38 | s32 | 1 in the files. The game does not use it |
| 89 | 48 | s32 | Angle at which it stands for the talk |
| 89 | 4C | Home | Start position |
| 89 | 58 | s32 | Number of a moby that ends the visit, or −1 if there is none |
| 89 | 5C | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down |
| 93 | 10 | u32 | Offset of a path |
| 93 | 14 | u32 | Offset of a path |
| 93 | 20 | s16[2] | Class of the ice around it when it is frozen; a value that the game sets |
| 93 | 24 | u32 | Offset of a shared distance: the smallest distance of a moby of the group to moby 34 |
| 93 | 28 | u32 | Offset of a shared word: the moby with this distance |
| 93 | 2C | u32 | Offset of a shared counter: the number of mobys that attack, 5 at most |
| 93 | 30 | u32 | Offset of a shared timer, in 1/60 second. It is 60 after the start of an attack |
| 93 | 34 | Box | Space that the code compares with the position of Spyro or of a moby |
| 93 | 4C | Box | Space that the code compares with the position of Spyro or of a moby |
| 96 |  |  | The class has code, but its code does not use the data |
| 99 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 99 | 34 | s32 | Angle at which it stands for the talk |
| 99 | 38 | Home | Start position |
| 99 | 44 | s32 | Number of a moby (class 991), or −1 if there is none |
| 99 | 80 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 103 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 5C |
| 103 | 60 | s32 | Number of a moby of class 660 |
| 103 | 64 | s32 | Number of a moby of class 461 |
| 103 | 6C | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 103 | 70 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 103 | 74 | s32 | Number of the counter on the screen, or −1 if there is none yet. The game sets it |
| 103 | 78 | s32 | Number of the counter on the screen, or −1 if there is none yet. The game sets it |
| 103 | 8C | Flight | How the moby flies |
| 103 | A0 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 103 | B8 | u32 | Offset of a path |
| 103 | C8 | s32[6] | Point of the path of each racer, the last one is Spyro |
| 103 | E0 | s32[5] | Numbers of mobys (class 552), the other racers |
| 103 | F4 | s32[6] | Rounds of each racer |
| 103 | 10C | u32 | Offset of a path |
| 103 | 134 | s32 | Timer, in 1/60 second |
| 103 | 148 | u32 | Offset of a path |
| 103 | 14C | u32 | Offset of a path |
| 103 | 150 | u32 | Offset of a path |
| 103 | 154 | u32 | Offset of a path |
| 103 | 158 | u32 | Offset of a path |
| 103 | 15C | u32 | Offset of a path |
| 103 | 178 | s32 | Angle at which Spyro stands at the start |
| 103 | 17C | Home | Start position |
| 103 | 188 | Hit | What happens after a hit |
| 103 | 1A4 | s32[6] | −1, one for each racer. The game does not use them |
| 103 | 1BC | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 103 | 1C8 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 103 | 1CC | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 104 | 04 | s16 | Time until it makes the next moby, in 1/60 second |
| 104 | 06 | s16 | Timer, in 1/60 second |
| 104 | 10 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 105 | 0C | s16 | Number of the animation |
| 105 | 0E | s16 | Its place in the order, 1 |
| 105 | 10 | s32 | Number of a moby of class 105 |
| 105 | 14 | s32 | Number of a moby of class 105 |
| 105 | 18 | s32 | Number of a moby of class 105 |
| 105 | 1C | s32 | Number of a moby of class 105, or −1 if there is none |
| 105 | 20 | s32 | Number of a moby of class 20, or −1 if there is none |
| 105 | 24 | u32 | Offset of a path |
| 106 | 0C | u32 | Offset of a path |
| 106 | 24 | s32 | 1 if it goes back to its path after some time, else 0 |
| 106 | 30 | s32 | Attack distance |
| 106 | 48 | s32 | Number of a moby of class 43 |
| 109 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 109 | 34 | s32 | Number of a moby of class 109 |
| 109 | 38 | u8 | Number of the brother, 0 or 1 |
| 109 | 3C | u32 | Offset of a path |
| 109 | 44 | u32 | Offset of a path |
| 109 | 48 | s32 | Number of a moby (class 1020) with the memory for the wave of its explosion |
| 109 | 50 | s32 | Number of a moby to which it flies |
| 109 | 54 | s32 | Number of a moby to which it flies |
| 109 | 58 | s32 | Number of a moby. It is −1 in the files: there is none |
| 109 | 60 | Home | Start position |
| 109 | 74 | s32 | Angle at which it stands for the talk |
| 109 | 78 | s32 | Number of a moby of class 974 |
| 110 | 00 | Home | Start position |
| 110 | 10 | s16 | Speed of the fall |
| 113 | 00 | Wander | How the moby walks around its home |
| 113 | 18 | Hit | What happens after a hit |
| 114 | 38 | u32 | Offset of a path |
| 114 | 3C | u32 | Offset of a path |
| 114 | 44 | s32 | 0 or 1 in the files. The game does not use it |
| 114 | 48 | s32 | Number of a moby of class 44 or 39 |
| 114 | 4C | Home | Start position |
| 114 | 5C | s32 | 0 or 4 in the files. The game does not use it |
| 114 | 60 | s32 | 92 or 127 in the files. The game does not use it |
| 114 | 78 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 114 | 7C | s32 | Number of the counter on the screen, or −1 if there is none yet. The game sets it |
| 115 |  |  | The game has no code for this class, and does not use the data |
| 117 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 5C |
| 117 | 60 | s32 | Number of a moby of class 251 |
| 117 | 64 | s32 | Number of a moby of class 461 |
| 117 | 6C | s32 | −1 in the files. The game does not use it |
| 117 | 70 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 117 | 74 | s32 | Number of the counter on the screen, or −1 if there is none yet. The game sets it |
| 117 | 78 | s32 | −1 in the files. The game does not use it |
| 117 | 8C | Flight | How the moby flies |
| 117 | A0 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 117 | B8 | u32 | Offset of a path |
| 117 | C8 | s32[7] | Point of the path of each racer, the last one is Spyro |
| 117 | E4 | s32[6] | Numbers of mobys (class 379), the other racers |
| 117 | FC | s32[7] | Rounds of each racer |
| 117 | 118 | u32 | Offset of a path |
| 117 | 140 | s32 | 0x3C0000, in the dialogue at 13C. The game sets the low half to 0 |
| 117 | 184 | s32 | Angle at which Spyro stands at the start |
| 117 | 188 | Home | Start position |
| 117 | 194 | Hit | What happens after a hit |
| 117 | 1B0 | s32[7] | −1, one for each racer. The game does not use them |
| 117 | 1CC | s32 | Gems that Spyro gets for the win |
| 118 | 08 | s32 | Time between two throws, in 1/60 second |
| 118 | 0C | Box | Space that the code compares with the position of Spyro or of a moby |
| 118 | 24 | s32 | Number of a moby of class 118, or −1 if there is none |
| 118 | 28 | s32 | Angle at rest. The value −1 means the angle of the moby |
| 118 | 2C | u32 | Offset of a path, or 0 if there is none |
| 118 | 30 | u32 | Offset of a path, or 0 if there is none |
| 118 | 34 | Hit | What happens after a hit |
| 119 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 119 | 38 | s16[2] | Class of the ice around it when it is frozen; a value that the game sets |
| 119 | 3C | u32 | Offset of a path, or 0 if there is none |
| 119 | 40 | s32 | Number of a moby of class 67, 158 or 93, or −1 if there is none |
| 119 | 44 | s32 | Number of a moby of class 314, or −1 if there is none |
| 119 | 48 | s32 | Number of a moby of class 314, or −1 if there is none |
| 119 | 50 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 119 | 54 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 119 | 60 | Box | Space that the code compares with the position of Spyro or of a moby |
| 119 | 7C | s32 | Number of a moby of class 182, or −1 if there is none |
| 122 | 00 | Wander | How the moby walks around its home |
| 122 | 28 | Hit | What happens after a hit |
| 123 | 04 | s32 | Number of a moby of class 1001, or −1 if there is none |
| 123 | 08 | s32 | [ground animation](42-ground-animation.md) |
| 123 | 0C | s32 | Common sound, or −1 if there is none |
| 126 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 126 | 44 | u32 | Offset of a path |
| 126 | 4C | Wander | How the moby walks around its home |
| 126 | 64 | s32 | Timer, in 1/60 second |
| 126 | 68 | s32 | What it does until the timer at 64 ends. See [Values](#values) |
| 126 | 70 | s32 | Number of the round, 0 to 2 |
| 126 | 74 | s16 | Step of the task, 0 to 9 |
| 126 | 78 | s32[8] | Groups of the steps 2 to 9. The step ends when the group is gone |
| 126 | 9C | Box | Space that the code compares with the position of Spyro or of a moby |
| 126 | B4 | Box | Space that the code compares with the position of Spyro or of a moby |
| 126 | CC | Box | Space that the code compares with the position of Spyro or of a moby |
| 126 | E4 | Box | Space that the code compares with the position of Spyro or of a moby |
| 126 | 104 | s32 | Number of a moby (class 110) to which it turns |
| 126 | 108 | s32 | Number of a moby of class 133 |
| 127 |  |  | The class has code, but its code does not use the data |
| 128 | 00 | s32 | Number of a moby of class 48, or −1 if there is none |
| 129 | 00 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 130 |  |  | The class has code, but its code does not use the data |
| 132 | 00 | s16 | Number of the egg in the level |
| 132 | 02 | s16 | Timer, in 1/60 second |
| 132 | 04 | s16 | Counter on the screen, or −1 if there is none |
| 132 | 06 | s16 | Angle. The value −1 means not set |
| 132 | 14 | s16 | Sound |
| 133 | 00 | Home | Start position |
| 133 | 20 | u32 | Offset of a shared word that is 1 while one of the mobys acts, else 0 |
| 133 | 24 | s32 | Attack distance |
| 133 | 28 | Hit | What happens after a hit |
| 135 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 135 | 44 | u8[12] | Number of the talk for each step 60 |
| 135 | 5C | u32 | Offset of a path |
| 135 | 64 | s32 | Mode of the talk |
| 135 | 6C | s32 | Number of the present moby of list 70, or −1 if there is none |
| 135 | 70 | s32[2] | Numbers of mobys with which it works, one after the other |
| 136 | 00 | s32 | 1 if it throws only when Spyro is in box 14, else 0 |
| 136 | 04 | s32 | Throws that are left. If the value is 0, it starts again with 3 |
| 136 | 08 | Home | Start position |
| 136 | 14 | Box | Space that the code compares with the position of Spyro or of a moby |
| 136 | 2C | u32 | Offset of a fence, or 0 if there is none |
| 136 | 30 | u32 | Offset of a path, or 0 if there is none |
| 136 | 34 | s32 | Number of a moby of class 74, or −1 if there is none |
| 136 | 44 | Hit | What happens after a hit |
| 137 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 1, 2 in the files |
| 137 | 04 | s32 | First frame of the part of the animation. The value −1 means the whole animation |
| 137 | 08 | s32 | Last frame of the part of the animation. The value −1 means the whole animation |
| 137 | 0C | u32 | Offset of a path |
| 137 | 14 | s32 | Number of a moby of class 282, or −1 if there is none |
| 137 | 18 | s32 | Common sound, or −1 if there is none |
| 138 | 00 | Hit | What happens after a hit |
| 138 | 18 | u32 | Offset of a path |
| 138 | 2C | s32 | 1 if it is hidden until another moby starts it, and hides again when it is defeated, else 0 |
| 139 | 04 | Hit | What happens after a hit |
| 140 | 00 | u32 | Offset of a path |
| 140 | 18 | s32 | Attack distance |
| 140 | 1C | Hit | What happens after a hit |
| 140 | 34 | Flight | How the moby flies |
| 140 | 54 | s32 | 1 if it shoots after the time at 58, else 0 |
| 140 | 5C | s32 | 1 if it changes its speed after the time at 60, else 0 |
| 140 | 60 | s32 | Timer, in 1/60 second |
| 140 | 64 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 140 | 6C | s32 | 150 in the files. The game does not use it |
| 144 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 144 | 3C | u32 | Offset of a path |
| 144 | 40 | u32 | Offset of a path |
| 148 | 00 | Hit | What happens after a hit |
| 148 | 18 | u32 | Offset of a path, or 0 if there is none |
| 148 | 1C | s32 | Distance at which it stops |
| 148 | 20 | s32 | Attack distance |
| 152 |  |  | The game has no code for this class, and does not use the data |
| 153 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 153 | 24 | s32 | Lowest height. The game adds the height of the ground |
| 153 | 28 | s32 | Range of its height |
| 153 | 30 | Home | Start position |
| 153 | 3C | Hit | What happens after a hit |
| 154 | 00 | s32[2] | Numbers of mobys (class 138), the rhynocs that must be gone |
| 154 | 08 | u32 | Offset of a path |
| 154 | 10 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 155 | 00 | Wander | How the moby walks around its home |
| 155 | 28 | s32 | Behavior. See [Values](#values) |
| 155 | 30 | u32 | Offset of a path, or 0 if there is none |
| 155 | 34 | s32 | Attack distance |
| 155 | 38 | s32 | 1 if it attacks only when Spyro is not higher than 200 above it, else 0 |
| 155 | 42 | u16 | Number of the step of four in which it looks for Spyro |
| 155 | 44 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 155 | 48 | s32 | 1 if it does not attack Spyro, else 0 |
| 155 | 50 | s32 | Number of a moby of class 103, or −1 if there is none |
| 155 | 54 | s32 | 1 if it attacks only when Spyro is not lower than 300 below it, else 0 |
| 157 | 00 | s32 | Timer, in 1/60 second |
| 158 |  |  | The class has code, but its code does not use the data |
| 159 |  |  | The game has no code for this class, and does not use the data |
| 160 | 00 | s32 | Number of a moby of class 159 |
| 161 | 00 | Hit | What happens after a hit |
| 167 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 34 |
| 167 | 38 | s32 | Number of a moby of class 55, or −1 if there is none |
| 167 | 3C | u32 | Offset of a path |
| 167 | 40 | u32 | Offset of a path |
| 167 | 44 | u32 | Offset of a path |
| 167 | 48 | u32 | Offset of a path |
| 167 | 4C | u32 | Offset of a path |
| 167 | 50 | u32 | Offset of a path |
| 167 | 54 | u32 | Offset of a path |
| 167 | 58 | u32 | Offset of a path |
| 167 | 5C | u32 | Offset of a path |
| 167 | 60 | u32 | Offset of a path |
| 167 | 64 | u32 | Offset of a path |
| 167 | 68 | u32 | Offset of a path |
| 167 | 70 | Box | Space that the code compares with the position of Spyro or of a moby |
| 167 | 88 | s32[12] | Numbers of mobys that it watches in its steps, or −1 if there is none |
| 167 | B8 | Box | Space that the code compares with the position of Spyro or of a moby |
| 167 | D0 | s32[4] | Numbers of mobys that it watches in its last steps, or −1 if there is none |
| 167 | E0 | u8[3] | Number of the talk after each of its three steps |
| 167 | E3 | u8 | Timer, in 1/60 second |
| 167 | E4 | u32 | Offset of the number that the counter on the screen shows, 5 at most |
| 167 | E8 | u32 | Offset of a path, or 0 if there is none |
| 167 | EC | s32 | Sound |
| 168 | 00 | Home | Start position |
| 168 | 0C | s32 | Number of a moby of class 168, or −1 if there is none |
| 168 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 174 | 00 | s32[3] | Place of the target from the moby |
| 174 | 0C | u32 | Offset of the target that gets its hits, set by the game |
| 175 | 00 | s32 | Number of a moby of class 341, or −1 if there is none |
| 175 | 04 | s32 | Timer, in 1/60 second |
| 175 | 08 | s32 | Number of a moby of class 175 or 185 |
| 175 | 0C | s16 | Attack distance. If the value is 0, it does not attack |
| 175 | 0E | s16 | Distance at which it notices Spyro |
| 175 | 10 | u32 | Offset of a path, or 0 if there is none |
| 175 | 14 | u32 | Offset of a path, or 0 if there is none |
| 175 | 18 | u32 | Offset of a path, or 0 if there is none |
| 175 | 1C | u32 | Offset of a path, or 0 if there is none |
| 177 | 00 | s32 | Number of a moby (class 132), the egg in the cage |
| 179 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 179 | 28 | s32 | Number of a moby of class 988 |
| 179 | 2C | s32 | −1 in the files. The game does not use it |
| 179 | 30 | s32 | −1 in the files. The game does not use it |
| 179 | 34 | u32 | Offset of a path |
| 179 | 38 | u32 | Offset of a path |
| 180 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 180 | 2C | u32 | Offset of a path, or 0 if there is none |
| 180 | 30 | s32 | Number of a [ground animation](42-ground-animation.md): 0, 1 in the files |
| 183 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 183 | 30 | s16[2] | Class of the ice around it when it is frozen; a value that the game sets |
| 183 | 34 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 183 | 38 | s16 | Time between two attacks, in 1/60 second |
| 183 | 3A | s16 | Timer, in 1/60 second |
| 183 | 3C | Hit | What happens after a hit |
| 184 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 184 | 0C | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 185 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 5C |
| 185 | 60 | u32 | Offset of a path |
| 185 | 70 | s32 | Number of a moby (class 1020) with the memory for the wave of its explosion |
| 185 | 74 | s32 | Number of a moby of class 220 |
| 185 | 78 | s32 | Number of a moby of class 175 |
| 185 | 7C | s32 | Number of a moby of class 175 |
| 185 | 80 | s32 | Number of a moby of class 220 |
| 185 | 84 | s32 | Number of a moby of class 175 |
| 185 | 88 | s32 | Number of a moby of class 220 |
| 185 | 8C | s32 | Number of a moby of class 297 |
| 185 | 90 | s32 | Number of a moby of class 220 |
| 185 | 94 | s32 | Number of a moby of class 220 |
| 185 | 98 | u32 | Offset of a path |
| 185 | 9C | u32 | Offset of a path |
| 185 | AC | s32 | Number of a moby of class 956 |
| 185 | B0 | s32 | Number of a moby of class 956 |
| 185 | B4 | s32 | Number of a moby of class 341, or −1 if there is none |
| 185 | B8 | s32 | Number of a moby of class 341, or −1 if there is none |
| 188 | 00 | Hit | What happens after a hit |
| 188 | 18 | s32 | Distance of its wave, or −1 if there is none |
| 188 | 34 | u32 | Offset of a path, or 0 if there is none |
| 188 | 38 | s32 | 0, or 1 or 2 for a special start animation |
| 188 | 3C | s32 | Number of a moby of class 222, or −1 if there is none |
| 188 | 40 | s16 | Step of its animations when moby 3C comes near |
| 188 | 42 | s16 | Height of box 44 |
| 188 | 44 | Box | Space that the code compares with the position of Spyro or of a moby |
| 188 | 68 | s32 | 6000 or 8000 in the files. The game does not use it |
| 188 | 6C | s32 | 5000 or 8000 in the files. The game does not use it |
| 188 | 70 | s32 | 9216 in the files. The game does not use it |
| 188 | 74 | s32 | Number of a moby of class 132, or −1 if there is none |
| 189 | 00 | Hit | What happens after a hit |
| 189 | 20 | u32 | Offset of a path |
| 189 | 24 | s32 | Behavior. See [Values](#values) |
| 189 | 28 | s32 | Number of a moby of class 189, or −1 if there is none |
| 189 | 2C | Box | Space that the code compares with the position of Spyro or of a moby |
| 189 | 44 | s32 | Time until it goes away after a hit. The value 0 means the usual time |
| 190 | 00 | Home | Start position |
| 190 | 0C | s16 | Distance at which it stops the attack |
| 190 | 0E | s16 | Attack distance |
| 190 | 14 | u32 | Offset of a fence |
| 190 | 18 | Hit | What happens after a hit |
| 192 |  |  | The game has no code for this class, and does not use the data |
| 196 | 00 | Wander | How the moby walks around its home |
| 198 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 198 | 28 | s32 | Number of a moby of class 988, 1001 or 951, or −1 if there is none |
| 198 | 2C | s32 | Number of the price of Moneybags, or −1 if there is none |
| 198 | 30 | s32 | Number of a [ground animation](42-ground-animation.md): −1 to 11 in the files |
| 199 | 0C | u32 | Offset of the radius of the circle, which the group shares |
| 199 | 14 | u32 | Offset of the angle of the circle, which the group shares. 4096 is one turn |
| 199 | 18 | u32 | Offset of the height of the circle, which the group shares |
| 199 | 1C | s32 | Angle on its circle. The value −1 means not set |
| 199 | 20 | s32 | Number of a moby of class 199 |
| 199 | 28 | u32 | Offset of a path, or 0 if there is none |
| 199 | 2C | Hit | What happens after a hit |
| 201 | 18 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 202 | 18 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 203 | 18 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 204 | 00 | s32 | Number of a moby of class 542 or 203 |
| 204 | 04 | u32 | Offset of a path |
| 204 | 1C | s32 | 1 if it starts at once, else 0 |
| 204 | 20 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 205 | 18 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 205 | 1C | s32 | Number of a moby of class 212 |
| 205 | 20 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 205 | 2C | s32 | Number of the hint text, or −1 if there is none |
| 206 | 00 | u32 | Offset of a path |
| 207 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 207 | 1C | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 209 | 00 | s32 | 0, 2, 48 or 480 in the files. The game does not use it |
| 212 | 08 | s32 | Number of a moby of class 205 |
| 213 | 00 | s32 | Angle that it gets when it breaks |
| 214 | 00 | s32 | Angle that it gets when it breaks |
| 217 | 00 | u32 | Offset of a path |
| 217 | 0C | Home | Start position |
| 217 | 20 | u32 | Offset of a shared counter: the number of jumps of the group |
| 217 | 24 | s32 | Number of the step of the game for which it waits |
| 217 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 217 | 30 | s16 | Speed of its jumps |
| 217 | 40 | s32 | Number of a moby of class 402 |
| 217 | 44 | u32 | Offset of its jumps: s32[3] for each one. The first two values go to the fields 1C and 04. The third is not 0 if it jumps to a point of path 00 |
| 217 | 48 | s32 | Timer, in 1/60 second |
| 218 | 00 | s32 | Number of a moby of class 638 |
| 218 | 08 | u32 | Offset of a path |
| 218 | 10 | s32 | Common sound, the note of the bell |
| 218 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 220 | 10 | s16 | Distance between two parts of the stack |
| 220 | 12 | s16 | Animation that it starts when the stack is gone, or −1 if there is none |
| 220 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 222 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 222 | 30 | s32 | 1 if it reacts when moby 34 is gone, else 0 |
| 222 | 34 | s32 | Number of a moby of class 188, or −1 if there is none |
| 222 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 222 | 58 | u32 | Offset of a path, or 0 if there is none |
| 222 | 5C | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 222 | 60 | s32 | Number of a moby of class 1004, or −1 if there is none |
| 222 | 68 | u32 | Offset of a path, or 0 if there is none |
| 222 | 88 | s32[3] | Numbers of mobys, removed together |
| 222 | 98 | u32 | Offset of 28 values u8, one for each step of an effect. 0xFF ends the list |
| 222 | A0 | u32 | Offset of a path, or 0 if there is none |
| 222 | A8 | u32 | Offset of its bursts of particles: u8[2] for each one, the size and the time to the next. The time 0xFF ends the list |
| 222 | B0 | s32[9] | Timers of its effects in 1/60 second, one for each point of path A0 |
| 222 | DC | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 223 |  |  | The class has code, but its code does not use the data |
| 224 | 00 | u32 | Offset of a path |
| 224 | 08 | Flight | How the moby flies |
| 224 | 18 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down. The game does not use it |
| 224 | 30 | s32 | Super Bonus Round: number of the enemy. The gems for it are given only once |
| 224 | 34 | s32 | Super Bonus Round: gems that Spyro gets for it. The game does not use it |
| 224 | 3C | s32 | Number of a moby of class 377, or −1 if there is none |
| 224 | 4C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 225 | 00 | s32 | Bits. See [Flags](#flags) |
| 225 | 08 | Home | Start position |
| 225 | 14 | u32 | Offset of a path, or 0 if there is none |
| 225 | 18 | u32 | Offset of a path, or 0 if there is none |
| 225 | 20 | s32 | Box |
| 225 | 38 | s32 | Box |
| 225 | 50 | s32 | Number of a moby of class 225 or 231, or −1 if there is none |
| 225 | 58 | u32 | Offset of a fence |
| 225 | 5C | u32 | Offset of a fence, or 0 if there is none |
| 225 | 60 | Hit | What happens after a hit |
| 226 | 00 | Wander | How the moby walks around its home |
| 226 | 28 | s32 | Behavior. See [Values](#values) |
| 226 | 30 | u32 | Offset of a path, or 0 if there is none |
| 226 | 34 | s32 | Attack distance |
| 226 | 42 | u16 | Number of the step of four in which it looks for Spyro |
| 226 | 44 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 226 | 50 | s32 | Number of a moby of class 251 |
| 228 | 00 | Wander | How the moby walks around its home |
| 228 | 18 | Hit | What happens after a hit |
| 229 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 229 | 28 | u32 | Offset of a path, or 0 if there is none |
| 229 | 34 | s32 | Number of a moby of class 182, or −1 if there is none |
| 230 | 00 | Hit | What happens after a hit |
| 230 | 18 | u32 | Offset of a path |
| 230 | 1C | u32 | Offset of a path |
| 230 | 20 | u32 | Offset of a path |
| 230 | 24 | u32 | Offset of a path |
| 230 | 28 | s32 | Number of a moby of class 132 |
| 230 | 38 | s32 | Number of the thief, 0 or 1 |
| 230 | 3C | u32 | Offset of a counter that both thieves share |
| 230 | 44 | u32 | Offset of a path |
| 230 | 48 | s32 | Number of a moby of class 230 |
| 231 | 04 | u32 | Offset of a path, or 0 if there is none |
| 231 | 08 | Box | Space that the code compares with the position of Spyro or of a moby |
| 231 | 20 | s32 | Number of a moby of class 225, or −1 if there is none |
| 231 | 24 | Hit | What happens after a hit |
| 233 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 233 | 2C | s32 | 4 in the files. The game does not use it |
| 236 | 00 | s32 | First number of the common sound. The layout is that of class 1016. The game does not use it |
| 236 | 04 | s32 | Last number |
| 236 | 08 | s32 | Shortest time between two sounds, in 1/60 second |
| 236 | 0C | s32 | Longest time between two sounds, in 1/60 second |
| 236 | 18 | s32 | Sound |
| 238 | 00 | s32 | Distance at which it notices Spyro |
| 238 | 04 | s32 | Attack distance |
| 238 | 08 | s32 | 60 in the files. The game does not use it |
| 238 | 0C | Hit | What happens after a hit |
| 239 | 10 | u32 | Offset of a path |
| 239 | 14 | u32 | Offset of a path |
| 239 | 20 | s16[2] | Class of the ice around it when it is frozen; a value that the game sets |
| 239 | 24 | u32 | Offset of a shared distance: the smallest distance of a moby of the group to moby 34 |
| 239 | 28 | u32 | Offset of a shared word: the moby with this distance |
| 239 | 2C | u32 | Offset of a shared counter: the number of mobys that attack, 5 at most |
| 239 | 30 | u32 | Offset of a shared timer, in 1/60 second. It is 60 after the start of an attack |
| 239 | 34 | s32 | Number of a moby of class 93 |
| 239 | 38 | s32 | Number of a moby of class 314 |
| 239 | 3C | s32 | Number of a moby of class 314 |
| 239 | 44 | u32 | Offset of a path |
| 239 | 48 | u32 | Offset of a path |
| 239 | 50 | s32 | Number of a moby of class 119 |
| 239 | 5C | Box | Space that the code compares with the position of Spyro or of a moby |
| 239 | 74 | Box | Space that the code compares with the position of Spyro or of a moby |
| 240 | 00 | s32 | −1 in the files. The game does not use it |
| 240 | 10 | u32 | Offset of a path |
| 240 | 18 | s32 | Number of a moby of class 440 |
| 240 | 24 | s32 | −1 in the files. The game does not use it |
| 240 | 2C | Home | Start position |
| 241 | 00 | Wander | How the moby walks around its home |
| 241 | 18 | s32 | Timer, in 1/60 second |
| 242 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 242 | 48 | s32 | Number of a moby of class 243 |
| 242 | 4C | s32 | Number of a moby of class 232 |
| 242 | 50 | s32 | Number of a moby of class 1022 |
| 242 | 54 | u32 | Offset of a path |
| 242 | 5C | s32 | Counter on the screen, or −1 if there is none |
| 243 | 00 | u32 | Offset of a path |
| 243 | 04 | u32 | Offset of a path |
| 246 | 00 | s32 | Distance at which it notices Spyro |
| 246 | 04 | s32 | Distance at which it stops |
| 246 | 08 | s32 | Attack distance |
| 246 | 0C | s32 | Time between two attacks, in 1/60 second |
| 246 | 10 | Hit | What happens after a hit |
| 246 | 28 | Home | Start position |
| 246 | 34 | u32 | Offset of a fence, or 0 if there is none |
| 248 | 00 | Home | Start position |
| 248 | 14 | s16 | Angle from Spyro while Spyro turns it |
| 248 | 18 | s32 | Number of a moby of class 248, or −1 if there is none |
| 248 | 1C | s32 | Number of a moby of class 248, or −1 if there is none |
| 249 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 249 | 20 | u32 | Offset of a path, or 0 if there is none |
| 249 | 28 | s32 | Number of a moby of class 253 or 238, or −1 if there is none |
| 249 | 2C | s32 | Number of a moby of class 253, or −1 if there is none |
| 249 | 30 | u8 | State before the talk |
| 249 | 31 | u8 | Animation before the talk |
| 249 | 32 | u8 | 1 if Spyro has hit it, else 0 |
| 249 | 33 | u8 | Kind, 0 to 3 |
| 249 | 38 | s32 | Number of a moby of class 347, or −1 if there is none |
| 249 | 3C | s32 | Number of a moby of class 347, or −1 if there is none |
| 249 | 40 | s32 | −1 in the files. The game does not use it |
| 249 | 44 | u32 | Offset of a word in front of the name. The game does not use it |
| 251 | 04 | s32 | Number of a moby of class 461 |
| 251 | 08 | s32 | −1 in the files. The game does not use it |
| 251 | 28 | s32 | Sound |
| 251 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 251 | 48 | Box | Space that the code compares with the position of Spyro or of a moby |
| 251 | 100 | u32 | Offset of a list of offsets. The game does not use it |
| 251 | 104 | u32 | Offset of pairs s16[2]. The game does not use it |
| 251 | 108 | u32 | Offset of records of 16 bytes. The game does not use it |
| 251 | 14C | s32 | Timer, in 1/60 second |
| 251 | 15C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 251 | 160 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 252 | 04 | s32 | Number of a moby of class 249, or −1 if there is none |
| 252 | 1C | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 253 | 00 | s32 | Behavior, 0 to 6 |
| 253 | 04 | u32 | Offset of a path, or 0 if there is none |
| 253 | 08 | u32 | Offset of a path, or 0 if there is none |
| 253 | 0C | Hit | What happens after a hit |
| 253 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 253 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 253 | 58 | s32 | Attack distance, or −1 if there is none |
| 253 | 5C | s32 | Number of a moby of class 249, 238 or 253, or −1 if there is none |
| 253 | 60 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 254 | 04 | s32 | Timer, in 1/60 second |
| 254 | 08 | s32 | Timer, in 1/60 second |
| 254 | 0C | s32 | Timer, in 1/60 second |
| 254 | 28 | s32 | Number of a moby of class 273 |
| 254 | 30 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 254 | 34 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 256 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 257 | 04 | Hit | What happens after a hit |
| 257 | 1C | s32 | Attack distance |
| 258 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 258 | 2C | s32 | −1 or 18 in the files. The game does not use it |
| 258 | 34 | u32 | Offset of a path |
| 258 | 38 | s32[72] | Numbers of mobys of the game, 8 in each row. Their content drops at the end, or −1 if there is none |
| 259 | 00 | Hit | What happens after a hit |
| 259 | 18 | Home | Start position |
| 259 | 24 | u32 | Offset of a path |
| 259 | 28 | s32 | Number of the moby. Its animation is this number + 13 |
| 259 | 2C | s32 | Number of a moby of class 333 |
| 259 | 30 | u32 | Offset of a shared word. When one moby sets it to 1, the others also change their state |
| 262 | 00 | Hit | What happens after a hit |
| 262 | 18 | s32 | Distance at which it notices Spyro |
| 262 | 1C | s32 | Attack distance |
| 262 | 20 | s16 | Time between two attacks, in 1/60 second |
| 262 | 22 | s16 | Timer, in 1/60 second |
| 262 | 24 | u32 | Offset of a path, or 0 if there is none |
| 262 | 28 | s32 | Behavior |
| 262 | 2C | s32 | −1 in the files. The game does not use it |
| 262 | 30 | s32 | Number of a moby of class 262 or 365, or −1 if there is none |
| 262 | 34 | Wander | How the moby walks around its home |
| 262 | 54 | s32 | Angle that it guards. Used with behavior 2 |
| 263 | 00 | Hit | What happens after a hit |
| 263 | 18 | s32 | Attack distance |
| 263 | 1C | s32 | Near distance |
| 263 | 20 | s32 | Height of its flight above the ground |
| 263 | 28 | s16 | Size, 256 = full size |
| 263 | 2A | s16 | Behavior. See [Values](#values) |
| 263 | 2C | Home | Start position |
| 263 | 38 | u32 | Offset of a fence, or 0 if there is none |
| 263 | 44 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 263 | 48 | u32 | Offset of a path |
| 264 | 00 | Wander | How the moby walks around its home |
| 264 | 28 | s32 | Behavior. See [Values](#values) |
| 264 | 2C | Hit | What happens after a hit |
| 266 | 18 | s32 | Number of a moby of class 362, or −1 if there is none |
| 266 | 20 | s32[4] | Numbers of mobys (class 548), the plates of the task, or −1 if there is none |
| 266 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 266 | 48 | s32 | Number of a moby of class 266, or −1 if there is none |
| 268 | 1C | s32 | Factor for the roll in a turn, set by the game |
| 268 | 20 | s32 | Largest roll, set by the game |
| 268 | 24 | u32 | Offset of a path |
| 268 | 28 | u32 | Offset of a path |
| 268 | 2C | Box | Space that the code compares with the position of Spyro or of a moby |
| 268 | 44 | u32 | Offset of a path |
| 269 | 00 | Home | Start position |
| 269 | 14 | u32 | Offset of a path |
| 269 | 24 | s32 | Number of a moby. It is −1 in the files: there is none |
| 270 | 10 | s32 | −1 in the files. The game does not use it |
| 270 | 1C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 270 | 24 | s32 | 1 if the distance of the camera is 2000, or 0 if it is 2900 |
| 271 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 271 | 2C | s32 | Number of a moby of class 271, or −1 if there is none |
| 271 | 30 | u32 | Offset of a path, or 0 if there is none |
| 271 | 34 | u32 | Offset of a path, or 0 if there is none |
| 272 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 272 | 08 | u32 | Offset of its light. The game sets it |
| 272 | 2C | u8[4] | Byte 2 is 1 if she waits here to talk to Spyro. The game sets 0 when they have talked. Byte 3 is an angle, set by the game |
| 272 | 30 | s32 | Angle of Spyro when he comes back here. The value 0 means the angle of the moby |
| 272 | 3C | s32 | Number of a moby to which it turns, or −1 if it turns to Spyro |
| 272 | 40 | u32 | Offset of a path, or 0 if there is none |
| 273 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 273 | 24 | s32 | Number of a moby of class 300 |
| 273 | 28 | s32 | Number of a moby of class 3 |
| 273 | 2C | Box | Space that the code compares with the position of Spyro or of a moby |
| 277 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 40 |
| 277 | 44 | s32 | Number of a moby of class 531 |
| 277 | 48 | u32 | Offset of a path |
| 277 | 50 | s32 | Counter on the screen, or −1 if there is none |
| 277 | 54 | u32 | Offset of a path |
| 279 | 10 | u32 | Offset of a path |
| 279 | 14 | Flight | How the moby flies |
| 279 | 24 | Box | Space that the code compares with the position of Spyro or of a moby |
| 279 | 3C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 280 | 00 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 282 | 00 | u32 | Offset of a path |
| 282 | 04 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 286 | 00 | s32 | Time at which its cycle starts, in 1/60 second |
| 286 | 04 | s32 | Time that it is open, in 1/60 second |
| 286 | 08 | s32 | Time that it is closed, in 1/60 second. The value 0 means always open |
| 287 | 00 | s32 | Time at which its cycle starts, in 1/60 second |
| 287 | 04 | s32 | Time that it is open, in 1/60 second |
| 287 | 08 | s32 | Time that it is closed, in 1/60 second. The value 0 means always open |
| 289 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 289 | 2C | s32 | Number, 1 to 4. The game does not use it |
| 289 | 30 | s32 | Number of a moby of class 961, or −1 if there is none |
| 291 | 00 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 291 | 04 | s32 | Number of a moby of class 248 |
| 291 | 08 | s32 | Number of a moby of class 248 |
| 292 | 00 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 295 | 00 | Home | Start position |
| 295 | 0C | s16 | Distance at which it notices Spyro |
| 295 | 0E | s16 | Attack distance |
| 295 | 14 | s32 | Number of a moby of class 295, or −1 if there is none |
| 295 | 18 | u32 | Offset of a fence, or 0 if there is none |
| 295 | 1C | Hit | What happens after a hit |
| 297 | 00 | u8 | Number of the path in moby 04 |
| 297 | 01 | u8 | Speed of the fall |
| 297 | 02 | s16 | Timer, in 1/60 second |
| 297 | 04 | s32 | Number of a moby of class 297, or −1 if there is none |
| 297 | 08 | s32 | Number of a moby of class 185 |
| 297 | 0C | u32 | Offset of a fence, or 0 if there is none |
| 297 | 10 | u32 | Offset of a fence, or 0 if there is none |
| 297 | 14 | u32 | Offset of a fence, or 0 if there is none |
| 297 | 18 | u32 | Offset of a fence, or 0 if there is none |
| 297 | 1C | u32 | Offset of a fence, or 0 if there is none |
| 297 | 20 | u32 | Offset of a path, or 0 if there is none |
| 298 | 00 | Home | Start position |
| 298 | 10 | u32 | Offset of a path |
| 298 | 14 | Hit | What happens after a hit |
| 298 | 34 | s32 | Behavior. See [Values](#values) |
| 299 | 0C | s32 | Number of a moby (class 1020) with the memory for the wave of its explosion |
| 300 | 18 | s32 | Number of a moby of class 254 |
| 300 | 1C | s32 | 35 in the files. The game does not use it |
| 300 | 20 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 301 | 00 | Hit | What happens after a hit |
| 301 | 18 | u32 | Offset of a path, or 0 if there is none |
| 301 | 20 | s32 | Attack distance |
| 301 | 24 | s32 | Near distance |
| 301 | 34 | s32 | 1 if it waits until Spyro is in box 38 or 50, else 0 |
| 301 | 38 | Box | Space that the code compares with the position of Spyro or of a moby |
| 301 | 50 | Box | Space that the code compares with the position of Spyro or of a moby |
| 301 | 68 | s16 | 0 in the files |
| 301 | 6A | s16 | Speed up after a hit |
| 301 | 6C | s32 | 1 if it stays at its place, else 0 |
| 301 | 70 | s32 | Number of a moby of class 999, or −1 if there is none |
| 301 | 74 | s32 | Timer, in 1/60 second |
| 301 | 78 | s32 | Sound of the fall |
| 302 | 00 | Wander | How the moby walks around its home |
| 302 | 18 | Hit | What happens after a hit |
| 303 | 00 | s32 | Behavior. See [Values](#values) |
| 303 | 04 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 303 | 08 | u32 | Offset of a shared word: the first racer that has started |
| 303 | 0C | u32 | Offset of a path, or 0 if there is none |
| 303 | 10 | u32 | Offset of a path, or 0 if there is none |
| 303 | 14 | u32 | Offset of a path, or 0 if there is none |
| 303 | 38 | s32 | Turn speed |
| 303 | 3C | s32 | Largest turn speed |
| 303 | 44 | s32 | Number of rounds that are done |
| 303 | 50 | s32 | Number of a moby of class 349, or −1 if there is none |
| 303 | 54 | u32 | Offset of a shared word: the number of the path point where the race starts |
| 303 | 58 | s32 | Number of the racer, 0 to 4 |
| 303 | 5C | u32 | Offset of the colors of the racers: u8[4] for each one |
| 305 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 305 | 2C | s32 | Number of a moby of class 542, or −1 if there is none |
| 305 | 30 | s32 | Number of a moby of class 1023, or −1 if there is none |
| 305 | 34 | u32 | Offset of a path, or 0 if there is none |
| 305 | 38 | u32 | Offset of a path, or 0 if there is none |
| 305 | 40 | s32 | Number of a moby of class 1023, or −1 if there is none |
| 313 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 50 |
| 313 | 54 | s32 | Number of a moby of class 461 |
| 313 | 58 | u32 | Offset of the number that the counter on the screen shows, 15 at most |
| 313 | 5C | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 313 | 64 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 313 | 94 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 313 | 98 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 313 | 9C | s32 | Number of a moby of class 461 |
| 313 | A0 | s32 | Number of a moby of class 54 |
| 316 | 00 | Hit | What happens after a hit |
| 316 | 18 | s32 | Attack distance |
| 316 | 1C | u32 | Offset of a path |
| 316 | 24 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down. The game does not use it |
| 317 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 317 | 28 | s32 | Number of a moby of class 336, or −1 if there is none |
| 317 | 2C | u32 | Offset of a path |
| 317 | 34 | s32 | Timer, in 1/60 second |
| 317 | 38 | s32 | Angle to which it turns the cannon |
| 317 | 3C | s32 | Height to which it turns the cannon |
| 317 | 44 | s32 | Number of a moby of class 999, or −1 if there is none |
| 322 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 322 | 18 | s32 | Chance of a particle in one step, of 1024 |
| 325 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 325 | 24 | s32 | Number of a moby of class 272 |
| 329 | 00 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 330 | 00 | u32 | Offset of a path |
| 330 | 14 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 330 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 331 | 04 | Hit | What happens after a hit |
| 333 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 333 | 34 | Hit | What happens after a hit |
| 333 | 4C | u32 | Offset of a path |
| 333 | 50 | u32 | Offset of a path |
| 333 | 54 | s32[5] | Numbers of mobys that it starts, one after the other, or −1 if there is none |
| 333 | 68 | Home | Start position |
| 333 | 7C | s32 | 128 in the files. The game does not use it |
| 333 | 90 | u32 | Offset of the parts of its way: s32[3] with points of path 4C for each part |
| 333 | 94 | u32 | Offset of its steps: s32[2] for each one, the index of a moby in list 54 and the time until this moby starts in 1/60 second |
| 334 | 08 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down. The game does not use it |
| 334 | 10 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 334 | 14 | s32 | 1 if it starts moby 30 when it is in box 18, else 0 |
| 334 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 334 | 30 | s32 | Number of a moby of class 999, or −1 if there is none |
| 336 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 336 | 20 | s32 | Angle to which it turns, or −1 if there is none |
| 336 | 24 | s32 | Height to which it turns, or −1 if there is none |
| 336 | 30 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 336 | 38 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down. The game does not use it |
| 338 | 04 | s32 | 1 if it is there only in the race, else 0 |
| 338 | 08 | u16 | Number of a point of the race. The moby is hidden between this point and the point at 0A, or 0 if there is none |
| 338 | 0A | u16 | Number of the second point of the race |
| 338 | 0C | s32 | Number of a moby, Hunter in the race, or −1 if there is none |
| 339 | 00 | s32 | Kind of the key. If the value is −1, it is not known yet |
| 339 | 04 | s32 | 1 if it makes no class 272, else 0 |
| 339 | 08 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 341 | 04 | s32 | Number of a moby of class 220, or −1 if there is none |
| 346 |  |  | The game has no code for this class, and does not use the data |
| 347 |  |  | The class has code, but its code does not use the data |
| 348 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 348 | 18 | s32 | Chance of a particle in one step, of 1024 |
| 349 | 00 | s32 | Number of a moby of class 349 |
| 349 | 04 | s32 | 1 if Spyro must fly through 4 of these rings, else 0 |
| 350 | 00 | s32 | Number of a moby (class 185) |
| 350 | 0C | Hit | What happens after a hit |
| 351 | 00 | Home | Start position |
| 351 | 0C | Hit | What happens after a hit |
| 351 | 24 | u32 | Offset of a path |
| 351 | 80 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 351 | A0 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 351 | A4 | u32 | Offset of a path |
| 351 | A8 | u8[13][8] | Thirteen [textures](40-textures.md) of the beams of his attacks, 8 bytes each. The wave of an explosion (class 994) uses 0 to 4 and 5 to 9 in turn: two pictures of the same five beams |
| 353 | 00 | Home | Start position |
| 353 | 14 | u32 | Offset of a path, or 0 if there is none |
| 353 | 18 | u32 | Offset of a path, or 0 if there is none |
| 353 | 1C | u32 | Offset of a path, or 0 if there is none |
| 353 | 24 | u32 | Offset of a shared counter of hits |
| 353 | 28 | Hit | What happens after a hit |
| 353 | 44 | s32 | Height around which it flies |
| 353 | 48 | s32 | Bits. If the value is 1, it attacks only after another moby tells it to |
| 354 |  |  | The game has no code for this class, and does not use the data |
| 360 | 00 | s32 | Timer, in 1/60 second |
| 360 | 04 | u32 | Offset of a path, or 0 if there is none |
| 360 | 08 | Flight | How the moby flies |
| 360 | 18 | Hit | What happens after a hit |
| 362 | 00 | u32 | Offset of a path |
| 362 | 04 | s32 | Number of a moby of class 266 |
| 362 | 08 | s32[4] | Numbers of mobys (class 566) that it wakes, one after the other |
| 362 | 18 | s32 | Number of the present moby of list 08 |
| 362 | 24 | s32[4] | Numbers of mobys (class 548), the plates of the task |
| 362 | 34 | s32 | Number of the present moby of list 38 |
| 362 | 38 | s32[4] | Numbers of mobys that it opens, one after the other |
| 362 | 48 | u32[4] | Offsets of paths places of the camera, one for each moby of list 38 |
| 362 | 5C | Box | Space that the code compares with the position of Spyro or of a moby |
| 362 | 7C | s32 | Number of a moby of class 305 |
| 362 | 80 | Box | Space that the code compares with the position of Spyro or of a moby |
| 363 | 00 | u32 | Offset of a path |
| 364 | 14 | u16 | Number of a point of the race. The moby is hidden between this point and the point at 16, or 0 if there is none |
| 364 | 16 | u16 | Number of the second point of the race |
| 365 | 00 | Hit | What happens after a hit |
| 365 | 18 | s32 | Attack distance |
| 365 | 1C | s32 | 4096 in the files. The game does not use it |
| 365 | 20 | u32 | Offset of a path |
| 365 | 24 | u32 | Offset of a fence |
| 365 | 3C | s32 | Number of a moby (class 365), or −1 if there is none. The game does not use it |
| 365 | 44 | s32 | Number of a moby of class 269, or −1 if there is none |
| 366 | 00 | u8 | Behavior, 0 to 3 |
| 366 | 02 | s16 | Ground animation, or −1 if there is none |
| 366 | 04 | s32 | Timer, in 1/60 second |
| 366 | 14 | Box | Space that the code compares with the position of Spyro or of a moby |
| 366 | 2C | s32 | Number of a moby of class 366, 620 or 410, or −1 if there is none |
| 366 | 30 | s32 | Number of a moby of class 180, 410 or 366, or −1 if there is none |
| 366 | 34 | u32 | Offset of a path, or 0 if there is none |
| 366 | 38 | Hit | What happens after a hit |
| 366 | 50 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 366 | 54 | u32 | Offset of a path, or 0 if there is none |
| 368 | 28 | s32 | Hits that Sparx can take. The game sets it |
| 368 | 30 | s16 | Timer, in 1/60 second |
| 368 | 34 | s32 | Counter on the screen, or −1 if there is none |
| 368 | 3C | s32 | 1 if it shoots at present, else 0 or −1 |
| 368 | 40 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 368 | 48 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 374 | 00 | Hit | What happens after a hit |
| 374 | 18 | u16 | Bits. See [Flags](#flags) |
| 374 | 1A | s16 | Distance |
| 374 | 20 | Box | Space that the code compares with the position of Spyro or of a moby |
| 374 | 38 | u32 | Offset of a path, or 0 if there is none |
| 374 | 3C | Home | Start position |
| 376 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 376 | 24 | u32 | Offset of a path |
| 376 | 44 | s32 | Number of a moby (class 48), or −1 if he goes away at the start |
| 377 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 377 | 24 | u32 | Offset of a path |
| 377 | 28 | Home | Start position |
| 377 | 3C | s32 | Angle at which Spyro stands at the start |
| 377 | 44 | s32 | Number of the counter on the screen, or −1 if there is none yet. The game sets it |
| 377 | 4C | s32 | Sound |
| 377 | 50 | Hit | What happens after a hit |
| 377 | 6C | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 377 | 70 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 379 | 00 | Wander | How the moby walks around its home |
| 379 | 18 | Hit | What happens after a hit |
| 379 | 30 | Flight | How the moby flies |
| 379 | 44 | u32 | Offset of a path |
| 379 | 4C | u32 | Offset of a path |
| 379 | 50 | u32 | Offset of a path |
| 379 | 54 | u32 | Offset of a path |
| 379 | 58 | u32 | Offset of a path |
| 379 | 5C | u32 | Offset of a path |
| 379 | 60 | u32 | Offset of a path |
| 379 | 74 | u32 | Offset of a path |
| 379 | 7C | s32 | Number of the enemy, 0 to 5. It gives its color and its speed |
| 379 | A8 | s32 | Number of a moby of class 117 |
| 379 | AC | u32 | Offset of the colors of the racers: u8[3] for each one |
| 379 | B0 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 382 | 00 | Home | Start position |
| 382 | 0C | s32 | What Sparx gets. See [Values](#values) |
| 382 | 20 | s32 | 1024 in the files. The game does not use it |
| 382 | 24 | s32 | 140 in the files. The game does not use it |
| 382 | 28 | Wander | How the moby walks around its home |
| 382 | 40 | s16 | Distance at which it flies from Spyro |
| 382 | 42 | s16 | Distance at which it comes back |
| 384 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 384 | 2C | u32 | Offset of a path, or 0 if there is none |
| 384 | 30 | u32 | Offset of a path, or 0 if there is none |
| 384 | 34 | s32 | Number of a moby of class 384, or −1 if there is none |
| 384 | 38 | Box | Space that the code compares with the position of Spyro or of a moby |
| 384 | 54 | s32 | Number of a moby of class 384, or −1 if there is none |
| 384 | 58 | s32 | Number of a moby of class 389, or −1 if there is none |
| 384 | 5C | s32 | Number of a moby (class 384) to which the mushroom tops that he throws belong |
| 385 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 387 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 387 | 24 | s32 | Number of a moby of class 366 |
| 387 | 28 | s32 | Number of a moby of class 659 |
| 387 | 2C | s32 | Number of a moby of class 665 |
| 387 | 30 | u32 | Offset of a path |
| 388 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 388 | 24 | u32 | Offset of a path, or 0 if there is none |
| 388 | 28 | s32 | Number of a moby of class 366, or −1 if there is none |
| 390 | 04 | s32 | Time between two enemies, in 1/60 second. The value 0 means 15 |
| 390 | 08 | s32 | Number of a [group](55-mobys.md#groups): 0 to 6 in the files |
| 390 | 0C | s32 | Hits that it can take |
| 390 | 10 | s32 | Number of a moby of class 567, or −1 if there is none |
| 390 | 18 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 391 | 00 | Home | Start position |
| 391 | 0C | Wander | How the moby walks around its home |
| 391 | 24 | s32 | Timer, in 1/60 second |
| 395 | 00 | u32 | Offset of a path |
| 395 | 28 | u32 | Offset of a path |
| 398 | 00 | s32 | Number of a moby of class 132 |
| 401 | 00 | Home | Start position |
| 401 | 0C | Hit | What happens after a hit |
| 401 | 24 | u32 | Offset of a path with one point, the center of the arena |
| 401 | 60 | s32 | Number of a moby of class 488 |
| 401 | 6C | s16 | Tries without its first attack. Each one makes the attack more probable by 30 of 100 |
| 401 | 70 | s16 | Tries without its second attack. Each one makes it more probable by 30 of 100 |
| 401 | 74 | s32[3] | Distances of its shock waves, or −1 if there is none |
| 401 | A8 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 401 | B0 | u32 | Offset of a path |
| 401 | BC | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 402 |  |  | The class has code, but its code does not use the data |
| 408 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 408 | 24 | s32 | −1 in the files. The game does not use it |
| 410 | 00 | Home | Start position |
| 410 | 0C | u32 | Offset of a fence |
| 410 | 10 | s32 | Timer, in 1/60 second |
| 410 | 14 | s32 | Number of a moby of class 366, or −1 if there is none |
| 410 | 18 | Hit | What happens after a hit |
| 415 | 14 | Home | Start position |
| 415 | 38 | u32 | Offset of a path |
| 415 | 58 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 415 | 60 | u32 | Offset of six places: s32[3] for each one, relative to the moby of class 697 that breaks. Its pieces (class 327) start there |
| 415 | 64 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 415 | 68 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 415 | 74 | Hit | What happens after a hit |
| 415 | B8 | u32 | Offset of the directions of 32 pieces (class 361) of an explosion: u8[2] for each one, the angle around z and the angle up or down |
| 416 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 416 | 34 | u32 | Offset of a path |
| 416 | 38 | u32 | Offset of a path, or 0 if there is none |
| 416 | 3C | u32 | Offset of a path, or 0 if there is none |
| 416 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 416 | 58 | Box | Space that the code compares with the position of Spyro or of a moby |
| 416 | 70 | Box | Space that the code compares with the position of Spyro or of a moby |
| 418 | 00 | Hit | What happens after a hit |
| 418 | 18 | Home | Start position |
| 418 | 30 | s32 | Number of a moby of class 538, or −1 if there is none |
| 418 | 34 | s32 | Number of a moby of class 708, or −1 if there is none |
| 418 | 38 | s32 | Number of a moby of class 418, or −1 if there is none |
| 418 | 3C | s32 | Timer, in 1/60 second |
| 418 | 40 | u32 | Offset of a path, or 0 if there is none |
| 418 | 44 | Box | Space that the code compares with the position of Spyro or of a moby |
| 418 | 5C | s32 | Timer, in 1/60 second |
| 419 | 00 | u32 | Offset of a path |
| 419 | 04 | s32 | Number of a moby of class 443 |
| 419 | 08 | s32 | Number of a moby of class 238 |
| 420 | 00 | s32 | Number of its place around the building, 0 to 23. The game does not use it |
| 420 | 04 | s32 | Number of a moby (class 258) |
| 420 | 08 | s32 | Timer, in 1/60 second |
| 420 | 0C | s16[2] | Side of the building on which Spyro is, set by the game; its own side, 0 to 8. It is hidden if Spyro is on a far side |
| 420 | 10 | s32[4] | Numbers of mobys (class 420), blocks of the tank game |
| 420 | 20 | s32[10] | Numbers of mobys (class 422). They must be gone first, or −1 if there is none |
| 420 | 48 | s32[3] | Numbers of mobys (class 258), or −1 if there is none |
| 420 | 54 | u32 | Offset of a path, or 0 if there is none |
| 420 | 58 | u32 | Offset of a path, or 0 if there is none |
| 420 | 5C | u32 | Offset of a path, or 0 if there is none |
| 420 | 60 | u32 | Offset of a path, or 0 if there is none |
| 420 | 64 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 421 | 00 | s16[2] | Number of its place around the building, 0 to 23; its floor, 0 to 2. The pieces into which it breaks copy both |
| 421 | 04 | s32 | −1 if it is not in the grid of the blocks. The game sets −1 when it breaks |
| 421 | 0C | u8[2] | State of its fire |
| 421 | 0E | u8 | Side of the building on which it is, 1 to 8. It is hidden if Spyro is on a far side. The value 0 means never hidden |
| 421 | 10 | s32 | Number of a moby of class 422 or 420, or −1 if there is none |
| 421 | 14 | s32 | Number of a moby of class 420, or −1 if there is none |
| 422 | 00 | s32 | Number of its place around the building, 0 to 23. The game does not use it |
| 422 | 04 | s32 | Number of a moby (class 258), or −1 if there is none |
| 422 | 08 | s32 | Timer, in 1/60 second |
| 422 | 0C | u8[2] | How far it can turn to one side now; the same when no block is beside it |
| 422 | 10 | s32 | Timer, in 1/60 second |
| 422 | 14 | s32 | Number of a moby of class 420, or −1 if there is none |
| 422 | 18 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 424 | 00 | u8[24] | Its movement: speed, time and fall. The game sets it |
| 425 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 425 | 24 | u32 | Offset of a path |
| 425 | 28 | u32 | Offset of a path |
| 425 | 3C | Box | Space that the code compares with the position of Spyro or of a moby |
| 425 | 54 | u32 | Offset of colors: u8[4] for each one |
| 425 | 58 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down |
| 425 | 5C | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 425 | 68 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 428 | 18 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 429 | 00 | u8 | 1 if it notices Spyro from farther away, else 0 |
| 429 | 01 | u8 | Behavior. See [Values](#values) |
| 429 | 02 | s16 | Speed of the fall |
| 429 | 10 | s32 | Timer, in 1/60 second |
| 429 | 14 | s32 | Number of a moby of class 420, or −1 if there is none |
| 431 | 00 | Home | Start position |
| 431 | 14 | u32 | Offset of a path |
| 432 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 432 | 2C | s32 | Number of a moby of class 988 |
| 432 | 30 | u32 | Offset of a path |
| 432 | 38 | u32 | Offset of a path |
| 432 | 3C | s32 | Number of a moby of class 514 |
| 433 | 00 | Hit | What happens after a hit |
| 433 | 18 | s32 | Number of a moby of class 538, or −1 if there is none |
| 433 | 1C | s16 | Distance at which it notices Spyro |
| 433 | 1E | s16 | Attack distance |
| 434 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 434 | 2C | s32 | Number of a moby of class 988 |
| 434 | 30 | u32 | Offset of a path |
| 434 | 38 | u32 | Offset of a path |
| 434 | 3C | s32 | Number of a moby of class 514 |
| 435 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 435 | 2C | s32 | Number of a moby of class 988 |
| 435 | 3C | s32 | Number of a moby of class 514 |
| 436 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 436 | 2C | s32 | Number of a moby of class 988 |
| 436 | 3C | s32 | Number of a moby of class 514 |
| 438 | 00 | Hit | What happens after a hit |
| 438 | 18 | s32 | Number of a moby of class 538, or −1 if there is none |
| 438 | 28 | u32 | Offset of a path, or 0 if there is none |
| 438 | 2C | s16 | Distance at which it notices Spyro |
| 438 | 2E | s16 | Attack distance |
| 438 | 30 | s32 | Number of a moby of class 438, or −1 if there is none |
| 438 | 34 | s32 | 0 or 2 in the files. The game does not use it |
| 440 | 08 | u32 | Offset of a path |
| 440 | 0C | s32 | Number of a moby (class 1020) with the memory for the wave of its explosion |
| 440 | 3C | u32 | Offset of a path |
| 440 | 40 | u32 | Offset of a path |
| 440 | 44 | s32 | Number of a moby of class 240 |
| 440 | 54 | s32 | Number of a moby of class 132 |
| 443 | 00 | u32 | Offset of a path |
| 443 | 04 | s32 | Number of a moby (class 419). The game does not use it |
| 443 | 08 | s32 | Number of a moby (class 238). It goes away when this moby is gone |
| 443 | 0C | u32 | Offset of a path |
| 446 | 00 | Home | Start position |
| 446 | 14 | s32 | Hits that it can take |
| 446 | 20 | u32 | Offset of a path |
| 446 | 24 | u32 | Offset of a path |
| 446 | 28 | u32 | Offset of a path |
| 446 | 2C | u32 | Offset of a path |
| 446 | 34 | u32 | Offset of a path |
| 446 | 44 | u32 | Offset of a path |
| 446 | 78 | s32 | Number of the attack, or −1 if there is none |
| 446 | 80 | s32 | Number of a moby of class 446 |
| 449 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 449 | 20 | Box | Space that the code compares with the position of Spyro or of a moby |
| 449 | 38 | s32 | Number of a moby of class 446, or −1 if there is none |
| 449 | 3C | s32 | Number of a moby of class 446, or −1 if there is none |
| 449 | 40 | s32 | Number of a moby of class 132, or −1 if there is none |
| 449 | 48 | u32 | Offset of a path |
| 449 | 60 | s32 | Counter on the screen, or −1 if there is none |
| 450 | 00 | s16[2] | Number of its place around the building, 0 to 23; its floor, 0 to 2. The pieces into which it breaks copy both |
| 450 | 04 | s32 | −1 if it is not in the grid of the blocks. The game sets −1 when it breaks |
| 450 | 0C | u8[2] | State of its fire |
| 450 | 0E | u8 | Side of the building on which it is, 1 to 8. It is hidden if Spyro is on a far side. The value 0 means never hidden |
| 450 | 10 | s32 | Number of a moby. It is −1 in the files: there is none |
| 450 | 14 | s32 | Number of a moby of class 420 |
| 452 | 00 | Home | Start position |
| 452 | 0C | s32 | Number of a moby. It is −1 in the files: there is none |
| 452 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 453 | 00 | s32 | Number of a moby of class 588, 617 or 622 |
| 453 | 04 | s32 | Number of a moby of class 961 |
| 458 | 00 | Home | Start position |
| 458 | 18 | Hit | What happens after a hit |
| 458 | 30 | s32 | Number of a moby of class 148 or 161, or −1 if there is none |
| 460 | 00 | s32 | Time of the power, in 1/60 second |
| 460 | 08 | s32 | Kind of the power |
| 460 | 20 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 461 | 00 | s32 | Kind of the board. For kind 1 and 2 it has a whirl of class 462 |
| 461 | 04 | s32 | Number of a moby of class 54, 660 or 251 |
| 461 | 08 | s32 | −1 in the files. The game does not use it |
| 461 | 28 | s32 | Sound |
| 461 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 461 | 48 | Box | Space that the code compares with the position of Spyro or of a moby |
| 466 | 04 | s32 | Number of a moby. It is −1 in the files: there is none |
| 466 | 1C | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 468 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 468 | 28 | u32 | Offset of a path |
| 468 | 30 | s32 | Number of a moby of class 182 |
| 468 | 34 | u32 | Offset of a path |
| 468 | 38 | u32 | Offset of a path |
| 475 | 04 | u32 | Offset of a path, or 0 if there is none |
| 475 | 08 | u32 | Offset of a path |
| 475 | 10 | s32 | Number of a moby of class 507 |
| 475 | 14 | Box | Space that the code compares with the position of Spyro or of a moby |
| 475 | 2C | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 477 | 04 | s32 | Number of a moby of class 977 |
| 477 | 08 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 478 | 04 | s32 | Number of a moby of class 977 |
| 478 | 08 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 487 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 3C |
| 487 | 40 | u32 | Offset of a path, or 0 if there is none |
| 487 | 44 | s32 | Number of a moby of class 595 or 220, or −1 if there is none |
| 487 | 4C | s16 | Number of the enemies in the first round |
| 487 | 4E | s16 | Number of the enemies in the second round |
| 487 | 54 | s32 | Number of a moby of class 1022, or −1 if there is none |
| 487 | 58 | u32 | Offset of a path, or 0 if there is none |
| 487 | 5C | Box | Space that the code compares with the position of Spyro or of a moby |
| 488 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 488 | 2C | u32 | Offset of a path |
| 488 | 30 | s32 | Number of a moby of class 401 |
| 489 | 04 | s32 | Number of a moby of class 417 |
| 490 | 00 | Home | Start position |
| 490 | 0C | u32 | Offset of a fence |
| 490 | 14 | s32 | Number of a moby of class 490, or −1 if there is none |
| 490 | 18 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 492 | 04 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 492 | 08 | s32 | Number of a moby of class 977, or −1 if there is none |
| 493 | 04 | s32 | Number of a moby of class 977 |
| 494 | 04 | s32 | Number of a moby of class 977 |
| 495 | 00 | Wander | How the moby walks around its home |
| 495 | 18 | s32 | Timer, in 1/60 second |
| 495 | 1C | Hit | What happens after a hit |
| 496 | 00 | s32 | 1 if it does not use moby 08, else 0 |
| 496 | 04 | s32 | 1 if it comes out of the ground when another moby tells it to, else 0 |
| 496 | 08 | s32 | Number of a moby of class 526, or −1 if there is none |
| 496 | 0C | u32 | Offset of a path, or 0 if there is none |
| 496 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 496 | 3C | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 496 | 40 | s32 | Number of a moby of class 132, or −1 if there is none |
| 497 | 00 | Home | Start position |
| 498 | 00 | s32 | Number of a moby of class 505, 527 or 70 |
| 499 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 499 | 28 | s32 | Number of a moby of class 524, or −1 if there is none |
| 499 | 2C | s32 | Number of a moby of class 988, or −1 if there is none |
| 499 | 30 | u32 | Offset of a path, or 0 if there is none |
| 502 | 00 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 505 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 505 | 2C | s32 | Number of a moby of class 988 |
| 505 | 30 | u32 | Offset of a path |
| 505 | 3C | s32 | −1 in the files. The game does not use it |
| 506 | 00 | u32 | Offset of a path |
| 506 | 04 | s32 | Number of a moby of class 132 |
| 506 | 14 | u32 | Offset of a path |
| 506 | 18 | Hit | What happens after a hit |
| 507 | 04 | s32 | Number of a moby of class 475 |
| 507 | 0C | Hit | What happens after a hit |
| 507 | 24 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 509 | 10 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 509 | 14 | u32 | Offset of a shared word: the number of the counter on the screen |
| 509 | 20 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 514 | 0C | u32 | Offset of a path |
| 516 | 04 | u32 | Offset of a path |
| 517 | 00 | s32 | −1 in the files. The game does not use it |
| 517 | 04 | u32 | Offset of a path |
| 517 | 18 | Hit | What happens after a hit |
| 517 | 30 | s32 | Number of the enemy. The gems for it are given only once. The enemy 4 does not attack |
| 517 | 34 | s32 | Gems that Spyro gets for it |
| 518 | 00 | s32 | Number of a moby of class 653 |
| 518 | 04 | s32 | Point of the race at which it appears. The value 0 means always there |
| 518 | 08 | s32 | Point of the race at which it goes away. The value 0 means never |
| 518 | 0C | u32 | Offset of a path, or 0 if there is none |
| 519 | 00 | u32 | Offset of a path |
| 519 | 04 | s32 | Number of a moby of class 132 |
| 519 | 14 | u32 | Offset of a path |
| 519 | 18 | Hit | What happens after a hit |
| 520 |  |  | The game has no code for this class, and does not use the data |
| 521 | 00 | Home | Start position |
| 521 | 0C | s32 | Field 0C of the butterfly in moby 2C. The value 0 means a random number from 1 to 3 |
| 521 | 10 | s32 | Hits that it can take |
| 521 | 14 | s16 | Distance at which it notices Spyro |
| 521 | 16 | s16 | Attack distance |
| 521 | 18 | s16 | Farthest distance from home |
| 521 | 1A | s16 | State that it takes after the present animation, or 0 if there is none |
| 521 | 2C | s32 | Number of a moby of class 382, or −1 if there is none |
| 523 | 08 | u32 | Offset of a path, or 0 if there is none |
| 523 | 0C | u32 | Offset of a path |
| 523 | 10 | s32 | Number of a moby of class 487 |
| 523 | 1C | Hit | What happens after a hit |
| 523 | 34 | s32 | Number of a moby of class 597, or −1 if there is none |
| 524 |  |  | The class has code, but its code does not use the data |
| 525 | 00 | s32 | 1 if it searches the ground from higher up, else 0 |
| 525 | 04 | s32 | Number of a moby. It is −1 in the files: there is none |
| 525 | 1C | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 526 | 00 | Home | Start position |
| 526 | 0C | s32 | Depth of its movement |
| 526 | 18 | s32 | 1 if it goes down when Spyro stands on it, else 0 |
| 526 | 1C | u32 | Offset of a path, or 0 if there is none |
| 527 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 527 | 2C | s32 | Number of a moby of class 988 |
| 527 | 30 | u32 | Offset of a path |
| 527 | 3C | s32 | Number of a moby of class 514 |
| 528 | 04 | s32 | Timer, in 1/60 second |
| 529 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 529 | 30 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 531 | 00 | Wander | How the moby walks around its home |
| 533 | 00 | s32 | Pointer that the game sets: with the substate 99 it takes the `hits` of this moby. The block is that of class 1011 |
| 533 | 04 | s32[3] | Field of class 1011 |
| 533 | 14 | u32 | Offset of zeros, a field of class 1011 |
| 536 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 536 | 24 | u32 | Offset of a path |
| 536 | 28 | u32 | Offset of a path |
| 536 | 30 | s32 | Radius of his circle around the first point of path 24. Around Spyro: half of it |
| 538 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 538 | 28 | s32 | Number of a moby of class 976 |
| 538 | 2C | s32 | Number of a moby of class 438 |
| 538 | 3C | u32 | Offset of a path |
| 538 | 40 | u32 | Offset of a path |
| 538 | 44 | u32 | Offset of a path |
| 538 | 48 | u32 | Offset of a path |
| 538 | 4C | u32 | Offset of a path |
| 538 | 50 | u32 | Offset of a path |
| 538 | 54 | s32 | Number of a moby of class 418 |
| 538 | 58 | s32 | Number of a moby (class 433). The game does not use it |
| 538 | 5C | s32 | Number of a moby (class 418). The game does not use it |
| 538 | 60 | Box | Space that the code compares with the position of Spyro or of a moby |
| 538 | 78 | Box | Space that the code compares with the position of Spyro or of a moby |
| 538 | 94 | u32 | Offset of a path |
| 538 | A8 | Box | Space that the code compares with the position of Spyro or of a moby |
| 538 | C0 | u32 | Offset of a path |
| 538 | C4 | s32 | Number of a moby of class 418 |
| 538 | C8 | s32 | Number of a moby of class 433 |
| 538 | CC | s32 | Number of a moby of class 418 |
| 538 | D0 | s32 | Number of a moby of class 418 |
| 538 | D4 | s32 | Number of a moby of class 654 |
| 538 | D8 | s32 | Number of a moby of class 646 |
| 538 | DC | s32 | Number of a moby of class 182 |
| 538 | E0 | s32 | Number of a moby of class 643 |
| 538 | E4 | s32 | Number of a moby of class 1023 |
| 538 | E8 | u32 | Offset of a path |
| 539 | 00 | s32 | Timer, in 1/60 second |
| 539 | 04 | u32 | Offset of a path, or 0 if there is none |
| 539 | 08 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 540 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 540 | 30 | s32 | Number of a moby of class 754, 1023 or 969, or −1 if there is none |
| 540 | 34 | u32 | Offset of a path, or 0 if there is none |
| 540 | 38 | s32 | Number of a moby of class 546 or 549, or −1 if there is none |
| 540 | 3C | s32 | Number of a moby of class 549, or −1 if there is none |
| 542 | 00 | s32 | Number of a moby of class 542 |
| 542 | 04 | s32 | Number of a moby of class 542 |
| 542 | 08 | s32 | Number of a moby of class 542 |
| 542 | 0C | s32 | Number of a moby of class 542 |
| 542 | 20 | s32 | Number of a moby of class 204, or −1 if there is none |
| 542 | 24 | s32 | Number of a moby of class 204, or −1 if there is none |
| 542 | 28 | s32 | Number of a moby of class 204, or −1 if there is none |
| 544 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 544 | 24 | s32 | −1 in the files. The game does not use it |
| 545 | 10 | s32 | Number of a moby of class 384 |
| 545 | 14 | s32 | Timer, in 1/60 second |
| 546 | 0C | u32 | Offset of a fence |
| 546 | 10 | Hit | What happens after a hit |
| 546 | 28 | s32 | Number of a moby of class 546, or −1 if there is none |
| 548 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 13, 15, 16, 17 in the files |
| 548 | 04 | s32 | Number of a moby of class 362 |
| 548 | 0C | s32 | Common sound |
| 549 | 04 | u32 | Offset of a path |
| 549 | 08 | Hit | What happens after a hit |
| 550 | 00 | s32 | Number of a moby (class 972), or −1 if there is none |
| 550 | 04 | Hit | What happens after a hit |
| 550 | 1C | u16 | Bits. See [Flags](#flags) |
| 550 | 1E | s16 | Distance |
| 550 | 20 | Box | Space that the code compares with the position of Spyro or of a moby |
| 550 | 38 | u32 | Offset of a path, or 0 if there is none |
| 550 | 3C | Home | Start position |
| 551 | 00 | s32 | Number of a moby (class 972), or −1 if there is none |
| 551 | 04 | Home | Start position |
| 551 | 10 | s32 | Hits that it can take |
| 551 | 14 | s16 | Distance at which it notices Spyro |
| 551 | 16 | s16 | Attack distance |
| 551 | 18 | s16 | Distance at which it stops |
| 551 | 1A | s16 | 1 if it stays on a circle around its first point, else 0 |
| 551 | 1C | u8[2] | First and last angle on the circle |
| 551 | 20 | u32 | Offset of a path, or 0 if there is none |
| 551 | 30 | s32 | −1 in the files. The game does not use it |
| 552 | 00 | Wander | How the moby walks around its home |
| 552 | 18 | Hit | What happens after a hit |
| 552 | 30 | Flight | How the moby flies |
| 552 | 44 | u32 | Offset of a path |
| 552 | 4C | u32 | Offset of a path |
| 552 | 50 | u32 | Offset of a path |
| 552 | 54 | u32 | Offset of a path |
| 552 | 58 | u32 | Offset of a path |
| 552 | 5C | u32 | Offset of a path |
| 552 | 60 | u32 | Offset of a path |
| 552 | 74 | u32 | Offset of a path |
| 552 | 7C | s32 | Number of the enemy, 0 to 5. It gives its color and its speed |
| 552 | A8 | s32 | Number of a moby of class 103 |
| 552 | AC | u32 | Offset of the colors of the racers: u8[3] for each one |
| 552 | B0 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 552 | B4 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 553 | 00 | s16 | Behavior, 0 to 2 |
| 553 | 02 | s16 | Point of path 04. The game sets it |
| 553 | 04 | u32 | Offset of a path |
| 553 | 08 | s32 | Number of a moby of class 11, or −1 if there is none |
| 553 | 0C | s16 | State before the present one |
| 553 | 0E | s16 | Timer, in 1/60 second |
| 553 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 553 | 28 | Hit | What happens after a hit |
| 553 | 40 | s32 | Number of a moby of class 582, or −1 if there is none |
| 556 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 556 | 24 | s32 | Field of another class. The game does not use it |
| 556 | 28 | u32 | Offset of a path |
| 556 | 2C | s32[4] | Fields of another class. The game does not use them |
| 557 | 00 | s32 | Number of a moby (class 972), or −1 if there is none |
| 557 | 08 | u16 | Bits. See [Flags](#flags) |
| 557 | 0A | s16 | Distance |
| 557 | 0C | Box | Space that the code compares with the position of Spyro or of a moby |
| 557 | 28 | Home | Start position |
| 557 | 34 | s32[3] | Numbers of mobys (class 655), the starfish that it makes jump |
| 560 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 84 |
| 560 | 04 | u8 | Number of the talk |
| 560 | 88 | s32 | Number of a moby of class 54 |
| 560 | 8C | u32 | Offset of a list of numbers. The game does not use it |
| 560 | 90 | s32 | −1 in the files. The game does not use it |
| 560 | 94 | s32 | −1 in the files. The game does not use it |
| 560 | A0 | s32[6] | Numbers of mobys, the boards. One for each part of the lesson |
| 560 | B8 | u32 | Offset of a path |
| 560 | BC | u32 | Offset of a path |
| 560 | C0 | u32 | Offset of a path |
| 560 | C4 | u32 | Offset of a path |
| 560 | C8 | u32 | Offset of a path |
| 560 | CC | u32 | Offset of a path |
| 560 | D0 | u32 | Offset of a path |
| 560 | D4 | u32 | Offset of a path |
| 560 | D8 | u32 | Offset of a path |
| 560 | DC | u32 | Offset of a path |
| 560 | E0 | u32 | Offset of a path |
| 560 | E4 | u32 | Offset of a path |
| 560 | E8 | Box[6] | Where Spyro does the parts of the lesson |
| 560 | 178 | Box[6] | More boxes of the parts of the lesson |
| 561 | 10 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 561 | 14 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 562 | 00 | Home | Start position |
| 562 | 0C | Wander | How the moby walks around its home |
| 562 | 24 | s32 | Timer, in 1/60 second |
| 563 | 08 | s32 | 1 in the files. The game does not use it |
| 565 | 00 | Home | Start position |
| 565 | 14 | s32 | Number of a moby of class 969 |
| 566 | 00 | Hit | What happens after a hit |
| 566 | 18 | s32 | Distance at which it notices Spyro |
| 566 | 1C | s32 | Attack distance |
| 566 | 20 | s16 | Time between two attacks, in 1/60 second |
| 566 | 22 | s16 | Timer, in 1/60 second |
| 566 | 28 | s32 | Behavior |
| 566 | 2C | s32 | Number of a moby of class 362 |
| 566 | 30 | s32 | −1 in the files. The game does not use it |
| 566 | 34 | Wander | How the moby walks around its home |
| 566 | 54 | s32 | 101, 185 or 235 in the files. The game does not use it |
| 567 | 00 | s32 | 1 if it is hidden until Spyro is near, else 0 |
| 567 | 04 | s32 | Distance to Spyro |
| 568 | 0C | u32 | Offset of a path |
| 571 | 0C | u32 | Offset of a path |
| 571 | 18 | s32 | −1 in the files. The game does not use it |
| 573 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 573 | 2C | s32 | Number of a moby of class 575 |
| 573 | 38 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 575 | 00 | u32 | Offset of a path |
| 575 | 04 | u32 | Offset of a path |
| 575 | 08 | u32 | Offset of a path |
| 575 | 0C | s32 | Number of a moby of class 573 |
| 575 | 1C | Home | Start position |
| 575 | 30 | s32 | Angle at home |
| 576 | 00 | s32 | Timer, in 1/60 second |
| 576 | 04 | Hit | What happens after a hit |
| 576 | 1C | u32 | Offset of a path, or 0 if there is none |
| 576 | 20 | Box | Space that the code compares with the position of Spyro or of a moby |
| 576 | 38 | u32 | Offset of a moby that starts when Spyro comes near. 0 or −1 in the file |
| 576 | 3C | s16[2] | 0 or −1; speed upward, set by the game |
| 576 | 40 | s32 | Number of a moby of class 576, or −1 if there is none |
| 578 | 04 | s32 | Time between two enemies, in 1/60 second. The value 0 means 15 |
| 578 | 08 | s32 | Number of a [group](55-mobys.md#groups): 7 in the files |
| 578 | 0C | s32 | Hits that it can take |
| 578 | 10 | s32 | Number of a moby. It is −1 in the files: there is none |
| 578 | 18 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 581 | 0C | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 581 | 10 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 582 | 04 | u32 | Offset of a path |
| 582 | 08 | u32 | Offset of a path |
| 582 | 0C | s32 | Number of a moby of class 132 |
| 582 | 1C | Hit | What happens after a hit |
| 583 | 00 | s32[3] | Numbers of [ground animations](42-ground-animation.md) that start when the gate opens for good, or −1 if there is none |
| 583 | 0C | s32 | Time that the gate stays open, in seconds |
| 583 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 583 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 583 | 44 | s32[3] | Numbers of mobys, the lights of these animations, or −1 if there is none |
| 584 | 00 | s32 | −1 in the files. The game does not use it |
| 584 | 04 | u32 | Offset of a path |
| 584 | 08 | u32 | Offset of a path |
| 584 | 0C | u32 | Offset of a path |
| 584 | 10 | s32 | Number of a moby of class 132 |
| 584 | 3C | u32 | Offset of a path |
| 588 | 04 | Home | Start position |
| 588 | 18 | s32 | Hits that it can take |
| 588 | 1C | s32 | Attack distance |
| 588 | 20 | s32 | Number of a moby of class 588, or −1 if there is none |
| 588 | 24 | s32 | Number of a moby of class 588, or −1 if there is none |
| 588 | 28 | s32 | Behavior. See [Values](#values) |
| 588 | 2C | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 588 | 30 | u32 | Offset of a path, or 0 if there is none |
| 588 | 34 | s32 | Number of a moby of class 382, or −1 if there is none |
| 589 | 00 | s16[2] | Highest and lowest height while it moves to the height of Spyro |
| 589 | 04 | s32 | Point of path 24 at which it starts |
| 589 | 0C | Hit | What happens after a hit |
| 589 | 24 | u32 | Offset of a path, or 0 if there is none |
| 589 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 594 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 594 | 28 | s32 | Number of a [ground animation](42-ground-animation.md): −1, 0 in the files |
| 594 | 2C | u32 | Offset of a path |
| 594 | 38 | s32 | Number of a moby of class 962, or −1 if there is none |
| 594 | 3C | s32 | Number of a moby of class 3, or −1 if there is none |
| 595 | 08 | s32 | Part of its movement after a hit. The game sets it |
| 595 | 18 | Home | Start position |
| 595 | 2C | s32 | Angle at home |
| 595 | 30 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 597 | 08 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 598 | 00 | s32 | Number of a moby (class 1020) with the memory for the wave of its explosion |
| 599 | 00 | Home | Start position |
| 599 | 0C | Wander | How the moby walks around its home |
| 599 | 24 | s32 | Timer, in 1/60 second |
| 600 | 04 | Home | Start position |
| 600 | 10 | s32 | Field 0C of the butterfly in moby 30 |
| 600 | 14 | s32 | Hits that it can take |
| 600 | 18 | s16 | Distance at which it notices Spyro |
| 600 | 1A | s16 | Attack distance |
| 600 | 1C | s32 | Distance at which it stops |
| 600 | 30 | s32 | Number of a moby of class 382, or −1 if there is none |
| 602 | 04 | Hit | What happens after a hit |
| 602 | 1C | u16 | Bits. See [Flags](#flags) |
| 602 | 1E | s16 | Distance |
| 602 | 20 | Box | Space that the code compares with the position of Spyro or of a moby |
| 602 | 3C | Home | Start position |
| 605 | 00 | s32 | Timer, in 1/60 second |
| 605 | 08 | Hit | What happens after a hit |
| 605 | 20 | s32 | Number of a moby (class 1020) with the memory for the wave of the explosion of its shots |
| 605 | 24 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 605 | 28 | u32 | Offset of a path, or 0 if there is none |
| 605 | 2C | Box | Space that the code compares with the position of Spyro or of a moby |
| 605 | 48 | s32 | Number of a moby of class 605 or 576, or −1 if there is none |
| 609 | 00 | Hit | What happens after a hit |
| 609 | 18 | s32 | Number of a moby of class 609 |
| 610 | 00 | s32 | Behavior. See [Values](#values) |
| 610 | 04 | u32 | Offset of a shared word: the first racer that has started |
| 610 | 08 | u32 | Offset of a path, or 0 if there is none |
| 610 | 0C | u32 | Offset of a path, or 0 if there is none |
| 610 | 10 | u32 | Offset of a path |
| 610 | 34 | s32 | Turn speed |
| 610 | 38 | s32 | Largest turn speed |
| 610 | 40 | s32 | Number of rounds that are done |
| 610 | 4C | s32 | Number of a moby of class 349, or −1 if there is none |
| 610 | 50 | u32 | Offset of a shared word: the number of the path point where the race starts |
| 610 | 54 | s32 | Number of the racer, 0 to 4 |
| 610 | 58 | u32 | Offset of the colors of the racers: u8[4] for each one |
| 611 | 00 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down |
| 611 | 04 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 617 | 00 | Home | Start position |
| 617 | 14 | s32 | Hits that it can take |
| 617 | 18 | s32 | Number of the next moby of its group. The game sets it |
| 617 | 1C | s32 | Number of a [group](55-mobys.md#groups): 12 in the files |
| 617 | 20 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 617 | 24 | Box | Space that the code compares with the position of Spyro or of a moby |
| 617 | 3C | u32 | Offset of a path |
| 617 | 40 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 620 | 04 | Hit | What happens after a hit |
| 622 | 00 | Home | Start position |
| 622 | 10 | s32 | Hits that it can take |
| 622 | 14 | s32 | Distance at which it notices Spyro |
| 622 | 18 | s32 | Number of a [group](55-mobys.md#groups): −1, 20, 21 in the files |
| 622 | 1C | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 622 | 20 | u32 | Offset of a path, or 0 if there is none |
| 624 | 00 | s32 | Number of a moby (class 972), or −1 if there is none |
| 624 | 08 | s32 | Time between two enemies, in 1/60 second |
| 624 | 0C | s32 | Number of a [group](55-mobys.md#groups): 3 to 13 in the files |
| 624 | 10 | s32 | Hits that it can take |
| 624 | 14 | s32 | Number of a moby. It is −1 in the files: there is none |
| 624 | 1C | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 625 | 00 | s32 | Number of a moby (class 972), or −1 if there is none |
| 625 | 08 | s32 | Time between two enemies, in 1/60 second |
| 625 | 0C | s32 | Number of a [group](55-mobys.md#groups): 8, 16 in the files |
| 625 | 10 | s32 | Hits that it can take |
| 625 | 14 | s32 | Number of a moby. It is −1 in the files: there is none |
| 625 | 1C | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 626 | 00 | s32 | Number of a moby (class 972), or −1 if there is none |
| 626 | 08 | s32 | Time between two enemies, in 1/60 second |
| 626 | 0C | s32 | Number of a [group](55-mobys.md#groups): 5, 9 in the files |
| 626 | 10 | s32 | Hits that it can take |
| 626 | 14 | s32 | Number of a moby. It is −1 in the files: there is none |
| 626 | 1C | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 627 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 627 | 24 | s32 | Level number. It is there only after this level is done. The value −1 means always |
| 627 | 28 | s32 | Number of a moby of class 516, or −1 if there is none |
| 627 | 30 | s32 | Number of a moby of class 988, or −1 if there is none |
| 627 | 34 | u32 | Offset of a path, or 0 if there is none |
| 627 | 38 | u32 | Offset of a path, or 0 if there is none |
| 628 | 00 | s32 | Number of a moby of class 627 |
| 634 | 00 | Hit | What happens after a hit |
| 634 | 28 | u32 | Offset of a path, or 0 if there is none |
| 634 | 2C | s32 | Attack distance, or 0 if there is none |
| 634 | 30 | s32 | Number of a moby of class 999, or −1 if there is none |
| 634 | 38 | s32 | Sound of the fall |
| 635 |  |  | The game has no code for this class |
| 635 | 00 | s32 | First number of the common sound. The layout is that of class 1016. The game does not use it |
| 635 | 04 | s32 | Last number |
| 635 | 08 | s32 | Shortest time between two sounds, in 1/60 second |
| 635 | 0C | s32 | Longest time between two sounds, in 1/60 second |
| 635 | 18 | s32 | Sound |
| 637 | 04 | u32 | Offset of a path |
| 637 | 0C | s16 | Speed up |
| 637 | 10 | u32 | Offset of a path |
| 637 | 14 | u32 | Offset of a path |
| 637 | 18 | s32 | Number of a moby of class 987 |
| 637 | 1C | s32 | Number of a moby of class 132 |
| 637 | 20 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 638 | 10 | s32[2] | −1008 to 658 in the files. The game does not use them |
| 638 | 1C | s32 | Field of another block. The game does not use it |
| 638 | 20 | s16 | Time between two moves, in 1/60 second |
| 638 | 22 | s16 | Timer, in 1/60 second |
| 638 | 24 | s32 | Kind of the movement, 2 to 4 |
| 638 | 30 | s32 | Angle of its circle |
| 638 | 34 | Home | Start position |
| 638 | 44 | s32 | Radius of its circle |
| 638 | 48 | s32 | Speed on its circle |
| 638 | 58 | s32[2] | Numbers of mobys (class 638), the next faces |
| 638 | 70 | u32 | Offset of directions: u8[2] for each one, the angle around z and the angle up or down |
| 642 |  |  | The game has no code for this class, and does not use the data |
| 643 | 00 | s32 | Number of a moby of class 642 |
| 643 | 04 | s32 | Number of a moby of class 686 |
| 643 | 08 | u32 | Offset of a path |
| 643 | 0C | u32 | Offset of a path |
| 643 | 1C | s32 | Timer, in 1/60 second |
| 643 | 28 | s32 | Angle at rest |
| 644 | 04 | s32 | 30 in the files. The game does not use it |
| 644 | 08 | s32 | Number of a [group](55-mobys.md#groups): 1 to 11 in the files |
| 644 | 0C | s32 | Hits that it can take |
| 644 | 10 | s32 | Number of a moby of class 567, or −1 if there is none |
| 645 | 00 | s32 | Number of a moby of class 48, or −1 if there is none |
| 645 | 04 | s32 | Timer, in 1/60 second |
| 646 | 00 | u32 | Offset of a path |
| 646 | 04 | u32 | Offset of a path |
| 646 | 38 | s32 | Number of a moby of class 643 |
| 646 | 40 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 646 | 44 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 651 | 04 | u32 | Offset of a path, or 0 if there is none |
| 651 | 08 | u32 | Offset of a path |
| 651 | 10 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 652 | 00 | s32 | Number of its first animation |
| 652 | 04 | s32 | Number of its first surface |
| 652 | 08 | u32 | Offset of a path, or 0 if there is none |
| 652 | 0C | s32 | Number of the present side |
| 652 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 652 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 652 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 652 | 58 | s32 | Time that its cannon works, in 1/60 second |
| 652 | 5C | s32 | Time that its cannon rests, in 1/60 second |
| 652 | 64 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 653 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 653 | 24 | u32 | Offset of a path |
| 653 | 78 | Home | Start position |
| 653 | 8C | s32 | Angle at which Spyro stands at the start |
| 653 | 90 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 654 |  |  | The game has no code for this class, and does not use the data |
| 655 | 00 | s32 | Number of a moby (class 972), or −1 if there is none |
| 655 | 10 | Home | Start position |
| 656 | 00 | Hit | What happens after a hit |
| 656 | 18 | Home | Start position |
| 656 | 24 | s16 | Behavior. See [Values](#values) |
| 656 | 26 | s16 | Number of the round in which it is there |
| 656 | 28 | u32 | Offset of a path, or 0 if there is none |
| 656 | 2C | u32 | Offset of a path, or 0 if there is none |
| 656 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 656 | 48 | Box | Space that the code compares with the position of Spyro or of a moby |
| 656 | 60 | s32[2] | Numbers of mobys (class 970), the boxes that open a door for it, or −1 if there is none |
| 656 | 68 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 656 | 6C | s16 | Distance at which it notices Spyro |
| 656 | 6E | s16 | Attack distance |
| 656 | 80 | s32 | Number of a moby of class 708, or −1 if there is none |
| 656 | 84 | u32 | Offset of a shared word: the first moby of the group. It looks at the boxes for the group |
| 656 | 88 | u32 | Offset of a shared word that is 1 if the state of a moby at 60 is 1, else 0 |
| 657 | 00 | Hit | What happens after a hit |
| 657 | 18 | Home | Start position |
| 657 | 24 | s16 | 0 in the files |
| 657 | 26 | s16 | Number of the wave in which it comes |
| 657 | 28 | u32 | Offset of a path |
| 657 | 2C | u32 | Offset of a path |
| 657 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 657 | 48 | Box | Space that the code compares with the position of Spyro or of a moby |
| 657 | 60 | s32[2] | Numbers of mobys (class 970), the boxes that open a door for it, or −1 if there is none |
| 657 | 68 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 657 | 6C | s16 | Distance at which it notices Spyro |
| 657 | 6E | s16 | Attack distance |
| 657 | 80 | s32 | Number of a moby of class 708, or −1 if there is none |
| 657 | 84 | u32 | Offset of a shared word: the first moby of the group. It looks at the boxes for the group |
| 657 | 88 | u32 | Offset of a shared word that is 1 if the state of a moby at 60 is 1, else 0 |
| 659 |  |  | The class has code, but its code does not use the data |
| 660 | 04 | s32 | Number of a moby of class 461 |
| 660 | 08 | s32 | −1 in the files. The game does not use it |
| 660 | 28 | s32 | Sound |
| 660 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 660 | 48 | Box | Space that the code compares with the position of Spyro or of a moby |
| 660 | 100 | u32 | Offset of a list of offsets. The game does not use it |
| 660 | 104 | u32 | Offset of pairs s16[2]. The game does not use it |
| 660 | 108 | u32 | Offset of records of 16 bytes. The game does not use it |
| 660 | 14C | s32 | 0x3C0000, in the dialogue at 148 |
| 660 | 15C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 660 | 160 | s32 | −1 in the files. The game does not use it |
| 661 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 661 | 24 | s32 | 1 if it reacts to a hit, else 0 |
| 661 | 28 | s32 | Level number. It is there only after this level is done |
| 661 | 2C | s32 | Number of a moby of class 651 |
| 662 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 662 | 24 | s32 | 1 if it reacts to a hit, else 0 |
| 662 | 28 | s32 | Level number. It is there only after this level is done |
| 662 | 2C | s32 | Number of a moby of class 651 |
| 663 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 663 | 24 | s32 | 1 if it reacts to a hit, else 0 |
| 663 | 28 | s32 | Level number. It is there only after this level is done |
| 663 | 2C | s32 | Number of a moby of class 651 |
| 664 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 664 | 24 | s32 | 1 if it reacts to a hit, else 0 |
| 664 | 28 | s32 | Level number. It is there only after this level is done |
| 664 | 2C | s32 | Number of a moby of class 651 |
| 667 | 00 | s32 | Number of a moby of class 518, or −1 if there is none |
| 667 | 08 | s32 | Time of its movement, in 1/60 second |
| 667 | 0C | s32 | Number of a moby of class 653, or −1 if there is none |
| 667 | 1C | u32 | Offset of a path, or 0 if there is none |
| 667 | 20 | s32 | Point of the race at which it appears, or 0 if there is none |
| 667 | 24 | s32 | Point of the race at which it goes away |
| 667 | 28 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 669 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 669 | 28 | s32 | Level number. It is there only after this level is done |
| 669 | 2C | s32 | Number of a moby of class 651 |
| 670 | 00 | Home | Start position |
| 670 | 14 | s32 | Number of a moby of class 969 |
| 673 | 00 | s32 | Number of a moby of class 518 |
| 673 | 04 | s32 | Point of the race at which it appears |
| 674 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 674 | 24 | s32 | 1 if it reacts to a hit, else 0 |
| 674 | 28 | s32 | Level number. It is there only after this level is done |
| 674 | 2C | s32 | Number of a moby of class 516 |
| 675 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 675 | 24 | s32 | 1 if it reacts to a hit, else 0 |
| 675 | 28 | s32 | Level number. It is there only after this level is done |
| 675 | 2C | s32 | Number of a moby of class 516 |
| 676 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 676 | 24 | s32 | 1 if it reacts to a hit, else 0 |
| 676 | 28 | s32 | Level number. It is there only after this level is done |
| 676 | 2C | s32 | Number of a moby of class 516 |
| 677 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 677 | 28 | s32 | Level number. It is there only after this level is done |
| 677 | 2C | s32 | Number of a moby of class 516 |
| 679 | 00 | u32 | Offset of a path |
| 679 | 14 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 679 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 679 | 1C | s32 | 1 if its sound was played, else 0 |
| 680 | 00 | s32 | Behavior. See [Values](#values) |
| 680 | 04 | u32 | Offset of a shared word: the first racer that has started |
| 680 | 08 | u32 | Offset of a path, or 0 if there is none |
| 680 | 0C | u32 | Offset of a path, or 0 if there is none |
| 680 | 10 | u32 | Offset of a path |
| 680 | 34 | s32 | Turn speed |
| 680 | 38 | s32 | Largest turn speed |
| 680 | 40 | s32 | Number of rounds that are done |
| 680 | 4C | s32 | Number of a moby of class 349, or −1 if there is none |
| 680 | 50 | u32 | Offset of a shared word: the number of the path point where the race starts |
| 680 | 54 | s32 | Number of the racer, 0 to 4 |
| 680 | 58 | u32 | Offset of the colors of the racers: u8[4] for each one |
| 683 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 683 | 24 | s32 | Number of a moby. It is −1 in the files: there is none |
| 684 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 684 | 24 | s32 | −1 in the files. The game does not use it |
| 685 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 685 | 24 | s32 | −1 in the files. The game does not use it |
| 687 | 04 | Hit | What happens after a hit |
| 688 | 08 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 699 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 699 | 24 | s32 | −1 in the files. The game does not use it |
| 699 | 2C | u32 | Offset of a path |
| 699 | 54 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 701 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 703 | 00 | s32 | 1 if it is there only in the race, else 0 |
| 703 | 04 | s32 | Point of the race at which it acts, or −1 if there is none |
| 703 | 08 | s32 | Number of points around it, or 0 if there is none |
| 705 | 04 | s32 | Number of a moby. It is −1 in the files: there is none |
| 705 | 08 | s32 | Hits that it can take. If the value is −1, it cannot be hurt |
| 708 | 08 | s32 | Timer, in 1/60 second |
| 708 | 0C | s32 | Number of the round in which it is there |
| 709 | 00 | s32 | −1 in the files. The game does not use it |
| 709 | 04 | Home | Start position |
| 709 | 10 | s32 | Hits that it can take |
| 709 | 14 | s16 | Distance at which it notices Spyro |
| 709 | 16 | s16 | Attack distance |
| 709 | 18 | s32 | Distance at which it stops |
| 709 | 1C | u8[2] | First and last angle on the circle |
| 709 | 20 | u32 | Offset of a path |
| 709 | 30 | s32 | −1 in the files. The game does not use it |
| 709 | 38 | s32 | Number of a moby. It is −1 in the files: there is none |
| 710 | 00 | u32 | Offset of a path, or 0 if there is none |
| 710 | 04 | u32 | Offset of a path |
| 710 | 08 | s32 | Speed. Distance in each step: value × 10 + 185 |
| 710 | 10 | s32 | Number of a moby of class 339, or −1 if there is none |
| 710 | 14 | s32 | Vertical speed after a hit. If the value is −1492, it bursts when Spyro touches it |
| 710 | 20 | s32 | Number of a moby of class 975, or −1 if there is none |
| 714 | 04 | u32 | Offset of a path |
| 714 | 24 | s32 | Factor for the roll in a turn, 64 = the angle of the turn |
| 714 | 28 | s32 | Largest roll, 4096 = full circle |
| 714 | 2C | u32 | Offset of a path |
| 714 | 30 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 714 | 34 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 714 | 38 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 717 | 00 | s32 | Number of a moby of class 722 |
| 717 | 04 | s32 | Number of a moby of class 721 |
| 717 | 08 | u32 | Offset of a path |
| 717 | 0C | u32 | Offset of a path |
| 717 | 10 | u32 | Offset of a path |
| 717 | 14 | u32 | Offset of a path |
| 717 | 18 | u32 | Offset of a path |
| 718 | 00 | s32 | Behavior. See [Values](#values) |
| 718 | 04 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 718 | 08 | u32 | Offset of a shared word: the first racer that has started |
| 718 | 0C | u32 | Offset of a path, or 0 if there is none |
| 718 | 10 | u32 | Offset of a path, or 0 if there is none |
| 718 | 14 | u32 | Offset of a path |
| 718 | 38 | s32 | Turn speed |
| 718 | 3C | s32 | Largest turn speed |
| 718 | 44 | s32 | Number of rounds that are done |
| 718 | 50 | s32 | Number of a moby of class 349, or −1 if there is none |
| 718 | 54 | u32 | Offset of a shared word: the number of the path point where the race starts |
| 718 | 58 | s32 | Number of the racer, 0 to 4 |
| 718 | 5C | u32 | Offset of the colors of the racers: u8[4] for each one |
| 718 | 60 | Hit | What happens after a hit |
| 718 | 7C | s32 | Height of its movement up and down |
| 718 | 80 | Home | Start position |
| 719 | 00 | Wander | How the moby walks around its home |
| 719 | 18 | s32 | Timer, in 1/60 second |
| 719 | 2C | u32 | Offset of a path, or 0 if there is none |
| 719 | 3C | Hit | What happens after a hit |
| 720 | 04 | Hit | What happens after a hit |
| 720 | 1C | u16 | Bits. See [Flags](#flags) |
| 720 | 1E | s16 | Distance |
| 720 | 20 | s32 | Farthest distance at which it follows Spyro |
| 720 | 24 | Box | Space that the code compares with the position of Spyro or of a moby |
| 720 | 40 | Home | Start position |
| 720 | 4C | s32 | Number of a moby of class 975 or 963, or −1 if there is none |
| 721 |  |  | The game has no code for this class, and does not use the data |
| 722 |  |  | The class has code, but its code does not use the data |
| 724 | 00 | Home | Start position |
| 724 | 0C | s32 | Color of the butterfly that it makes, or −1 if there is none |
| 724 | 14 | s32 | Hits that it can take |
| 724 | 18 | s32 | Number of a [group](55-mobys.md#groups): 0 to 10 in the files |
| 724 | 1C | u32 | Offset of a path, or 0 if there is none |
| 724 | 20 | s32 | Number of a moby of class 975 or 963, or −1 if there is none |
| 724 | 24 | s32 | Number of a moby of class 382, or −1 if there is none |
| 725 | 00 | u8[24] | Its movement: speed, time and fall. The game sets it |
| 726 | 00 | u32 | Offset of a path |
| 726 | 14 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 726 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 728 | 00 | s32 | Number of a moby of class 313, 560 or 103 |
| 728 | 04 | s32 | Animation of moby 00 in which the board is visible |
| 728 | 08 | s32 | A second animation of moby 00 in which the board is visible |
| 729 | 00 | u32 | Offset of a path |
| 729 | 04 | Hit | What happens after a hit |
| 729 | 1C | Flight | How the moby flies |
| 729 | 3C | s32 | 1 if it waits until Spyro is in box 40 or 58, else 0 |
| 729 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 729 | 58 | Box | Space that the code compares with the position of Spyro or of a moby |
| 732 | 00 | u32 | Offset of a path |
| 732 | 14 | Flight | How the moby flies |
| 732 | 24 | Hit | What happens after a hit |
| 732 | 3C | s32 | 1 if it waits until Spyro is in box 40 or 58, else 0 |
| 732 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 732 | 58 | Box | Space that the code compares with the position of Spyro or of a moby |
| 739 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 743 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 745 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 14 |
| 745 | 18 | u32 | Offset of a path |
| 745 | 1C | u32 | Offset of a path |
| 745 | 20 | u32 | Offset of a path |
| 745 | 24 | u32 | Offset of a path |
| 745 | 28 | u32 | Offset of a path |
| 745 | 2C | s32[5] | Numbers of mobys (class 747) that it uses in part 0 of the fight |
| 745 | 40 | s32[3] | Numbers of mobys (class 746) that it uses in part 1 |
| 745 | 4C | s32[3] | Numbers of mobys (class 757) that it uses in part 2 |
| 745 | 70 | u32 | Offset of a path |
| 746 | 00 | s32 | Number of a moby of class 745 |
| 746 | 14 | u32 | Offset of a word. The game does not use it |
| 746 | 24 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 746 | 2C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 747 | 00 | s32 | Number of a moby of class 745 |
| 747 | 14 | u32 | Offset of a word. The game does not use it |
| 747 | 34 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 753 | 00 | Home | Start position |
| 753 | 0C | Hit | What happens after a hit |
| 753 | 38 | s32 | Number of a counter on the screen, or −1 if there is none. The game sets it |
| 753 | 40 | u32 | Offset of the word with the UFO (class 757) that Spyro rides, or 0 if there is none |
| 753 | 4C | s32 | Number of a moby (class 1020) with the memory for the wave of its explosion |
| 753 | C8 | s32 | Number of a moby of class 1023 |
| 753 | CC | u32 | Offset of a path |
| 754 | 00 | s32 | Timer, in 1/60 second |
| 754 | 04 | s16 | Height. The game sets it |
| 754 | 06 | s16 | Angle of its movement up and down |
| 756 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 756 | 2C | s32 | Number of a moby of class 756, or −1 if there is none |
| 756 | 30 | u32 | Offset of a path, or 0 if there is none |
| 756 | 34 | s32 | Number of a moby of class 132, or −1 if there is none |
| 757 | 00 | s32 | Number of a moby of class 745 |
| 757 | 14 | u32 | Offset of a word. The game does not use it |
| 757 | 24 | s32 | −1, also set by the game. The game does not use it |
| 757 | 2C | s32 | Number of a moby (class 1020) with the memory for the wave of its explosion |
| 758 | 00 | s16 | State at the start |
| 758 | 02 | s16 | Common sound, or −1 if there is none |
| 758 | 04 | Box | Space that the code compares with the position of Spyro or of a moby |
| 758 | 1C | Home | Start position |
| 758 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 761 | 00 | u32 | Offset of a path |
| 761 | 04 | Flight | How the moby flies |
| 761 | 14 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 762 | 00 | s32 | Number of a moby of class 761 |
| 762 | 08 | Hit | What happens after a hit |
| 762 | 20 | s32 | Speed of its shot |
| 767 | 00 | s32 | 1 in the files. The game does not use it |
| 767 | 04 | s32 | Margin of box 08 |
| 767 | 08 | Box | Space that the code compares with the position of Spyro or of a moby |
| 767 | 20 | Home | Start position |
| 767 | 48 | u32 | Offset of a path |
| 767 | 4C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 941 |  |  | The game has no code for this class, and does not use the data |
| 942 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 944 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 944 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 944 | 30 | s32 | Number of a moby of class 528, or −1 if there is none |
| 945 | 00 | s32 | Number of the surface |
| 945 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): 15, 16, 17, 18 in the files |
| 945 | 08 | s32 | Bits of the hits that break it |
| 945 | 0C | s16 | Class of the parts, or −1 if there is none |
| 945 | 0E | s16 | Number of the parts |
| 945 | 10 | s32 | 1 in the files. The game does not use it |
| 945 | 14 | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 945 | 20 | s32 | Common sound, or −1 if there is none |
| 947 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 948 | 00 | s32 | Gems that open it |
| 948 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): 0, 1, 2, 3 in the files |
| 948 | 08 | s32 | Number of a [ground animation](42-ground-animation.md): −1 in the files |
| 948 | 0C | s32 | Common sound, or −1 if there is none |
| 949 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 950 | 00 | s32 | Eggs that open it |
| 950 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): 6 in the files |
| 950 | 08 | s32 | Number of a [ground animation](42-ground-animation.md): 7 in the files |
| 950 | 0C | s32 | Common sound, or −1 if there is none |
| 951 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 1 in the files |
| 951 | 04 | s32 | Common sound, or −1 if there is none |
| 952 | 00 | s32 | −1 in the files. The game does not use it |
| 952 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): 3 to 17 in the files |
| 953 | 00 | u32 | Offset of a path |
| 953 | 04 | s32 | Number of a moby of class 714 |
| 953 | 08 | s32 | Number of a moby of class 12 |
| 955 | 00 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 956 | 00 | s16 | Ground animation |
| 956 | 02 | s16 | 0, or another value when it starts. The counter sets it |
| 957 | 00 | s32 | Number of a moby of class 961 |
| 958 | 00 | s32 | Number of a moby of class 988 |
| 959 |  |  | The class has code, but its code does not use the data |
| 960 | 00 | s32 | Behavior. See [Values](#values) |
| 960 | 04 | s32 | Number of a [group](55-mobys.md#groups): 9, 10, 11 in the files |
| 960 | 08 | s32 | 1 if the hint is still needed, else 0 |
| 961 |  |  | The game has no code for this class, and does not use the data |
| 962 | 00 | u32 | Offset of a path |
| 963 | 00 | s32 | Timer, in 1/60 second |
| 963 | 04 | u32 | Offset of a path |
| 963 | 08 | u32 | Offset of a path |
| 963 | 0C | s32[12] | Numbers of mobys (class 705), the parts of the bugbot's body |
| 965 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 5, 6 in the files |
| 965 | 04 | s32 | Class of the pieces, or −1 if there is none |
| 965 | 08 | s32 | Number of the pieces, or 0 if there is none |
| 965 | 0C | u32 | Offset of the places on the model where its fragments start: s32[3] for each one, from the position of the moby |
| 965 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 965 | 28 | s32 | Number of a moby of class 468, or −1 if there is none |
| 966 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 968 | 08 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 968 | 0C | s32 | Number of a [ground animation](42-ground-animation.md): 1 to 8 in the files |
| 969 | 04 | s32 | Number of turns |
| 969 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 969 | 30 | s32 | Number of a moby of class 540 |
| 970 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 970 | 20 | s32 | Number of a [ground animation](42-ground-animation.md): 3 to 8 in the files |
| 971 | 00 | s32 | Distance to Spyro |
| 972 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 12 in the files |
| 972 | 04 | Box | Space that the code compares with the position of Spyro or of a moby |
| 972 | 1C | Box | Space that the code compares with the position of Spyro or of a moby |
| 972 | 34 | s32 | Number of a moby of class 622, or −1 if there is none |
| 974 | 04 | s32 | Number of a moby, the first brother |
| 974 | 08 | s32 | Number of a moby, the second brother |
| 975 | 10 | s16 | Distance between two parts of the stack |
| 975 | 12 | s16 | Animation that it starts when the stack is gone, or −1 if there is none |
| 975 | 18 | s32 | Size of the parts. If the value is −1, it is a stack of plants |
| 975 | 1C | Box | Space that the code compares with the position of Spyro or of a moby |
| 975 | 34 | s32 | Number of a moby of class 339, or −1 if there is none |
| 975 | 3C | s32 | Number of a moby of class 617 or 963, or −1 if there is none |
| 976 | 1C | s32 | Number of a moby of class 538 |
| 977 | 04 | s32 | Number of enemies for this task |
| 977 | 0C | s32 | Number of a moby of class 220 |
| 977 | 10 | s32 | Number of a moby of class 220 |
| 977 | 14 | Box | Space that the code compares with the position of Spyro or of a moby |
| 977 | 2C | s32 | Number, 1 to 5. The game does not use it |
| 978 | 00 | u32 | Offset of a path |
| 978 | 1C | s32 | Kind of the ground on which the slide starts |
| 979 | 00 | s32 | [ground animation](42-ground-animation.md) |
| 981 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 13 in the files |
| 981 | 04 | s32 | Number of a moby of class 339, or −1 if there is none |
| 981 | 08 | Box | Space that the code compares with the position of Spyro or of a moby |
| 981 | 24 | s32 | Number of a [group](55-mobys.md#groups): −1 to 12 in the files |
| 981 | 28 | s32 | Number of a moby of class 588, or −1 if there is none |
| 982 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 982 | 18 | s32 | Number of a moby (class 982), the place to which the camera flies |
| 983 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 983 | 18 | s32 | Number of a moby (class 132), the egg that it waits for |
| 984 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 984 | 18 | s32 | Added to the height of the water of the level |
| 985 | 04 | s32 | Number of mobys of class 367 that it still makes in this round |
| 985 | 08 | Box | Space that the code compares with the position of Spyro or of a moby |
| 985 | 20 | u32 | Offset of a path |
| 985 | 24 | u32 | Offset of a path |
| 985 | 5C | s32 | Number of a moby of class 388 |
| 986 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 986 | 18 | s32 | Number of a moby of class 366, 257 or 410 |
| 986 | 1C | s32 | Height of box 00 |
| 986 | 20 | s32 | State of moby 18 that ends it, or −1 if there is none |
| 987 | 00 | s32[6] | Numbers of mobys (class 637) that it wakes |
| 987 | 20 | Box | Space that the code compares with the position of Spyro or of a moby |
| 987 | 38 | Box | Space that the code compares with the position of Spyro or of a moby |
| 988 | 00 | s32 | Level number |
| 988 | 04 | s32 | 1 if the name also shows when the camera is behind the portal, else 0 |
| 988 | 08 | s32 | Eggs that open it, or 0 if there is none |
| 988 | 0C | s32 | Number of the price of Moneybags, or −1 if there is none |
| 988 | 10 | s32 | Number of a [ground animation](42-ground-animation.md): −1 to 8 in the files |
| 991 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 993 | 00 | s32 | Number of the level |
| 993 | 04 | s32 | [ground animation](42-ground-animation.md) that starts when Spyro has the first egg of this level |
| 995 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 995 | 18 | s32 | Lowest height of Spyro |
| 995 | 1C | s32 | Highest height of Spyro |
| 995 | 20 | Home | Start position |
| 995 | 2C | u32 | Offset of a path, or 0 if there is none |
| 995 | 30 | s32[2] | Numbers of mobys (class 13, 4). When one is gone, it goes away too, or −1 if there is none |
| 995 | 38 | s32 | Distance to Spyro, or −1 if there is none |
| 996 | 04 | u32 | Offset of a path |
| 997 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 999 | 00 | s32 | Number of the [surface](60-collision.md) that breaks |
| 999 | 04 | s32 | [ground animation](42-ground-animation.md) that shows the broken part |
| 999 | 08 | s32 | `hits` that break it. The value −1 means all |
| 999 | 0C | s16[2] | Class of the pieces; their number |
| 999 | 10 | s32 | Kind of the pieces. See [Values](#values) |
| 999 | 14 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 999 | 18 | s32 | Behavior. See [Values](#values) |
| 999 | 1C | u32 | Offset of a path, or 0 if there is none |
| 999 | 20 | s32 | Common sound, or −1 if there is none |
| 999 | 24 | s32 | 1 if it is already broken when Spyro has the first egg of the level, else 0 |
| 1001 | 00 | s32 | Time that it stays on, in 1/60 second |
| 1001 | 08 | s32 | Number of a [ground animation](42-ground-animation.md): 0, 1, 2 in the files |
| 1001 | 0C | s32 | Number of a [ground animation](42-ground-animation.md): −1, 3 in the files |
| 1001 | 10 | s32 | Common sound, or −1 if there is none |
| 1002 | 00 | s32 | Class of the container (or of the moby) that it makes again |
| 1002 | 08 | s32 | Time until it comes back, in 1/60 second |
| 1003 |  |  | The class has code, but its code does not use the data |
| 1004 | 00 | s32 | Behavior. See [Values](#values) |
| 1006 | 00 | s32 | Number of the surface |
| 1006 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): 6, 7, 8, 9 in the files |
| 1006 | 08 | s32 | Width of the wall |
| 1006 | 0C | s32 | Height of the wall |
| 1008 |  |  | The game has no code for this class |
| 1008 | 0C | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 1009 | 00 | s32[3] | Push in the direction of the moby |
| 1010 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1010 | 18 | s32 | Chance of a particle in one step, of 1024 |
| 1011 | 00 | s32 | Number of a moby of class 202, 203 or 207 |
| 1011 | 04 | Home | Start position |
| 1011 | 14 | u32 | Offset of a shared counter. The moby takes its number from the counter, and number × 15 is the start value of the timer at 10 |
| 1012 |  |  | The class has code, but its code does not use the data |
| 1013 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1013 | 18 | u32 | Offset of a path |
| 1013 | 1C | u32 | Offset of a path |
| 1013 | 20 | s32 | Number of a moby of class 160 |
| 1013 | 2C | s32 | Number of a moby of class 1008 |
| 1013 | 3C | s32 | Height from the first point at which the beam aims up to the feet of Spyro |
| 1013 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1013 | 58 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1013 | 70 | s32 | Sound |
| 1014 | 00 | u32 | Offset of a path |
| 1014 | 0C | s32 | Speed of the throw |
| 1014 | 10 | s32 | Class of the moby that it throws |
| 1016 | 00 | s32 | Common sound |
| 1016 | 04 | s32 | Last common sound. The game takes a random number between 00 and 04. If the value is −1, only the sound at 00 is used |
| 1016 | 08 | s32 | Shortest time between two sounds, in 1/60 second |
| 1016 | 0C | s32 | Longest time between two sounds, in 1/60 second |
| 1016 | 10 | u32 | Offset of a path, or 0 if there is none |
| 1016 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 1018 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1020 |  |  | The game has no code for this class |
| 1020 | 0C | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 1021 | 00 | s32 | Bits. See [Flags](#flags) |
| 1021 | 04 | s32 | Radius of the sphere around the moby |
| 1021 | 08 | s32[3] | Center of the box |
| 1021 | 14 | s32 | Half length of the box |
| 1021 | 18 | s32 | Half width of the box |
| 1021 | 1C | s32 | Angle of the box |
| 1022 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1022 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1022 | 30 | s32 | Number of a moby of class 1022 |
| 1022 | 34 | s32 | Number of the sublevel to which it leads |
| 1022 | 38 | s32 | Height of box 00 |
| 1022 | 3C | s32 | Height of box 18 |
| 1022 | 40 | s32 | Number of its own sublevel |
| 1022 | 44 | s32 | State of Spyro after the change. See [Values](#values) |
| 1022 | 48 | s32 | Number of a flag in the saved game, or −1 if there is none |
| 1023 | 00 | s32 | Height |
| 1023 | 04 | s32 | Radius |
| 1023 | 08 | s32 | Kind in bits 0 to 6. Bit 7 has no effect. See [Values](#values) |
| 1023 | 10 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 1023 | 14 | s32 | Number of a moby of class 999, or −1 if there is none |

## Values

| Class | Offset | Value | Description |
|---|---|---|---|
| 44 | 44 | 0 | He waits for Spyro |
| 44 | 44 | 1 | He waits until moby 54 is gone |
| 44 | 44 | 2 | He goes along path 3C when Spyro comes near |
| 75 | 44 | 1 | It is at the first point of path 48 |
| 75 | 44 | 0 | It is at the second point |
| 88 | 00 | 0 | It is there until the task has flag 4 |
| 88 | 00 | 1 | It is there from flag 4 until flag 8 |
| 126 | 68 | 1 | It plays animation 5 for 3 to 4 seconds |
| 126 | 68 | 0 | It plays animation 0 for 2 to 3 seconds |
| 155, 226 | 28 | 0 | It walks around home |
| 155, 226 | 28 | 2 | It stands |
| 189 | 24 | 0 | Usual |
| 189 | 24 | 1 | It waits until moby 28 is gone |
| 189 | 24 | 2 | It sleeps first |
| 189 | 24 | 3 | It stands on the ground |
| 263 | 2A | 0 | Usual |
| 263 | 2A | 1 | It attacks at any distance |
| 263 | 2A | 2 | It cannot be hurt |
| 264 | 28 | 1 | It stands |
| 264 | 28 | 0 | It walks around home |
| 298 | 34 | 0 | It leaves a butterfly after a hit |
| 298 | 34 | 1 | It leaves an extra life, and flees faster |
| 303, 610, 680, 718 | 00 | 1 | It is one of the racers |
| 303, 610, 680, 718 | 00 | 0 | It is a target of the flight |
| 382 | 0C | 0 | He can take 2 more hits, 6 at most |
| 382 | 0C | 1, 3, 5 | He gets 9 uses of a power |
| 382 | 0C | 2, 6 | He gets a power for 25 seconds |
| 382 | 0C | 4 | He gets 300 units of a power. With the value 6 the moby blinks |
| 429 | 01 | 1 | It falls to the ground at the start |
| 429 | 01 | 2 | It falls to the ground from a higher place |
| 588 | 28 | 0 | It can be hurt itself |
| 588 | 28 | Not 0 | Only moby 20 can be hurt |
| 656 | 24 | 0 | Usual |
| 656 | 24 | 1 | It attacks only when Spyro is nearer than the distance at 6E |
| 960 | 00 | 0 | Sparx must fly in two directions at once |
| 960 | 00 | 1 | Sparx must shoot |
| 999 | 10 | 0 | They are fragments |
| 999 | 10 | 1 | They are mobys at the points 14 |
| 999 | 10 | 2 | They are mobys along path 1C |
| 999 | 18 | 1 | It breaks when Spyro, in state 15, falls on a surface of type 10 |
| 999 | 18 | 0, 2 | It breaks from `hits` |
| 1004 | 00 | 0 | It always rains |
| 1004 | 00 | 1 | It rains only when its substate is not 0 |
| 1022 | 44 | 0 | The state is 3 (he falls) |
| 1022 | 44 | 1 | The state is 7 |
| 1023 | 08 | 0 | It is on |
| 1023 | 08 | 1 | It is on while Spyro is near |
| 1023 | 08 | 2 | It is off |
| 1023 | 08 | 3 | It is on when Spyro is farther than the radius + 0x800 |
| 1023 | 08 | 4 | It is on when Spyro has the first egg of the level |
| 1023 | 08 | 5 | It is on when moby 14 is gone |

## Flags

A field can have more than one flag.

| Class | Offset | Flag | Description |
|---|---|---|---|
| 225 | 00 | 1 | It waits until Spyro is in the box or moby 50 is gone |
| 225 | 00 | 2 | It notices Spyro also when the camera does not look at the moby |
| 225 | 00 | 4 | Other enemies do not wake it |
| 374 | 18 | 1 | It wakes up when Spyro is nearer than the distance at 1A |
| 374 | 18 | 2 | It wakes up when Spyro is in box 20 |
| 374 | 18 | 4 | A hit wakes its group |
| 374 | 18 | 200 | It does not wake up when Spyro is near or in the box |
| 550, 602 | 1C | 1 | It wakes up when Spyro is nearer than the distance at 1E |
| 550, 602 | 1C | 2 | It wakes up when Spyro is in box 20 |
| 550, 602 | 1C | 4 | A hit wakes its group |
| 557 | 08 | 1 | It wakes up when Spyro is nearer than the distance at 0A |
| 557 | 08 | 2 | It wakes up when Spyro is in box 0C |
| 557 | 08 | 4 | A hit wakes its group |
| 720 | 1C | 1 | It wakes up when Spyro is nearer than the distance at 1E |
| 720 | 1C | 2 | It wakes up when Spyro is in box 24 |
| 720 | 1C | 4 | A hit wakes its group |
| 1021 | 00 | 1 | It is on |
| 1021 | 00 | 2 | It has no soft zone in front of the limit |
| 1021 | 00 | 4 | The height counts too, and the game turns Spyro |
| 1021 | 00 | 8 | The space is a box, not a sphere |

## Unknown

See [Appendix D](D-unknown.md#moby-data).
