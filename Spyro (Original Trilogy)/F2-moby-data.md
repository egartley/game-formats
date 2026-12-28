# Appendix F2: Moby data of S2

The fields of the [moby data](55-mobys.md#moby-data) of each class. The [names of the classes](E-classes.md#s2) are in Appendix E.

- **Offsets:** they count from the start of the moby data, and are hexadecimal. "Moby 04", "path 1C" or "box 30" is the field at this offset.
- **Types:** Home, Box and Wander are blocks of [Behavior of mobys](58-behavior.md). The paths and fences are on the same page.
The type Dialogue is a [dialogue](57-dialogue.md).
- **"Offset of":** the field has the offset of other data, from the start of the scene. Mobys can share this data.
- **"It":** the moby that has the data.
- **Units:** speeds, distances and heights are in position units. For a [step](58-behavior.md), see the same page. 256 units of an angle are one turn, if the text does not have another number.
- **"The game does not use it":** the field has a value in the files, but no code of the level reads it.
- **Classes that share data:** many mobys whose code does not use the data share the block of another class. For example, 32 shares the block of class 374, and 65 and 115 the block of class 49.
- Classes without a value in their data are not in the table. [Gems, containers and eggs](56-items.md) has the details of the classes for gems and eggs.

## Fields

| Class | Offset | Type | Description |
|---|---|---|---|
| 1 | 10 | s32 | Angles on the ground |
| 1 | 14 | u8 | 1 if it has touched steep ground and cannot land before it bounces, else 0. The game sets it |
| 3 | 00 | s32 | Class of the animals that it brings back |
| 3 | 08 | s32 | Time between two checks, in 1/60 second |
| 7 | 00 | s32 | First number of the common sound |
| 7 | 04 | s32 | Last number. The game takes a random number between the first and the last. If the value is 0, only the first number is used |
| 7 | 08 | s32 | Shortest time between two sounds, in 1/60 second |
| 7 | 0C | s32 | Longest time between two sounds, in 1/60 second |
| 7 | 14 | s32 | Number of a moby. It is −1 in the files: there is none |
| 7 | 1C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 7 | 20 | u32 | Offset of a path, or 0 if there is none |
| 17 | 00 | s32 | 1 if the game must set the start values, else 0. It then sets the field to 0 |
| 17 | 04 | s32 | Number of a moby (class 105) at which it hangs |
| 21 | 10 | Home | Start position |
| 23 | 00 | s32 | Number of a moby of class 21 |
| 23 | 04 | s32 | Number of a moby of class 21 |
| 23 | 0C | u32 | Offset of a path |
| 26 | 00 | u32 | Offset of a path |
| 26 | 28 | s32 | Behavior. If the value is 2, it attacks only when Spyro is in box 30 |
| 26 | 2C | s32 | 1 if it still has to be counted, else 0 |
| 26 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 30 | 00 | s32 | Box, empty in the files |
| 30 | 18 | s32 | Timer, in 1/60 second |
| 30 | 1C | s32 | Number of a moby. It is −1 in the files: there is none |
| 31 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 31 | 1C | s32 | Number of a moby of class 487 |
| 32 |  |  | The class has code, but its code does not use the data |
| 33 | 00 | s32 | Field of class 35, which shares the block. The game does not use it |
| 33 | 04 | u32 | Offset of a path |
| 33 | 18 | s32[3] | Field of class 35 |
| 33 | 2C | s32 | Field of class 35 |
| 35 | 00 | s32 | Number of a moby of class 403 |
| 35 | 04 | u32 | Offset of a path |
| 35 | 18 | Home | Start position |
| 35 | 2C | s32 | Angle at rest |
| 38 | 0C | u32 | Offset of a path |
| 38 | 10 | s32 | Behavior. If the value is 4, it uses the height of the ground in another way when it flies |
| 38 | 14 | s32 | Number of a moby of class 57, or −1 if there is none |
| 38 | 20 | s32 | Timer, in 1/60 second |
| 38 | 24 | s32 | Point of the path at which it stays in the air when Spyro is farther than 8000. At other points it lands, or −1 if there is none |
| 38 | 28 | s32 | Present point of the path |
| 38 | 30 | s32 | Height above the ground |
| 38 | 34 | s32 | 1 if it waits for the timer at 20, else 0 |
| 40 | 10 | s32 | Distance that its attack has reached. It grows to 6500. If the value is −1, there is no attack |
| 40 | 20 | u32 | Offset of a path |
| 40 | 24 | s32 | Number of a moby of class 40, 57 or 122, or −1 if there is none |
| 40 | 28 | s32 | Behavior. If the value is 3, it guards moby 24 |
| 40 | 2C | u32 | Offset of a path |
| 40 | 30 | u32 | Offset of a path |
| 40 | 34 | Box | Space that the code compares with the position of Spyro or of a moby |
| 40 | 4C | Box | Space that the code compares with the position of Spyro or of a moby |
| 40 | 6C | Box | Space that the code compares with the position of Spyro or of a moby |
| 42 | 00 | Wander | How the moby walks around its home |
| 42 | 14 | s32 | Number of a moby of class 21 |
| 42 | 18 | s32 | Number of a moby of class 21 |
| 42 | 1C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 42 | 24 | u32 | Offset of a path |
| 43 | 00 | Wander | How the moby walks around its home |
| 44 | 0C | s32 | Number of a moby of class 48, or −1 if there is none |
| 44 | 14 | s32 | Distance to Spyro at which it starts. The value 0 means at once |
| 44 | 18 | s32 | Timer, in 1/60 second |
| 44 | 20 | s32 | Timer, in 1/60 second |
| 44 | 24 | s16 | Distance to Spyro at which it leaves its place. The value 0 means never |
| 44 | 28 | s32 | Number of a moby of class 91, or −1 if there is none |
| 44 | 2C | u32 | Offset of a path |
| 46 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 47 | 0C | s32 | Behavior. See [Values](#values) |
| 47 | 14 | u32 | Offset of a path |
| 47 | 18 | s32[3] | Numbers of mobys (class 53), the switches that it goes to, or −1 if there is none |
| 47 | 40 | Home | Start position |
| 47 | 50 | s32 | Number of a moby of class 92 |
| 47 | 58 | u32 | Offset of a shared counter |
| 47 | 60 | s32 | Number of a moby (class 49), or −1 if there is none. The game does not use it |
| 47 | 64 | s32 | Number of a moby of class 47, or −1 if there is none |
| 47 | 68 | s32 | Number of a moby of class 52, or −1 if there is none |
| 47 | 6C | s32 | 1 if it attacks, else 0 |
| 48 | 10 | u32 | Offset of a path |
| 48 | 20 | Home | Start position |
| 48 | 2C | s32 | Number of a moby of class 44 |
| 48 | 38 | s32 | 0, 700 or 2400 in the files. The game does not use it |
| 48 | 3C | s32 | Highest speed |
| 48 | 50 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 49 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 49 | 34 | s32 | Number of a moby (class 92), or −1 if there is none. The game does not use it |
| 49 | 38 | s32 | Number of a moby of class 47 or 1024, or −1 if there is none |
| 49 | 3C | s32 | Number of a moby of class 47, or −1 if there is none |
| 49 | 40 | u32 | Offset of a path |
| 49 | 44 | s32 | Number of a moby of class 52, or −1 if there is none |
| 49 | 50 | Box | Space that the code compares with the position of Spyro or of a moby |
| 49 | 68 | Box | Space that the code compares with the position of Spyro or of a moby |
| 49 | 80 | Box | Space that the code compares with the position of Spyro or of a moby |
| 49 | 98 | u32 | Offset of a path, or 0 if there is none |
| 50 | 00 | s32 | Number of a moby of class 50, or −1 if there is none |
| 50 | 04 | u32 | Offset of a path |
| 51 |  |  | The game has no code for this class, and does not use the data |
| 52 | 00 | Home | Start position |
| 52 | 30 | u32 | Offset of a path |
| 53 | 00 | u32 | Offset of a path |
| 53 | 04 | u32 | Offset of a path |
| 53 | 08 | u32 | Offset of a path |
| 53 | 0C | s32 | 2 in the files. The game does not use it |
| 53 | 18 | s32 | Number of a moby (class 92). The game does not use it |
| 53 | 1C | s32[5] | Numbers of mobys (class 64), the lightning that it switches on |
| 53 | 30 | s32 | Number of a [ground animation](42-ground-animation.md): 11 to 22 in the files |
| 55 | 00 | u32 | Offset of a path, or 0 if there is none |
| 55 | 04 | s32 | Point of the path of moby 14 at which it starts |
| 55 | 14 | s32 | Number of a moby of class 81 |
| 55 | 18 | s32 | Distance to moby 14, in points |
| 56 | 08 | s32 | Number of the present box, 0 or 1, or −1 if there is none |
| 56 | 0C | s32[2] | Numbers of [ground animations](42-ground-animation.md), one for each box |
| 56 | 14 | Box[2] | Where Spyro can turn it on |
| 56 | 48 | s32[2] | Numbers of mobys, one for each box |
| 56 | 54 | s32[2] | Numbers of mobys, switched on together with the box, or −1 if there is none |
| 57 | 00 | Home | Start position |
| 57 | 10 | s32 | Behavior |
| 57 | 14 | u32 | Offset of a path |
| 57 | 18 | s32 | Number of a moby of class 73, 40 or 38 |
| 57 | 4C | s32 | 2 if it exists only in one state of the level, else another value |
| 59 |  |  | The game has no code for this class, and does not use the data |
| 60 | 00 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 62 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 6 to 16 in the files |
| 62 | 04 | s32 | Timer, in 1/60 second |
| 62 | 08 | s32 | Number of steps |
| 62 | 0C | s32[2] | Time to the next step for each step, in 1/60 second |
| 62 | 2C | s32 | Number of the last frame of its animation |
| 64 |  |  | The game has no code for this class, and does not use the data |
| 65 |  |  | The class has code, but its code does not use the data |
| 69 | 00 | u32 | Offset of a path |
| 69 | 0C | s32 | Speed of what it throws |
| 72 | 00 | u32 | Offset of a path |
| 73 | 00 | Home | Start position |
| 73 | 18 | u32 | Offset of a path |
| 73 | 30 | s32 | Start value of the timer at 34, when its group starts |
| 73 | 44 | s32 | Number of a moby of class 57 |
| 73 | 4C | s32 | Start value of the timer at 50, when its group starts |
| 73 | 54 | u32 | Offset of a path |
| 73 | 5C | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 73 | 60 | s32 | Direction from it to the camera while it holds Spyro, added to its own angle |
| 73 | 64 | s32 | 2 if it exists only in one state of the level, else 1 |
| 73 | 74 | s32 | Distance from it to this camera |
| 74 | 00 | s32 | First number of the common sound. The layout is that of class 7. The game does not use it |
| 74 | 08 | s32 | Shortest time between two sounds, in 1/60 second |
| 74 | 0C | s32 | Longest time between two sounds, in 1/60 second |
| 74 | 14 | s32 | Number of a moby that carries the sound, or −1 if there is none |
| 74 | 1C | s32 | Sound |
| 77 | 1C | s32 | Lowest speed |
| 78 | 0C | u8[4] | Byte 3 is a timer, in 1/60 second |
| 78 | 10 | s32 | Attack distance |
| 78 | 14 | Home | Start position |
| 78 | 20 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 79 | 0C | s32[3] | Numbers of mobys that it watches. It acts when the state of one of them is not 0, or −1 if there is none |
| 79 | 18 | s32 | Number of mobys at 0C |
| 79 | 28 | s32 | Attack distance |
| 79 | 2C | s32 | Number of a moby of class 79, or −1 if there is none |
| 79 | 30 | s32 | 1 if it can shoot, else 0 |
| 79 | 34 | s32 | Timer, in 1/60 second |
| 80 | 0C | Home | Start position |
| 80 | 20 | s32 | Angle at rest |
| 80 | 24 | s32 | Behavior |
| 80 | 28 | u32 | Offset of a path |
| 80 | 30 | s32[2] | Numbers of mobys that it watches. It acts when their state is 50 |
| 80 | 38 | s32 | Number of mobys at 30 |
| 80 | 44 | s32 | Timer, in 1/60 second |
| 80 | 5C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 81 | 00 | u32 | Offset of a path |
| 81 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 83 |  |  | The class has code, but its code does not use the data |
| 89 | 0C | u32 | Offset of a path |
| 89 | 14 | s32 | Kind of the attack: 0 or 2 in the files |
| 89 | 18 | s32 | −1 or 53 in the files. The game does not use it |
| 90 | 00 | Home | Start position |
| 91 | 10 | s32 | Height between two parts |
| 91 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 91 | 18 | s32 | 1 if it runs from the start, else 0 |
| 92 | 00 | s32 | Number of lamps that must be on. Then the lightning starts after 10 to 20 seconds |
| 92 | 10 | s32 | Number of a [ground animation](42-ground-animation.md): 13 in the files |
| 94 | 00 | u32 | Offset of a path |
| 94 | 04 | u32 | Offset of a path |
| 94 | 08 | u32 | Offset of a path |
| 94 | 0C | u32 | Offset of a path |
| 94 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 94 | 28 | s32[3] | Numbers of mobys (class 90) |
| 94 | 38 | u32 | Offset of the list of areas where it can walk |
| 94 | 3C | u32 | Offset of a fence |
| 94 | 40 | u32 | Offset of a fence |
| 94 | 44 | u32 | Offset of a fence |
| 94 | 48 | u32 | Offset of a fence |
| 94 | 4C | u32 | Offset of a fence |
| 94 | 50 | u32 | Offset of a fence |
| 94 | 54 | u32 | Offset of a path |
| 94 | 58 | u32 | Offset of a path |
| 94 | 5C | s32 | Number of a moby of class 198 |
| 95 | 00 | s32 | Number of its color and animation |
| 95 | 04 | u32 | Offset of a path |
| 95 | 08 | s32 | Number of a moby of class 95, or −1 if there is none |
| 95 | 10 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 95 | 14 | Home | Start position |
| 96 | 00 | s32 | 1 if only one kind of attack hurts it, else 0 |
| 96 | 04 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 96 | 0C | Home | Start position |
| 96 | 30 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 97 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 14 |
| 97 | 18 | u32 | Offset of a path |
| 97 | 1C | u32 | Offset of a path, or 0 if there is none |
| 97 | 28 | s32 | Number of a moby of class 79 or 97, or −1 if there is none |
| 97 | 2C | s32 | Number of a moby of class 97, or −1 if there is none |
| 97 | 40 | s32 | Number of a moby of class 153 or 147, or −1 if there is none |
| 97 | 48 | Box | Space that the code compares with the position of Spyro or of a moby |
| 97 | 60 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 97 | 78 | s32 | Group that must be gone first, or −1 if there is none |
| 97 | 7C | u32 | Offset of a shared counter |
| 97 | 84 | s32 | Kind of its work. See [Values](#values) |
| 98 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 98 | 30 | u32 | Offset of a path |
| 98 | 34 | u32 | Offset of a path |
| 98 | 3C | s32 | Number of a [ground animation](42-ground-animation.md): −1, 0 in the files |
| 98 | 40 | s32 | Number of a moby of class 102, or −1 if there is none |
| 98 | 48 | u32 | Offset of a path |
| 98 | 4C | u32 | Offset of a path |
| 100 | 04 | s32 | Timer, in 1/60 second |
| 100 | 08 | u32 | Offset of a shared word. The hat writes 1 |
| 102 | 00 | u32 | Offset of a path |
| 102 | 04 | u32 | Offset of a path |
| 102 | 50 | u32 | Offset of its sounds, 8 bytes each |
| 102 | 54 | u32 | Offset of its animations, 6 bytes each |
| 103 | 0C | s32 | Number of a moby of class 89 |
| 105 | 00 | s32 | Number of a moby of class 106 that it carries, or −1 if there is none |
| 113 | 10 | u16 | Flags of the state |
| 113 | 12 | u16 | Number of the orb: the bit in the orbs of the level |
| 114 | 00 | s32 | Place in its movement up and down, 256 is one turn |
| 114 | 0C | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 115 |  |  | The class has code, but its code does not use the data |
| 117 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 118 | 00 | u32 | Offset of a path |
| 118 | 14 | s32 | Point of path 18 to which it goes |
| 118 | 18 | u32 | Offset of a path |
| 119 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 119 | 28 | s32 | Number of a [ground animation](42-ground-animation.md): −1 to 6 in the files |
| 119 | 2C | u32 | Offset of a path, or 0 if there is none |
| 119 | 30 | Home | Start position |
| 119 | 3C | s32 | Timer, in 1/60 second |
| 119 | 40 | s32 | −1 in the files. The game does not use it |
| 119 | 44 | s32 | Number of a moby of class 1034, or −1 if there is none |
| 119 | 48 | s32 | Number of its price |
| 119 | 4C | s16[2] | Portal that opens at the end, and its new `range`, or −1 if there is none |
| 121 | 00 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 122 | 00 | Wander | How the moby walks around its home |
| 122 | 14 | s32 | Timer, in 1/60 second |
| 123 | 00 | s32 | Number of the button: its bit |
| 123 | 04 | u32 | Offset of a path |
| 123 | 0C | s32 | Number of a moby of class 77 |
| 123 | 10 | s32 | Number of a moby of class 65 |
| 124 | 00 | u32 | Offset of a path |
| 125 | 08 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 127 | 00 | Wander | How the moby walks around its home |
| 127 | 14 | s32 | Timer, in 1/60 second |
| 127 | 24 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 128 | 00 | s32 | Number of a moby of class 203, 206 or 202 |
| 128 | 04 | Home | Start position |
| 128 | 14 | u32 | Offset of a shared counter. The moby takes its number from the counter, and number × 15 is the start value of the timer at 10 |
| 133 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 133 | 20 | s32 | Number of times that the rest animation still runs |
| 133 | 24 | u32 | Offset of a path, or 0 if there is none |
| 134 | 04 | Home | Start position |
| 134 | 24 | s32 | Number of a moby of class 141, or −1 if there is none |
| 134 | 30 | u32 | Offset of a path, or 0 if there is none |
| 134 | 44 | s32 | Number of a moby of class 137, or −1 if there is none |
| 134 | 48 | s32 | −1 in the files. The game does not use it |
| 136 | 00 | Wander | How the moby walks around its home |
| 136 | 14 | s32 | Timer, in 1/60 second |
| 136 | 24 | s32 | Number of a moby of class 138, or −1 if there is none |
| 136 | 28 | s32 | Angle at rest |
| 137 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 137 | 38 | u32 | Offset of a path |
| 137 | 3C | s32[7] | Numbers of mobys (class 134), the Earthshapers, one after the other |
| 137 | 5C | u32 | Offset of a path |
| 137 | 64 | s32 | Number of the present moby of list 3C. The value −1 means before the first moby |
| 137 | 74 | s32 | Number of a moby of class 276 |
| 138 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 138 | 20 | u32 | Offset of the number of satyrs that are free |
| 138 | 24 | u32 | Offset of a path |
| 138 | 30 | s32 | Number of the camera path |
| 138 | 34 | s32[6] | Numbers of mobys (class 443). The game does not use them |
| 139 | 00 | s32 | Number of a moby of class 92 |
| 139 | 04 | u32 | Offset of a path |
| 139 | 0C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 139 | 10 | s32 | Number of a moby of class 49 |
| 140 | 10 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 141 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 141 | 24 | u32 | Offset of a path |
| 141 | 28 | s32 | Number of a moby of class 137 |
| 141 | 2C | u32 | Offset of a path |
| 141 | 38 | u32 | Offset of a path |
| 141 | 3C | u32 | Offset of a path |
| 142 |  |  | The game has no code for this class, and does not use the data |
| 143 | 00 | s32 | 1 if Spyro has had no hit in this fight, else 0 |
| 143 | 04 | s32[7] | Numbers of mobys (class 445) between which it goes |
| 143 | 20 | s32 | Number of the present place |
| 143 | 24 | u32 | Offset of a path |
| 143 | 40 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 143 | 60 | u32 | Offset of a path |
| 143 | 64 | u32 | Offset of a path |
| 143 | 68 | u32 | Offset of a path |
| 143 | 6C | u32 | Offset of a path |
| 143 | 70 | u32 | Offset of a path |
| 143 | 74 | u32 | Offset of a path |
| 143 | 78 | u32 | Offset of a path |
| 143 | 7C | u32 | Offset of a path |
| 143 | 80 | u32 | Offset of a path |
| 143 | 84 | u32 | Offset of a path |
| 143 | 88 | u32 | Offset of a path |
| 143 | 8C | u32 | Offset of a path |
| 143 | 90 | u32 | Offset of a path |
| 143 | 94 | u32 | Offset of a path |
| 143 | 98 | u32 | Offset of a path |
| 143 | 9C | u32 | Offset of a path |
| 143 | A0 | u32 | Offset of a path |
| 143 | A4 | u32 | Offset of a path |
| 143 | A8 | u32 | Offset of a path |
| 143 | AC | u32 | Offset of a path |
| 143 | B0 | u32 | Offset of a path |
| 143 | B4 | u32 | Offset of a path |
| 143 | B8 | u32 | Offset of a path |
| 143 | BC | u32 | Offset of a path |
| 143 | C0 | u32 | Offset of a path |
| 143 | C8 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 143 | D0 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 145 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 147 | 00 | u32 | Offset of a path |
| 147 | 04 | s32[4] | Numbers of [ground animations](42-ground-animation.md). The first ones start together when the ball is at the end of its path |
| 147 | 14 | s32 | Number of the animations that it uses |
| 147 | 18 | s32 | 137 in the files. The game does not use it |
| 147 | 20 | s32 | Number of a moby of class 142 |
| 147 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 147 | 28 | s32 | Number of a moby of class 443 |
| 147 | 2C | s32 | Number of a moby of class 198 |
| 153 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 5 in the files |
| 155 | 00 | Wander | How the moby walks around its home |
| 155 | 14 | s32 | Timer, in 1/60 second |
| 155 | 24 | s32 | Behavior |
| 155 | 2C | u32 | Offset of a path, or 0 if there is none |
| 155 | 30 | s32 | Number of a moby of class 321, or −1 if there is none |
| 155 | 34 | u32 | Offset of a path, or 0 if there is none |
| 155 | 38 | s32 | Attack distance |
| 155 | 3C | s32 | Timer, in 1/60 second |
| 155 | 40 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 156 | 00 | s32 | Angle on the circle |
| 156 | 04 | u32 | Offset of a path |
| 156 | 08 | u32 | Offset of the angle of the circle that a group shares |
| 156 | 0C | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 156 | 1C | s16[2] | The second value is the distance that it moves in each step of an attack |
| 156 | 20 | s32 | Radius of the circle |
| 160 | 04 | s32 | Number of a moby of class 329 |
| 160 | 08 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 161 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 161 | 28 | Wander | How the moby walks around its home |
| 161 | 3C | s32 | Number of a moby of class 321, or −1 if there is none |
| 161 | 40 | s32 | Number of a moby of class 172, or −1 if there is none |
| 161 | 44 | u32 | Offset of a path, or 0 if there is none |
| 161 | 48 | u32 | Offset of a path, or 0 if there is none |
| 161 | 60 | s32 | Number of a moby of class 351, 353 or 352, or −1 if there is none |
| 161 | 68 | s32 | Number of a moby of class 164, or −1 if there is none |
| 161 | 6C | s32 | Number, 0 to 6. The game does not use it |
| 163 | 00 | u32 | Offset of a path |
| 163 | 04 | s32 | Timer, in 1/60 second |
| 163 | 14 | Box | Space that the code compares with the position of Spyro or of a moby |
| 163 | 2C | s32 | Number of a moby of class 321, or −1 if there is none |
| 163 | 40 | s32[3] | Numbers of mobys, other targets. It changes between them, or −1 if there is none |
| 163 | 4C | s32 | Number of mobys at 40 |
| 163 | 50 | s32 | Timer, in 1/60 second |
| 163 | 54 | s32 | Attack distance |
| 164 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 164 | 28 | s32 | Number of a moby of class 337 |
| 164 | 2C | u32 | Offset of a path |
| 164 | 30 | u32 | Offset of a path |
| 165 | 00 | s32 | Pointer that the game sets: with the substate 99 it takes the `hits` of this moby |
| 165 | 04 | s32 | The class does not use it |
| 166 | 00 | Wander | How the moby walks around its home |
| 166 | 14 | s32 | Timer, in 1/60 second |
| 167 | 00 | s32 | Number of a moby of class 379 |
| 167 | 08 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 168 | 00 | Wander | How the moby walks around its home |
| 168 | 14 | s32 | Timer, in 1/60 second |
| 168 | 24 | s32 | Number of a moby of class 321 or 334 |
| 172 | 00 | Wander | How the moby walks around its home |
| 172 | 14 | s32 | Number of a moby (class 161) |
| 172 | 18 | s32 | Number of a moby (class 334) |
| 172 | 1C | s32 | Timer |
| 172 | 20 | s32[30] | Numbers of mobys that are the pieces of the doors (class 338), or −1 if there is none. The game does not use them |
| 174 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 174 | 30 | s32 | −1 in the files. The game does not use it |
| 175 | 0C | u32 | Offset of a path |
| 175 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 175 | 18 | s32 | Number of a moby of class 176, or −1 if there is none |
| 175 | 1C | s32 | Timer, in 1/60 second |
| 175 | 20 | s32 | 1 if it waits for moby 18, else 0 |
| 176 | 14 | u32 | Offset of a path, or 0 if there is none |
| 177 | 10 | u32 | Offset of a path |
| 177 | 14 | Home | Start position |
| 178 | 00 | s16[2] | 1 if it has started, else 0; its number, 1 to 3 |
| 178 | 04 | u32 | Offset of a path |
| 178 | 0C | s32 | Number of a moby (class 182). The game does not use it |
| 178 | 10 | s32[4] | Numbers of mobys (class 188), the plates that it steps on |
| 178 | 24 | s32 | Timer, in 1/60 second |
| 178 | 2C | Wander | How the moby walks around its home |
| 178 | 40 | u8[4] | Its color |
| 178 | 44 | Box | Space that the code compares with the position of Spyro or of a moby |
| 179 | 0C | s32 | Timer, in 1/60 second |
| 179 | 10 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 179 | 18 | Wander | How the moby walks around its home |
| 179 | 2C | s32 | Number of a moby of class 186 |
| 181 | 04 | u32 | Offset of a path |
| 181 | 08 | u32 | Offset of a path |
| 181 | 0C | u32 | Offset of the list of areas where it can walk |
| 181 | 10 | u32 | Offset of a fence, or 0 if there is none |
| 181 | 20 | s32 | Number of the areas |
| 181 | 2C | Home | Start position |
| 181 | 3C | s32 | Timer, in 1/60 second |
| 181 | 40 | s32 | 0 or 1 in the files. The game does not use it |
| 182 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 182 | 28 | u32 | Offset of a path |
| 182 | 2C | s32 | Number of a moby of class 462, or −1 if there is none |
| 183 | 00 | Wander | How the moby walks around its home |
| 183 | 14 | s32 | Timer, in 1/60 second |
| 183 | 28 | s32 | 1 if it is of the big kind, else 0. The big kind is not hurt by a charge and does not run from Spyro |
| 185 |  |  | The game has no code for this class, and does not use the data |
| 186 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 187 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 187 | 30 | s32 | Number of a moby of class 293 |
| 187 | 34 | u32 | Offset of a path |
| 187 | 38 | u32 | Offset of a path |
| 187 | 3C | u32 | Offset of its throws: s16[2] for each one, the point of path 34 and the time in 1/60 second |
| 187 | 40 | u8[2] | Number of throws of round 1 and 2 |
| 187 | 4C | Box | Space that the code compares with the position of Spyro or of a moby |
| 187 | 64 | Box | Space that the code compares with the position of Spyro or of a moby |
| 187 | 7C | u32 | Offset of a path |
| 187 | 84 | u32 | Offset of a path |
| 187 | 88 | u32 | Offset of a path |
| 187 | 8C | u32 | Offset of a fence |
| 187 | 90 | u32 | Offset of a path |
| 187 | 98 | Box | Space that the code compares with the position of Spyro or of a moby |
| 188 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 0, 1, 2, 3 in the files |
| 188 | 04 | s32[3] | Numbers of mobys, they hold the plate down, or −1 if there is none |
| 188 | 10 | s32 | Number of mobys at 04 |
| 188 | 18 | s32 | State |
| 188 | 1C | u32 | Offset of a path, or 0 if there is none |
| 188 | 20 | s32 | 0 if it goes up again, else 1 |
| 189 | 00 | Home | Start position |
| 189 | 0C | s32 | Number of a moby of class 189, or −1 if there is none |
| 189 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 190 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 190 | 24 | s32 | Number of a moby of class 270 or 493, or −1 if there is none |
| 190 | 2C | s32 | Number of times that the rest animation still runs |
| 190 | 30 | s32 | Number of a moby of class 192, or −1 if there is none |
| 190 | 40 | s32 | Number of the camera path |
| 190 | 44 | s32 | Number of a [ground animation](42-ground-animation.md): −1, 8 in the files |
| 190 | 48 | s32 | 1 if it starts its story by itself, else 0 |
| 190 | 4C | s32 | Number of a moby of class 443, or −1 if there is none |
| 191 | 04 | s32 | Timer, in 1/60 second |
| 191 | 14 | u32 | Offset of a path, or 0 if there is none |
| 191 | 18 | s32 | Number of a moby of class 259, or −1 if there is none |
| 191 | 1C | s32 | When Spyro is closer than this, but not closer than 4097, it runs along path 14 |
| 192 | 0C | u32 | Offset of the shared radius of the circle |
| 192 | 14 | s32 | Number of a moby of class 192, or −1 if there is none |
| 192 | 18 | s32[5] | Numbers of mobys (class 191), its targets. If the value is −1, the list ends |
| 192 | 34 | u32 | Offset of a path, or 0 if there is none |
| 192 | 38 | u32 | Offset of a path, or 0 if there is none |
| 192 | 3C | s32 | Path that it flies now |
| 192 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 195 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 195 | 30 | u32 | Offset of a path |
| 196 | 00 | Wander | How the moby walks around its home |
| 196 | 24 | s32 | Number of the calf |
| 196 | 28 | u32 | Offset of a path |
| 196 | 2C | s32 | 1 if it still has to be counted, else 0 |
| 196 | 34 | Box | Space that the code compares with the position of Spyro or of a moby |
| 196 | 4C | u32 | Offset of a path |
| 196 | 50 | s32 | Number of its present place, or −1 if there is none |
| 197 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 197 | 2C | s32 | Number of times that the rest animation still runs |
| 197 | 34 | s32 | 1 if the game sets byte 02 (the present text) back to 0 at the start, but not if it is 4, else 0 |
| 198 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 198 | 34 | s32 | Number of a moby of class 464, 94 or 142 |
| 198 | 3C | u32 | Offset of places: camera, target and Spyro |
| 199 | 00 | s32 | 0 if it turns to Spyro, else 1 or 2 |
| 199 | 08 | s32 | 0 or 372 in the files. The game does not use it |
| 199 | 0C | s32 | Number of a moby of class 493 or 301, or −1 if there is none |
| 201 | 10 | s32 | 1 if it stays on moving ground, else 0 |
| 201 | 18 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 202 | 10 | s32 | 1 if it stays on moving ground, else 0 |
| 202 | 18 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 203 | 10 | s32 | 1 if it stays on moving ground, else 0 |
| 203 | 18 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 204 | 00 | s32 | Number of a moby of class 203 |
| 204 | 04 | u32 | Offset of a path |
| 204 | 1C | s32 | 1 if it flies along path 04, else 0 |
| 204 | 20 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 205 |  |  | The class has code, but its code does not use the data |
| 206 | 00 | u32 | Offset of a path |
| 207 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 207 | 1C | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 209 | 00 | s32 | Number of a moby. The bottle moves if there is no moby or if the state of the moby is not 0, or −1 if there is none |
| 254 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 254 | 24 | s32 | Number of a moby of class 267 |
| 258 | 04 | u32 | Offset of a path |
| 259 | 00 | Wander | How the moby walks around its home |
| 259 | 14 | s32 | Timer, in 1/60 second |
| 259 | 24 | u32 | Offset of a path, or 0 if there is none |
| 259 | 2C | s32 | Number of a moby of class 191, or −1 if there is none |
| 263 | 00 | Wander | How the moby walks around its home |
| 263 | 1C | u32 | Offset of a path |
| 264 | 00 | u32 | Offset of a path |
| 264 | 04 | s32 | Flags of the cart. The flags 0x100 and 0x200 tell that its way is open |
| 264 | 14 | u32 | Offset of a path |
| 264 | 18 | s32 | Speed when Spyro is nearer than 4000. From 190 it runs, below it walks |
| 264 | 1C | s32 | Speed at which it goes to a point of its path |
| 265 | 00 | Wander | How the moby walks around its home |
| 265 | 20 | u32 | Offset of a path |
| 265 | 3C | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 267 | 08 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 268 | 00 | u32 | Offset of the path of the cart |
| 268 | 04 | s32 | Point of path 00 that it changes |
| 268 | 08 | s32 | Value for this point. The switch adds 0x100 |
| 269 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 269 | 30 | s32[4] | Numbers of mobys (class 378), the robots that Spyro must defeat |
| 269 | 40 | s32 | Number of a moby of class 460, or −1 if there is none |
| 269 | 44 | s32 | Number of a moby of class 1024, or −1 if there is none |
| 269 | 48 | s32 | Number of a moby of class 1024, or −1 if there is none |
| 269 | 4C | s32 | Number of a moby of class 641, or −1 if there is none |
| 269 | 50 | u32 | Offset of a path, or 0 if there is none |
| 270 | 10 | s32 | Number of a moby of class 190, or −1 if there is none |
| 270 | 14 | s32 | Angle of the barrel, 0 to 120 |
| 270 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 271 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 54 |
| 271 | 5C | s32 | Number of a moby of class 1027, 282 or 279, or −1 if there is none |
| 271 | 60 | s32 | Number of a moby of class 279, or −1 if there is none |
| 271 | 64 | s32 | Number of a moby of class 275, or −1 if there is none |
| 271 | 70 | u32 | Offset of a path, or 0 if there is none |
| 271 | 74 | Box | Space that the code compares with the position of Spyro or of a moby |
| 271 | 8C | s32 | Number of a moby of class 1024, or −1 if there is none |
| 272 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 14 |
| 272 | 18 | u8[4] | Byte 0 is 1 if she has not started. Byte 2 is 1 if she waits at this place to talk to Spyro. The game sets it to 0 when she has talked |
| 272 | 1C | u8 | Angle of Spyro when he comes back at this place. The value 0 means the angle of Zoe + 128 |
| 273 | 00 | s32 | Number of a moby of class 273, or −1 if there is none |
| 273 | 10 | s32 | Timer, in 1/60 second |
| 273 | 14 | s32 | Attack distance |
| 273 | 18 | Home | Start position |
| 273 | 24 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 275 | 00 | u32 | Offset of a path |
| 275 | 04 | s32 | Number of a moby of class 279 |
| 275 | 2C | Home | Start position |
| 276 | 00 | s32 | First number of the common sound. The layout is that of class 7. The game does not use it |
| 276 | 08 | s32 | Shortest time between two sounds, in 1/60 second |
| 276 | 0C | s32 | Longest time between two sounds, in 1/60 second |
| 276 | 14 | s32 | Number of a moby that carries the sound, or −1 if there is none |
| 276 | 1C | s32 | Sound |
| 278 | 0C | u32 | Offset of zeros. The game does not use it |
| 279 | 00 | u32 | Offset of a path |
| 279 | 04 | s32 | Number of a moby of class 275 |
| 279 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 279 | 34 | s32 | Number of the points that it uses, 4 or 7 |
| 279 | 38 | Home | Start position |
| 279 | 44 | s8 | Number of the first sound that it plays, or −1 if there is none. The game sets it |
| 279 | 48 | s8 | Number of the second sound |
| 280 | 10 | s32 | Attack distance |
| 280 | 14 | Home | Start position |
| 280 | 20 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 280 | 34 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 281 | 00 | Wander | How the moby walks around its home |
| 281 | 14 | s32 | Timer, in 1/60 second |
| 282 | 04 | Box | Space that the code compares with the position of Spyro or of a moby |
| 282 | 20 | u32 | Offset of a path |
| 282 | 24 | s32 | Number of a moby of class 33 |
| 282 | 28 | s32 | Number of a moby of class 33 |
| 282 | 2C | s32 | Number of a moby of class 271 |
| 283 | 00 | s32 | First number of the common sound. The layout is that of class 7. The game does not use it |
| 283 | 08 | s32 | Shortest time between two sounds, in 1/60 second |
| 283 | 0C | s32 | Longest time between two sounds, in 1/60 second |
| 283 | 14 | s32 | Number of a moby that carries the sound, or −1 if there is none |
| 283 | 1C | s32 | Sound |
| 284 | 00 | s32 | Number of a moby of class 285 or 294 |
| 284 | 04 | s32 | Number of a moby. It is −1 in the files: there is none |
| 284 | 08 | s32 | Kind of the work |
| 284 | 10 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 4 in the files |
| 284 | 14 | u32 | Offset of a path, or 0 if there is none |
| 284 | 18 | u32 | Offset of a path |
| 284 | 1C | u32 | Offset of a path |
| 284 | 20 | u32 | Offset of a path |
| 284 | 24 | Home | Start position |
| 284 | 3C | s32 | Number of a moby of class 421 |
| 285 | 00 | s32 | Number of a moby of class 284 |
| 285 | 04 | s32 | Kind |
| 285 | 0C | u32 | Offset of a path |
| 286 | 00 | Wander | How the moby walks around its home |
| 286 | 14 | s32 | Timer, in 1/60 second |
| 289 | 00 | s32 | Number of a moby of class 416 |
| 289 | 04 | s32 | Number of a moby of class 290 |
| 289 | 14 | u32 | Offset of a path |
| 289 | 1C | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 290 | 0C | Home | Start position |
| 290 | 20 | s32 | Number of a moby of class 562 |
| 292 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 292 | 34 | s32 | Number of a moby of class 1028 or 485, or −1 if there is none |
| 292 | 38 | s32 | Number of a moby of class 489, or −1 if there is none |
| 292 | 3C | u32 | Offset of a path, or 0 if there is none |
| 292 | 40 | u32 | Offset of a path, or 0 if there is none |
| 292 | 44 | s32 | Number of a moby of class 292, or −1 if there is none |
| 292 | 48 | s32 | Number of a moby of class 547, or −1 if there is none |
| 292 | 4C | s32 | Number of a moby of class 1048, or −1 if there is none |
| 293 | 00 | u32 | Offset of a path |
| 293 | 14 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 294 | 00 | s32 | Number of a moby of class 284 |
| 296 | 0C | s32 | Timer, in 1/60 second |
| 298 | 00 | s32 | Box in which the particles start |
| 298 | 18 | s32 | Chance of a particle in each step, of 1024 |
| 300 | 00 | Home | Start position |
| 300 | 14 | u32 | Offset of a path |
| 301 | 00 | s32 | 1 in the files. The game does not use it |
| 301 | 04 | s32[4] | Numbers of mobys, the planks that fall down, or −1 if there is none |
| 302 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 7 in the files |
| 304 | 00 | s32 | Number of a moby of class 21 |
| 304 | 04 | s32 | Number of a moby of class 377 |
| 304 | 0C | u32 | Offset of a path |
| 312 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 312 | 24 | s32 | Number of a moby of class 190 |
| 312 | 28 | u32 | Offset of a path |
| 312 | 3C | s32 | 1 if she starts at the end of the path, else 0 |
| 315 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 315 | 24 | u32 | Offset of a path, or 0 if there is none |
| 315 | 28 | s32 | The goal is reached when the moby is closer than this to the first point of path 24 |
| 315 | 34 | Home | Start position |
| 315 | 40 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 315 | 44 | s32 | Number of a moby of class 460 or 1025, or −1 if there is none |
| 317 | 00 | Wander | How the moby walks around its home |
| 317 | 14 | s32 | Timer, in 1/60 second |
| 318 | 04 | u32 | Offset of a path |
| 321 | 00 | u8[5] | Number of the ground animation that starts, or 255 if there is none |
| 321 | 05 | u8[5] | Number of the water that moves, or 255 if there is none |
| 321 | 0C | s16[5] | Change of the height of each water |
| 321 | 18 | u8[5] | Number of the sky part that changes, or 255 if there is none |
| 321 | 20 | u32 | Offset of a path |
| 321 | 24 | s32 | Number of the ground animation of the button |
| 321 | 2C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 321 | 30 | u32 | Offset of a path |
| 321 | 34 | s32[5] | Numbers of mobys, they must be on first, or −1 if there is none |
| 322 | 00 | s32 | 1 if it is a ring of the flight with Hunter, else 0 |
| 322 | 04 | s32 | Number of a moby of class 358, or −1 if there is none |
| 322 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 323 | 00 | u32 | Offset of the places on the model where its pieces start: s32[3] for each one, from the position of the moby |
| 324 | 00 | u32 | Offset of a path |
| 324 | 14 | s16[2] | 1 if the game must set the values for the start, else 0; −1 |
| 324 | 2C | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 325 | 00 | u8[2] | Numbers of two animations of the ground. The game does not use them |
| 325 | 02 | s16 | Timer, in 1/60 second |
| 328 | 04 | Home | Start position |
| 329 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 329 | 28 | s32 | Number of a [ground animation](42-ground-animation.md): −1 in the files |
| 329 | 30 | u32 | Offset of a path |
| 329 | 34 | s32 | Number of a moby of class 160 |
| 329 | 38 | u32 | Offset of a path |
| 329 | 3C | s32 | Number of a moby of class 321 |
| 329 | 40 | u32 | Offset of a path |
| 330 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 34 |
| 330 | 3C | u32 | Offset of a path |
| 330 | 44 | Home | Start position |
| 331 | 00 | u32 | Offset of a path |
| 331 | 04 | u32 | Offset of the places: point and bit |
| 331 | 24 | u32 | Offset of the bits of the places in use |
| 332 | 0C | s32 | Number of a moby of class 525, or −1 if there is none |
| 332 | 24 | s32 | Number of a moby of class 263, or −1 if there is none |
| 333 | 10 | s32 | Timer, in 1/60 second |
| 333 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 334 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 334 | 4C | u32 | Offset of a path |
| 334 | 50 | u32 | Offset of a path |
| 334 | 54 | s32 | Number of a moby of class 172 |
| 334 | 58 | u32 | Offset of a path |
| 335 | 00 | s32 | Number of a moby of class 455 |
| 336 |  |  | The game has no code for this class, and does not use the data |
| 337 | 00 | Wander | How the moby walks around its home. The same data as class 172. The game does not use it |
| 337 | 14 | s32 | Number of a moby (class 161) |
| 337 | 18 | s32 | Number of a moby (class 334) |
| 337 | 1C | s32 | Timer |
| 337 | 20 | s32[30] | Numbers of mobys that are the pieces of the doors (class 338), or −1 if there is none. The game does not use them |
| 338 | 00 | s32 | Plane of the arch: s32[3] normal, 1024 = 1 |
| 338 | 0C | s32 | Distance of the plane. (normal × position) / 1024 + distance = 0 |
| 341 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 342 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 343 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 344 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 345 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 346 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 347 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 348 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 349 | 00 | s32 | Plane of the ring: s32[3] normal, 1024 = 1 |
| 349 | 0C | s32 | Distance of the plane |
| 350 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 350 | 28 | Wander | How the moby walks around its home. The same data as a moby of class 161; its code does not use it |
| 350 | 3C | s32 | Number of a moby (class 321) |
| 350 | 40 | s32 | Number of a moby (class 172) |
| 350 | 44 | u32 | Offset of a path |
| 350 | 48 | u32 | Offset of a path |
| 350 | 60 | s32 | Number of a moby (class 351, 353, 352) |
| 350 | 68 | s32 | Number of a moby (class 164) |
| 351 | 00 | Wander | How the moby walks around its home. The same data as class 172. The game does not use it |
| 351 | 14 | s32 | Number of a moby (class 161) |
| 351 | 18 | s32 | Number of a moby (class 334) |
| 351 | 1C | s32 | Timer |
| 351 | 20 | s32[30] | Numbers of mobys that are the pieces of the doors (class 338), or −1 if there is none. The game does not use them |
| 352 | 00 | Wander | How the moby walks around its home. The same data as class 172. The game does not use it |
| 352 | 14 | s32 | Number of a moby (class 161) |
| 352 | 18 | s32 | Number of a moby (class 334) |
| 352 | 1C | s32 | Timer |
| 352 | 20 | s32[30] | Numbers of mobys that are the pieces of the doors (class 338), or −1 if there is none. The game does not use them |
| 353 | 00 | Wander | How the moby walks around its home. The same data as class 172. The game does not use it |
| 353 | 14 | s32 | Number of a moby (class 161) |
| 353 | 18 | s32 | Number of a moby (class 334) |
| 353 | 1C | s32 | Timer |
| 353 | 20 | s32[30] | Numbers of mobys that are the pieces of the doors (class 338), or −1 if there is none. The game does not use them |
| 356 | 00 | u32 | Offset of a path |
| 356 | 14 | s16[2] | 1 if the game must set the values for the start, else 0; −1 |
| 356 | 24 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 357 | 10 | u32 | Offset of the time that all fans share, in 1/60 second |
| 357 | 14 | s32 | Delay of its jump, in 1/60 second |
| 357 | 18 | s32 | 1 if it starts the wave, else 0 or −1 |
| 358 | 00 | u32 | Offset of a path |
| 360 | 10 | u32 | Offset of the time that all fans share, in 1/60 second |
| 360 | 14 | s32 | Delay of its jump, in 1/60 second |
| 360 | 18 | s32 | 1 if it starts the wave, else 0 or −1 |
| 361 | 00 | Home | Start position |
| 361 | 0C | u32 | Offset of a path, or 0 if there is none |
| 361 | 20 | s32[2] | Numbers of mobys (class 379), the bonfires that it goes to, or −1 if there is none |
| 361 | 28 | u32 | Offset of the list of areas where it can swim |
| 361 | 30 | s32 | Number of a moby of class 362, or −1 if there is none |
| 361 | 34 | s32 | 0 or 1 in the files. The game does not use it |
| 362 | 00 | Home | Start position |
| 362 | 20 | s32[2] | Numbers of mobys (class 379), the bonfires that it goes to, or −1 if there is none |
| 362 | 28 | u32 | Offset of the list of areas where it can swim |
| 362 | 30 | s32 | Number of a moby of class 361 or 368, or −1 if there is none |
| 362 | 34 | s32 | 1 if it stays on the water, else 0 |
| 364 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 364 | 2C | u32 | Offset of a path |
| 365 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 34 |
| 365 | 38 | s32 | Number of a moby of class 113 or 1024, or −1 if there is none |
| 365 | 3C | s32 | Number of a [ground animation](42-ground-animation.md): −1 to 8 in the files |
| 365 | 40 | s32 | Number of a moby of class 1034, or −1 if there is none |
| 365 | 44 | u32 | Offset of the places that he can show, 28 bytes each: s32 number of the level, that Spyro has not visited yet, s32[3] place of the camera, s32 its angle, s32[2] numbers of prices: the first must be paid, the second not, or −1 if there is none |
| 365 | 48 | u32 | Offset of the places of the camera |
| 365 | 4C | s16[2] | Portal that opens at the end, and its new `range`, or −1 if there is none |
| 365 | 54 | s32 | −1 or 138 in the files. The game does not use it |
| 366 | 00 | s32 | Number of a moby of class 370 |
| 366 | 08 | s32 | Number of a moby of class 371 |
| 367 | 00 | s32 | Kind, 0 to 2 |
| 367 | 04 | u32 | Offset of a path, or 0 if there is none |
| 367 | 2C | s32 | 1 if it still has to be counted, else 0 |
| 368 | 00 | Wander | How the moby walks around its home |
| 368 | 14 | s32 | Timer, in 1/60 second |
| 369 | 00 | s32 | Number of a moby of class 370 |
| 369 | 08 | s32 | Number of a moby of class 371 |
| 370 | 00 | u32 | Offset of the path of the cart |
| 370 | 04 | s32 | Point of path 00 at which it starts |
| 370 | 08 | u32 | Offset of the second path of the cart, or 0 if there is none |
| 370 | 0C | s32 | Point of path 08 at which it starts |
| 370 | 10 | s32 | Number of a moby, the cart |
| 370 | 14 | s32 | Kind |
| 371 | 04 | u32 | Offset of a path |
| 371 | 08 | u32 | Offset of a path |
| 371 | 0C | u32 | Offset of a path |
| 371 | 10 | u32 | Offset of a path |
| 371 | 14 | u32 | Offset of a path |
| 371 | 18 | u32 | Offset of a path |
| 371 | 1C | u32 | Offset of a path |
| 371 | 54 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 371 | 58 | Box | Space that the code compares with the position of Spyro or of a moby |
| 371 | 70 | Home | Start position |
| 371 | 80 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 372 | 00 | s32 | Number of a moby of class 602 |
| 373 | 00 | Home | Start position |
| 373 | 20 | u32 | Offset of a path |
| 373 | 30 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 374 | 00 | s32 | Number of a moby of class 167 |
| 374 | 04 | u32 | Offset of a path |
| 374 | 1C | s32 | Number of a moby of class 374 |
| 376 |  |  | The game has no code for this class, and does not use the data |
| 377 | 00 | s32 | Number of a moby of class 21 |
| 377 | 04 | u32 | Offset of a path |
| 378 | 00 | s32[3] | Numbers of mobys, where it goes one after the other |
| 378 | 10 | s32[3] | Numbers of mobys, a second group, or −1 if there is none |
| 378 | 1C | s32 | −1 in the files. The game does not use it |
| 378 | 20 | s32[2] | Speed for each group |
| 378 | 28 | s32[2] | For each group: distance to Spyro at which it goes on |
| 378 | 34 | s32 | Timer, in 1/60 second |
| 378 | 3C | u32 | Offset of a path |
| 378 | 40 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 379 | 08 | s32 | 1 if it stays on the ground, else 0 |
| 379 | 0C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 379 | 10 | s32 | Number of a [ground animation](42-ground-animation.md): −1 to 4 in the files |
| 379 | 14 | s32 | 0 or 1 in the files. The game does not use it |
| 381 | 00 | s32 | Number of a moby of class 1024 |
| 381 | 04 | s32 | Number of a moby of class 379 |
| 381 | 0C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 382 | 04 | s32 | Number of a moby of class 50, or −1 if there is none |
| 382 | 08 | s32 | Number of a moby of class 427 |
| 382 | 0C | u32 | Offset of a path |
| 382 | 10 | s32 | 1 if the player can only skip the camera if Spyro has visited the level before, else 0 |
| 384 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 384 | 20 | s32 | Number of times that the rest animation still runs |
| 384 | 24 | s32 | Number of a moby of class 371, or −1 if there is none |
| 392 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 38 |
| 392 | 40 | u32 | Offset of the list of the seeds of both rounds: s16[2] for each one, the point of path 4C and the time to the next one in 1/60 second |
| 392 | 44 | u8[2] | Number of the seeds in the first and in the second round |
| 392 | 4C | u32 | Offset of a path |
| 392 | 60 | s32 | Number of a moby of class 463, or −1 if there is none |
| 393 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 393 | 38 | s32 | Number of a moby of class 525 |
| 393 | 5C | u32 | Offset of a path |
| 393 | 60 | u32 | Offset of a path |
| 393 | 64 | u32 | Offset of a path |
| 393 | 68 | u32 | Offset of a path |
| 393 | 6C | u32 | Offset of a path |
| 393 | 70 | u32 | Offset of a path |
| 393 | 74 | u32 | Offset of a path |
| 393 | 78 | u32 | Offset of a list. The game does not use it |
| 393 | 8C | s32 | Number of a moby of class 1024 |
| 397 | 00 | s32 | Number of a moby of class 1 |
| 397 | 04 | s32 | Height of the water. If the value is −1, the height of the gem at the start |
| 401 | 00 | s32 | 1 if Spyro has had no hit in this fight, else 0 |
| 401 | 0C | s32[3] | Numbers of mobys (class 409) |
| 401 | 18 | s32 | Timer, in 1/60 second |
| 401 | 1C | Home | Start position |
| 402 |  |  | The game has no code for this class, and does not use the data |
| 403 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 34 |
| 403 | 38 | s32 | Number of a moby of class 35 |
| 403 | 44 | u32 | Offset of a path |
| 404 | 00 | Wander | How the moby walks around its home |
| 409 | 00 | Home | Start position |
| 409 | 0C | u32 | Offset of a path |
| 409 | 10 | u8 | 1 if it is the first of the three, else 0. It starts the flight of all, flies higher at the start and in the other direction |
| 409 | 12 | s16 | Time until they come back, in 1/60 second. All three must be at 0 |
| 409 | 14 | s32 | Number of a moby of class 409 |
| 409 | 18 | s32 | Number of a moby of class 409 |
| 409 | 20 | u32 | Offset of a shared counter |
| 409 | 28 | s32 | 1 if it only comes when byte 05 of the data of Gulp is more than 3, else 0 |
| 415 | 00 | s32 | Number of its color and animation |
| 415 | 04 | u32 | Offset of a path |
| 415 | 08 | s32 | Number of a moby of class 415, or −1 if there is none |
| 415 | 10 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 415 | 1C | Home | Start position |
| 415 | 28 | s32 | Number of a moby of class 1028 |
| 416 | 00 | s32 | Number of a moby (class 289). The game does not use it |
| 419 | 00 | Home | Start position |
| 419 | 0C | s32 | Attack distance |
| 419 | 10 | s32 | Wake distance |
| 419 | 20 | u32 | Offset of a path |
| 419 | 24 | s32 | −1 in the files. The game does not use it |
| 419 | 34 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 422 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 422 | 28 | s32 | Number of a moby of class 427 |
| 422 | 2C | u32 | Offset of a path |
| 422 | 30 | u32 | Offset of a path |
| 422 | 34 | s32 | Point of path 2C at which it starts to run |
| 422 | 48 | Box | Space that the code compares with the position of Spyro or of a moby |
| 422 | 64 | s32 | Number of a moby (class 50), or −1 if there is none. The game does not use it |
| 422 | 6C | u32 | Offset of a path |
| 422 | 70 | s16[2] | 0 to 2 and 2 to 4 in the files. The game does not use them |
| 422 | 78 | u32 | Offset of a shared word: only one moby with the same word talks at a time |
| 422 | 84 | u32 | Offset of a path |
| 422 | 8C | s32 | Number of a moby of class 431 |
| 423 | 00 | s32 | Number of a moby of class 495 |
| 423 | 04 | s32 | −1 in the files. The game does not use it |
| 423 | 08 | s32 | Near distance: it stops |
| 423 | 0C | s32 | Attack distance |
| 423 | 10 | s32 | Wake distance |
| 423 | 14 | u32 | Offset of a path, or 0 if there is none |
| 424 | 00 | s32 | Number of a moby of class 428 |
| 424 | 04 | s32 | Number of a moby of class 441 |
| 424 | 08 | u32 | Offset of a path |
| 427 | 00 | s32 | 2, 3 or 4. The game replaces it with a pointer to the moby that carries the flag |
| 427 | 04 | s32 | Number of a moby of class 432, or −1 if there is none |
| 427 | 0C | s32 | Angle in which it flies |
| 427 | 14 | s32 | Number of a moby of class 1024, or −1 if there is none |
| 428 |  |  | The class has code, but its code does not use the data |
| 431 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 431 | 38 | s32 | Number of a moby (class 432). The game does not use it |
| 431 | 3C | u32 | Offset of a path |
| 431 | 40 | s32 | Number of a moby of class 422 |
| 431 | 44 | s32 | Number of a moby of class 422 |
| 431 | 48 | s32 | Number of a moby of class 422 |
| 431 | 50 | s32 | Number of a moby of class 460 |
| 432 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 24 |
| 432 | 28 | s32 | Number of a moby (class 431). The game does not use it |
| 435 |  |  | The game has no code for this class, and does not use the data |
| 436 | 00 | Wander | How the moby walks around its home |
| 438 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 28 |
| 438 | 2C | s32 | Number of times that the rest animation still runs |
| 438 | 38 | s32 | Number of a [ground animation](42-ground-animation.md): 1, 2, 8 in the files |
| 438 | 3C | s32 | 0 or 14 in the files. The game does not use it |
| 438 | 40 | s32 | Portal that opens at the end, or −1 if there is none |
| 438 | 44 | s32 | Its new `range` |
| 438 | 48 | s32 | Number of a moby of class 1034, or −1 if there is none |
| 440 | 00 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 440 | 08 | u8[4] | Byte 1: number of the pieces. Bytes 2 and 3 (s16): size, × 1024 |
| 440 | 0C | s32 | Distance to the camera at which it is brightest, × 1024 |
| 440 | 10 | s32 | Range around this distance, × 1024. Full brightness up to half of it, then it becomes darker, and 0 at the end |
| 440 | 14 | s32 | Brightness: the color in the middle is this value × 64 / 5 |
| 441 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 34 |
| 441 | 38 | u32 | Offset of a path |
| 441 | 3C | s32[6] | Numbers of mobys (class 424), where Spyro must go, one after the other |
| 443 | 00 | s32 | Number of the paths |
| 443 | 04 | s32 | Class that it makes |
| 443 | 08 | s16[2] | Speed of the mobys; their `scale` |
| 443 | 0C | u32 | Offset of the first path |
| 444 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 34 |
| 444 | 38 | u32 | Offset of a path |
| 444 | 48 | Home | Start position |
| 444 | 54 | Box | Space that the code compares with the position of Spyro or of a moby |
| 445 |  |  | The game has no code for this class, and does not use the data |
| 450 | 00 | u32 | Offset of five pairs s16[2], one for each moby of class 449 that it makes. The second value of a pair sets byte 4F of this moby |
| 450 | 1C | s32 | Timer, in 1/60 second |
| 450 | 20 | u32 | Offset of a path |
| 450 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 450 | 28 | s32 | Behavior. See [Values](#values) |
| 450 | 2C | s32 | Time between two of these mobys, in 1/60 second |
| 450 | 30 | s32 | Number of a moby of class 161 |
| 450 | 34 | s32 | Height where it starts again |
| 450 | 38 | s32 | Highest height |
| 450 | 3C | s32 | Number of a moby of class 353, 351 or 349 |
| 454 | 00 | Wander | How the moby walks around its home |
| 454 | 14 | s32 | Timer, in 1/60 second |
| 455 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 455 | 30 | s32 | Number of a moby of class 456, or −1 if there is none |
| 455 | 38 | u32 | Offset of a path |
| 455 | 3C | s32 | Number of a moby of class 30 or 1024, or −1 if there is none |
| 455 | 40 | u32 | Offset of a path, or 0 if there is none |
| 457 | 10 | u8[4] | Byte 1 is the number of shots that are left. The bytes 2 and 3 (s16) are the time to the next shot, in 1/60 second |
| 457 | 14 | s32 | Attack distance |
| 457 | 18 | s32 | Number of a moby of class 456 |
| 457 | 1C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 460 | 00 | s32 | Number of paths at 04 |
| 460 | 04 | u32[19] | Offsets of paths, the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate |
| 460 | 58 | s32 | Duration of the power, in 1/60 second. For kind 1 it is a counter of the game. For kind 5 it is the start speed of the jump. The value 0 means 6400 for kind 5 |
| 460 | 60 | s32 | Kind of the power. See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 460 | 64 | s32 | Number of spirits that it needs |
| 460 | 88 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 461 | 00 | s32 | Number of paths at 04 |
| 461 | 04 | u32[19] | Offsets of paths, the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate |
| 461 | 58 | s32 | Duration of the power, in 1/60 second. For kind 1 it is a counter of the game. For kind 5 it is the start speed of the jump. The value 0 means 6400 for kind 5 |
| 461 | 60 | s32 | Kind of the power. See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 461 | 64 | s32 | Number of spirits that it needs |
| 461 | 88 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 462 | 00 | s32 | Number of paths at 04 |
| 462 | 04 | u32[19] | Offsets of paths, the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate |
| 462 | 58 | s32 | Duration of the power, in 1/60 second. For kind 1 it is a counter of the game. For kind 5 it is the start speed of the jump. The value 0 means 6400 for kind 5 |
| 462 | 60 | s32 | Kind of the power. See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 462 | 64 | s32 | Number of spirits that it needs |
| 462 | 88 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 463 | 00 | s32 | Number of paths at 04 |
| 463 | 04 | u32[19] | Offsets of paths, the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate |
| 463 | 58 | s32 | Duration of the power, in 1/60 second. For kind 1 it is a counter of the game. For kind 5 it is the start speed of the jump. The value 0 means 6400 for kind 5 |
| 463 | 60 | s32 | Kind of the power. See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 463 | 64 | s32 | Number of spirits that it needs |
| 463 | 88 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 464 | 00 | s32 | Number of paths at 04 |
| 464 | 04 | u32[19] | Offsets of paths, the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate |
| 464 | 58 | s32 | Duration of the power, in 1/60 second. For kind 1 it is a counter of the game. For kind 5 it is the start speed of the jump. The value 0 means 6400 for kind 5 |
| 464 | 60 | s32 | Kind of the power. See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 464 | 64 | s32 | Number of spirits that it needs |
| 464 | 88 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 465 | 00 | s32 | Number of paths at 04 |
| 465 | 04 | u32[19] | Offsets of paths, the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate |
| 465 | 58 | s32 | Duration of the power, in 1/60 second. For kind 1 it is a counter of the game. For kind 5 it is the start speed of the jump. The value 0 means 6400 for kind 5 |
| 465 | 60 | s32 | Kind of the power. See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 465 | 64 | s32 | Number of spirits that it needs |
| 465 | 88 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 466 | 00 | s32 | Number of paths at 04 |
| 466 | 04 | u32[19] | Offsets of paths, the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate |
| 466 | 58 | s32 | Duration of the power, in 1/60 second. For kind 1 it is a counter of the game. For kind 5 it is the start speed of the jump. The value 0 means 6400 for kind 5 |
| 466 | 60 | s32 | Kind of the power. See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 466 | 64 | s32 | Number of spirits that it needs |
| 466 | 88 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 467 | 00 | s32 | Number of paths at 04 |
| 467 | 04 | u32[19] | Offsets of paths, the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate |
| 467 | 58 | s32 | Duration of the power, in 1/60 second. For kind 1 it is a counter of the game. For kind 5 it is the start speed of the jump. The value 0 means 6400 for kind 5 |
| 467 | 60 | s32 | Kind of the power. See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 467 | 64 | s32 | Number of spirits that it needs |
| 467 | 88 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 472 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 5 in the files |
| 472 | 04 | s32[3] | Numbers of mobys, they hold the plate down, or −1 if there is none |
| 472 | 10 | s32 | Number of mobys at 04 |
| 472 | 18 | s32 | State |
| 472 | 20 | s32 | 0 if it goes up again, else 1 |
| 476 | 00 | Home | Start position |
| 476 | 0C | s32 | Attack distance |
| 476 | 10 | s32 | Nearest distance for a shot |
| 476 | 20 | s32[5] | Numbers of mobys, targets that it shoots at, or −1 if there is none |
| 476 | 34 | s16 | Number of mobys at 20 |
| 476 | 3C | s32 | Longest distance for a shot |
| 476 | 40 | s32 | Number of a moby. It shoots only if the state of this moby is not 0, or −1 if there is none |
| 476 | 44 | s16[2] | Shortest and longest time between two shots, in 1/60 second |
| 479 |  |  | The game has no code for this class, and does not use the data |
| 484 | 00 | s32 | Timer, in 1/60 second |
| 484 | 04 | s32 | Number of a moby of class 403 |
| 484 | 08 | s32 | Number of a moby of class 35 |
| 485 | 00 | s16[2] | Side that it shows, 0 or 1; side that it must show |
| 485 | 04 | s32[2] | Numbers of mobys (class 485), its neighbors |
| 487 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 487 | 28 | u32 | Offset of a path |
| 487 | 38 | s32[3] | Numbers of mobys, the shelves that fall |
| 487 | 44 | Box | Space that the code compares with the position of Spyro or of a moby |
| 487 | 5C | u32 | Offset of a path |
| 487 | 60 | Box | Space that the code compares with the position of Spyro or of a moby |
| 489 |  |  | The class has code, but its code does not use the data |
| 491 | 00 | s32 | Attack distance |
| 491 | 14 | u32 | Offset of a path |
| 491 | 18 | u32 | Offset of a path |
| 491 | 1C | s32 | Number of a moby of class 491, or −1 if there is none |
| 492 | 00 | s32 | First number of the common sound. The layout is that of class 7. The game does not use it |
| 492 | 08 | s32 | Shortest time between two sounds, in 1/60 second |
| 492 | 0C | s32 | Longest time between two sounds, in 1/60 second |
| 492 | 14 | s32 | Number of a moby that carries the sound, or −1 if there is none |
| 492 | 1C | s32 | Sound |
| 493 | 04 | s32 | Number of a moby of class 333, or −1 if there is none |
| 493 | 08 | s32 | Number of a moby of class 333, or −1 if there is none |
| 493 | 0C | s32 | Number of a moby of class 333, or −1 if there is none |
| 493 | 10 | s32 | Number of a moby of class 333, or −1 if there is none |
| 494 | 04 | u32 | Offset of a path |
| 494 | 0C | s32 | Behavior. See [Values](#values) |
| 494 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 494 | 2C | s32 | Number of a moby of class 460 |
| 494 | 30 | s32 | Kind |
| 495 |  |  | The game has no code for this class, and does not use the data |
| 496 | 00 | u32 | Offset of a path, or 0 if there is none |
| 496 | 04 | u16 | Attack distance |
| 496 | 10 | s32 | Number of a moby of class 554 or 544, or −1 if there is none |
| 496 | 14 | u32 | Offset of a path, or 0 if there is none |
| 496 | 18 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 498 | 10 | Home | Start position |
| 498 | 1C | s32 | Attack distance |
| 498 | 24 | u32 | Offset of a path, or 0 if there is none |
| 498 | 28 | u32 | Offset of a path, or 0 if there is none |
| 498 | 2C | s32 | Number of a moby of class 499, or −1 if there is none |
| 499 | 10 | s32 | Behavior |
| 499 | 14 | u32 | Offset of a path, or 0 if there is none |
| 499 | 18 | s32 | Number of a moby of class 498, or −1 if there is none |
| 500 | 00 | s32 | Number of a moby, the next one of the chain. They go together |
| 505 | 04 | u32 | Offset of a shared counter |
| 506 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 507 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 1C |
| 508 | 10 | s32 | Behavior |
| 509 | 10 | u32 | Offset of a path, or 0 if there is none |
| 509 | 14 | s32 | Behavior |
| 510 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 511 |  |  | The game has no code for this class, and does not use the data |
| 515 | 00 | s32 | Number of a moby of class 21 |
| 515 | 04 | s32 | Number of a moby of class 21 |
| 515 | 0C | u32 | Offset of a path |
| 517 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 517 | 2C | u32 | Offset of a path |
| 518 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): 1 to 10 in the files |
| 518 | 08 | s32 | Number of a [ground animation](42-ground-animation.md): −1, 3, 8 in the files |
| 520 | 00 | u32 | Offset of the places on the model where its pieces start: s32[3] for each one, from the position of the moby |
| 525 | 00 | s32 | Number of a moby of class 500 |
| 525 | 04 | s32 | Number of a moby of class 393 |
| 525 | 0C | s16[2] | Number of the gate; class of the pieces into which it breaks |
| 525 | 10 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 526 | 00 | s32 | Number of a moby of class 525 |
| 526 | 04 | s32 | Number of a moby. It is −1 in the files: there is none |
| 526 | 0C | s16[2] | Number of the gate; class of the pieces into which it breaks |
| 526 | 10 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 528 | 10 | s16[2] | Distance from its home to which it attacks; attack distance |
| 528 | 14 | Home | Start position |
| 528 | 20 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 528 | 28 | s32 | Distance at which it also attacks while Spyro is in the air. The value 0 means never |
| 528 | 2C | s32 | Number of a moby of class 30, or −1 if there is none |
| 536 |  |  | The game has no code for this class, and does not use the data |
| 540 | 00 | s32 | Number of the lamp, 0 to 5 |
| 540 | 04 | s32 | Number of a moby (class 1036), the tower |
| 540 | 14 | u32 | Offset of the colors of the lamps: u8[3] each |
| 540 | 1C | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 544 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 544 | 2C | u32 | Offset of a path |
| 545 | 00 | Home | Start position |
| 545 | 14 | u32 | Offset of a path |
| 546 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 547 | 04 | s32 | Number of a moby of class 1028 |
| 547 | 08 | s32 | Number of a moby of class 292 |
| 548 | 00 | s32 | Number of the shape, 1 to 5 |
| 548 | 04 | s32 | Number of a moby (class 1028), the door |
| 548 | 08 | s32 | Number of a moby of class 292 |
| 549 | 00 | s32 | Number of the shape, 1 to 5 |
| 549 | 04 | s32 | Number of a moby (class 1028), the door |
| 549 | 08 | s32 | Number of a moby of class 292 |
| 550 | 00 | s32 | Number of the shape, 1 to 5 |
| 550 | 04 | s32 | Number of a moby (class 1028), the door |
| 550 | 08 | s32 | Number of a moby of class 292 |
| 551 | 00 | s32 | Number of the shape, 1 to 5 |
| 551 | 04 | s32 | Number of a moby (class 1028), the door |
| 551 | 08 | s32 | Number of a moby of class 292 |
| 552 | 00 | s32 | Number of the shape, 1 to 5 |
| 552 | 04 | s32 | Number of a moby (class 1028), the door |
| 552 | 08 | s32 | Number of a moby of class 292 |
| 554 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 20 |
| 554 | 24 | u32 | Offset of a path, or 0 if there is none |
| 554 | 28 | s32 | Number of a moby of class 496, or −1 if there is none |
| 554 | 2C | u32 | Offset of a path, or 0 if there is none |
| 554 | 30 | s32 | Number of a moby of class 460, or −1 if there is none |
| 554 | 34 | s32 | Number of a moby of class 1036, or −1 if there is none |
| 555 | 00 | s16[2] | Distances to Spyro: it wakes up; it attacks |
| 559 | 00 | u32 | Offset of a path |
| 559 | 14 | s32 | Number of a moby of class 574 |
| 559 | 18 | s32 | Behavior. See [Values](#values) |
| 562 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 562 | 28 | s32 | Number of a moby (class 460). It sets a flag when the state of this moby is 1 |
| 563 | 08 | s32 | Number of a moby of class 321, or −1 if there is none |
| 571 | 00 | s32 | Number of a moby (class 1034), the title |
| 571 | 04 | s32 | Index of the homeworld to which it goes: 0, 9 or 21 |
| 571 | 08 | s32 | Number of the place where Spyro arrives |
| 574 |  |  | The game has no code for this class, and does not use the data |
| 578 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 578 | 30 | u32 | Offset of a path |
| 578 | 38 | s32[6] | Numbers of mobys (class 559), the lamps, one after the other |
| 580 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 581 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 582 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 583 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 591 | 00 | u32 | Offset of a path, or 0 if there is none |
| 591 | 18 | u8 | Behavior. See [Values](#values) |
| 591 | 1C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 592 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 2C |
| 592 | 30 | s32 | Number of a moby. It is −1 in the files: there is none |
| 592 | 34 | s32 | Number of a moby of class 595, or −1 if there is none |
| 593 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 593 | 30 | s32 | Number of a moby of class 460 |
| 593 | 34 | s32 | Number of a moby of class 594 |
| 594 | 04 | u32 | Offset of a path |
| 594 | 08 | u32 | Offset of a path, or 0 if there is none |
| 594 | 50 | s32 | Number of a moby of class 1031 |
| 594 | 54 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 595 | 04 | s32 | Number of a moby of class 654 |
| 595 | 08 | s32 | Number of hits |
| 596 | 0C | s32 | Number of a moby of class 596, or −1 if there is none |
| 596 | 18 | u32 | Offset of a path, or 0 if there is none |
| 596 | 1C | u32 | Offset of a path, or 0 if there is none |
| 600 |  |  | The game has no code for this class, and does not use the data |
| 601 |  |  | The game has no code for this class, and does not use the data |
| 603 |  |  | The game has no code for this class, and does not use the data |
| 604 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 34 |
| 604 | 38 | s32 | Number of a moby of class 21 |
| 604 | 40 | u32 | Offset of a path |
| 609 | 00 | u32 | Offset of a path |
| 609 | 14 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 612 | 00 | u32 | Offset of a path |
| 613 | 00 | u32 | Offset of a path |
| 613 | 18 | s32 | Number of a moby of class 613 |
| 613 | 24 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 613 | 28 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 617 | 10 | s32 | Kind, 0 to 2 |
| 617 | 14 | s32 | Number of a moby (class 1024), or −1 if there is none. The game does not use it |
| 617 | 18 | s32 | Number of a moby (class 1024), or −1 if there is none. The game does not use it |
| 617 | 1C | s32 | −1 or 3 in the files. The game does not use it |
| 620 | 00 | Wander | How the moby walks around its home |
| 632 | 00 | Home | Start position |
| 632 | 14 | u32 | Offset of a path |
| 633 | 00 | u32 | Offset of a path |
| 633 | 0C | s32 | Speed of what it throws |
| 635 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 636 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 637 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 638 | 00 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 640 |  |  | The game has no code for this class, and does not use the data |
| 641 | 00 | u32 | Offset of a shared counter |
| 642 | 00 | u32 | Offset of a shared counter |
| 643 |  |  | The game has no code for this class, and does not use the data |
| 646 | 00 | s32 | Number of a moby of class 1046 |
| 646 | 04 | s32[2] | Its two heights |
| 646 | 10 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 646 | 14 | u8[2] | Angle of the camera at each height |
| 646 | 17 | u8 | Number of the present height, 0 or 1 |
| 647 | 00 | s32 | Number of a moby of class 1046 |
| 647 | 04 | s32[2] | Its two heights |
| 647 | 10 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 647 | 14 | u8[2] | Angle of the camera at each height |
| 647 | 17 | u8 | Number of the present height, 0 or 1 |
| 648 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 14 |
| 648 | 18 | s32 | 1 if she has not started, else 0. The code of the level selects if she talks |
| 651 | 00 | Dialogue | Talk of the character. The offset of the text is at 10 |
| 651 | 30 | u32 | Offset of a path |
| 651 | 48 | u32 | Offset of a path |
| 651 | 4C | Home | Start position |
| 651 | 60 | s32 | Number of a moby of class 650 |
| 651 | 6C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 653 | 00 | u32 | Offset of the places on the model where its pieces start: s32[3] for each one, from the position of the moby |
| 654 | 00 | u32 | Offset of the moby that it made last. The game sets it |
| 654 | 04 | s32 | Timer |
| 654 | 08 | u32 | Offset of a path |
| 654 | 0C | s32 | Number of the next direction, 0 to 3 |
| 656 | 00 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 656 | 04 | u32 | Offset of the path of Hunter |
| 656 | 08 | s32 | 1 if it is visible, else 0 |
| 656 | 0C | s32 | First point of path 04 for this ring |
| 656 | 10 | s32 | Point after which it is lost |
| 656 | 14 | s32 | Number of the ring |
| 657 | 20 | s32 | Number of a moby of class 596, or −1 if there is none |
| 657 | 24 | u8 | 1 if it is at the start of path 00, else 0 |
| 658 | 00 | u32 | Offset of a path |
| 658 | 2C | Home | Start position |
| 658 | 3C | Box | Space that the code compares with the position of Spyro or of a moby |
| 658 | 54 | s32 | −1 in the files. The game does not use it |
| 658 | 58 | s32 | Bits of its passengers |
| 659 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 659 | 18 | Home | Start position |
| 659 | 28 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 659 | 3C | s32 | Timer, in 1/60 second |
| 660 | 00 | s32 | Bits for the rounds of the game in which it exists. Bit 0 is the first round |
| 662 | 04 | u32 | Offset of a path |
| 662 | 08 | Box | Space that the code compares with the position of Spyro or of a moby |
| 664 | 00 | u32 | Offset of a path |
| 664 | 24 | u32 | Offset of its movements, 20 bytes each |
| 664 | 28 | s32 | Point where it starts |
| 664 | 2C | u32 | Offset of the shared number of the present movement in list 24 |
| 664 | 30 | u32 | Offset of a shared number: the present part of the game |
| 664 | 34 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 671 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 3C |
| 671 | 40 | s32 | Number of times that the rest animation still runs |
| 671 | 48 | s32 | Number of a moby of class 1054, 662 or 1052 |
| 671 | 4C | s32 | Number of a moby of class 719, or −1 if there is none |
| 671 | 50 | s32 | Number of a [ground animation](42-ground-animation.md): −1, 1, 2 in the files |
| 672 | 00 | s32 | Number of a moby of class 662 |
| 672 | 04 | s32 | Number of its turn, 0 to 2 |
| 674 | 00 | s32 | Bits for the rounds of the game in which it exists. Bit 0 is the first round |
| 675 | 00 | s32 | Number of a moby of class 658 |
| 680 | 00 | s32 | 0 or −1 in the files. The game does not use it |
| 680 | 14 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 682 | 00 | s32 | 0 or −1 in the files. The game does not use it |
| 682 | 14 | u32 | Offset of the movement after a hit: s8[2] angles for each second frame |
| 684 | 00 | u32 | Offset of a path |
| 684 | 04 | u32 | Offset of a path |
| 684 | 08 | s32 | Timer, in 1/60 second |
| 684 | 0C | s32 | Number of a moby of class 687 |
| 684 | 10 | s32 | Radius of its circle |
| 685 | 00 | u32 | Offset of a path |
| 685 | 04 | u32 | Offset of a path |
| 685 | 34 | u32 | Offset of a path |
| 685 | 38 | u32 | Offset of a path |
| 685 | 3C | s32 | Timer, in 1/60 second |
| 685 | 40 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 687 | 00 | s32 | 1 if Spyro has had no hit in this fight, else 0 |
| 687 | 18 | u32 | Offset of a path |
| 687 | 1C | u32 | Offset of a path |
| 687 | 20 | u32 | Offset of a path |
| 687 | 24 | u32 | Offset of a path |
| 687 | 28 | u32 | Offset of a path |
| 687 | 48 | s32 | Number of a moby of class 685 |
| 687 | 4C | s32 | Number of a moby of class 684 |
| 687 | 54 | s32 | 1 in the files. The game does not use it |
| 687 | 6C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 687 | A0 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 687 | A8 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 687 | B0 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 688 | 10 | s16[2] | Angle of the beam to the side, −224 to 224; direction in which it moves, 1 or −1 |
| 688 | 34 | s32 | Number of a moby of class 687 |
| 688 | 54 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 688 | 64 | s32 | Number of a moby of class 1064 |
| 688 | 98 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes |
| 698 | 00 | s32 | Number of a moby of class 662 |
| 698 | 04 | s32 | Number of its turn, 0 to 2 |
| 701 | 00 | s32 | Number of a moby of class 662 |
| 701 | 04 | s32 | Number of its turn, 0 to 2 |
| 709 | 00 | Dialogue | Talk of the character. The offsets of the texts are at 10 to 3C |
| 709 | 40 | u32 | Offset of the places of the camera and its target |
| 709 | 44 | u32 | Offset of a path |
| 710 | 00 | u32 | Offset of the path of the flight |
| 710 | 3C | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 711 | 00 | s32 | Number of a moby, the plane |
| 711 | 04 | s32 | Point of the path of moby 00 at which it appears |
| 711 | 08 | s32 | Point at which it is lost |
| 711 | 0C | s32 | Kind |
| 711 | 10 | u32 | Offset of a path, or 0 if there is none |
| 711 | 14 | s32 | Speed. A moby of kind 1 goes straight up, and one of kind 2 goes along path 10. A moby of kind 0 does not use the speed |
| 712 | 00 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 715 |  |  | The game has no code for this class, and does not use the data |
| 718 |  |  | The game has no code for this class |
| 718 | 28 | u32 | Offset of places: s32[3] for each one. The game does not use it |
| 719 | 14 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 719 | 18 | Home | Start position |
| 719 | 28 | u32 | Offset of places on the model: s32[3] for each one, from the position of the moby |
| 719 | 3C | s32 | Timer, in 1/60 second |
| 748 | 00 | Wander | How the moby walks around its home |
| 748 | 14 | s32 | Timer, in 1/60 second |
| 1024 | 00 | s32 | Height |
| 1024 | 04 | s32 | Radius |
| 1024 | 08 | s32 | Kind |
| 1024 | 10 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 1025 | 10 | u32 | Offset of a path |
| 1025 | 14 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1025 | 2C | s32 | Number of a [ground animation](42-ground-animation.md): 1 in the files |
| 1025 | 30 | s32 | Number of a moby of class 1024 |
| 1026 | 04 | u8[8] | Texture of the picture that the counter shows |
| 1027 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 0, 1, 6 in the files |
| 1028 | 10 | s16[2] | Number of stones for the first door, or 0 if the moby is the second door; timer, in 1/60 second |
| 1029 | 00 | s32 | Kind of the movement |
| 1029 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): −1, 7, 9 in the files |
| 1029 | 08 | s32 | Number of the water that moves, or −1 if there is none |
| 1029 | 0C | s32[2] | Numbers of mobys, they must be gone first, or −1 if there is none |
| 1029 | 14 | s32 | Time of the movement, in 1/60 second |
| 1029 | 18 | s32 | Change of the height |
| 1029 | 20 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1029 | 3C | u32 | Offset of a path, or 0 if there is none |
| 1029 | 40 | s32 | Sound at the start, or −1 if there is none |
| 1029 | 44 | s32 | Sound at the end, or −1 if there is none |
| 1029 | 48 | s32 | Number of a moby of class 1029, or −1 if there is none |
| 1030 | 00 | s32 | Height |
| 1031 |  |  | The game has no code for this class |
| 1031 | 00 | s32 | Offset of the present buffer, 0 to 1620 |
| 1031 | 04 | u8[8] | [texture](40-textures.md) of a beam, 8 bytes. A new shot copies it |
| 1031 | 0C | s32 | Six buffers for the points and faces of shots, 324 bytes each |
| 1032 | 00 | s32 | Plane of the door: s32[3] normal, 1024 = 1 |
| 1032 | 0C | s32 | Distance of the plane |
| 1032 | 10 | s32 | Ground animation of the break |
| 1032 | 14 | s32 | −1 in the files. The game does not use it |
| 1033 | 00 | s32 | Number of a moby of class 379 |
| 1033 | 08 | s32 | Time that it waits, in 1/60 second |
| 1034 | 00 | s32 | Level index |
| 1034 | 04 | s32 | 1 if it has letters on both sides, else 0 |
| 1035 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1035 | 18 | s32 | Added to the highest flying height of the level when Spyro is in the box |
| 1035 | 1C | s32 | Behavior. See [Values](#values) |
| 1036 | 00 | u32 | Offset of six colors: u8[3] for each one. A moby of class 561 that it makes gets a random one |
| 1036 | 24 | u32 | Offset of a path |
| 1036 | 28 | s32 | 0 or 1, the same as 30. The game does not use it |
| 1036 | 30 | s32 | Kind |
| 1037 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1038 | 00 | u32 | Offset of a path |
| 1038 | 0C | s32 | Speed of what it throws |
| 1039 | 00 | s32 | Box in which the particles start |
| 1039 | 18 | s32 | Chance of a particle in each step, of 1024 |
| 1042 | 04 | s16[3] | Size of the space in which it makes the particles |
| 1043 | 00 | s32 | Number of a moby (class 21), the egg that comes. It disappears when it is closer than 6144 |
| 1043 | 04 | s32 | Number of a moby (class 21), the egg that it throws |
| 1043 | 08 | s32 | Timer |
| 1043 | 0C | u32 | Offset of a path |
| 1045 |  |  | The class has code, but its code does not use the data |
| 1046 |  |  | The game has no code for this class, and does not use the data |
| 1047 | 04 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1048 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1048 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1049 | 00 | s32 | Number of the sound that the moby plays, or −1 if there is none. The game sets it |
| 1050 | 00 | u32 | Offset of a path |
| 1051 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1051 | 18 | s32 | Speed of the push, 0 to 120 |
| 1052 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1052 | 18 | s32 | Number of a moby (class 671) |
| 1052 | 1C | s16[2] | 1800, 1800 in the files. The game does not use them |
| 1052 | 20 | s16 | 1800 in the files. The game does not use it |
| 1052 | 22 | s16 | Number of targets that Spyro has hit |
| 1052 | 24 | u32 | Offset of a path |
| 1052 | 28 | u32 | Offset of a path |
| 1052 | 2C | s16[2] | Number of targets for each lane |
| 1052 | 30 | u32 | Offset of a path |
| 1052 | 38 | s16 | Number of the targets that are left |
| 1052 | 4C | u32 | Offset of a path |
| 1053 | 00 | s32 | Number of a moby of class 664 |
| 1053 | 04 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1053 | 1C | Box | Space that the code compares with the position of Spyro or of a moby |
| 1053 | 34 | u32 | Offset of a path |
| 1053 | 38 | s32 | Number of a moby of class 671 |
| 1054 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 1, 2 in the files |
| 1054 | 04 | u32 | Offset of a path |
| 1055 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1055 | 18 | s32 | Number of a moby of class 671 |
| 1056 | 04 | s32 | −1 in the files. The game does not use it |
| 1056 | 0C | u16 | Place in its cycle, 0 to 240 |
| 1057 | 04 | u8[8] | Eight bytes in the form of a texture. The game does not use them |
| 1058 | 04 | u32 | Offset of a path |
| 1058 | 08 | u32 | Offset of the mobys that it makes: number of the animation, s32[3] place. The number −1 ends the list |
| 1059 | 00 | u32 | Offset of a path |
| 1059 | 0C | s32 | 1 if it is mirrored, else 0 |
| 1060 | 00 | s32 | Number of a moby of class 687 |
| 1060 | 08 | s32 | Number of a moby of class 685 |
| 1060 | 0C | s32 | Number of a moby of class 684 |
| 1060 | 2C | u32 | Offset of the data of scene 2: s32[3] place of the camera, s32[3] place of its target, then the data of the first moby. Field 20 is the number of the scene |
| 1060 | 30 | u32 | Offset of the data of scene 3: s32[3] place of the camera, s32[3] place of its target, then the data of the first moby. Field 20 is the number of the scene |
| 1060 | 34 | u32 | Offset of the data of scene 4: s32[3] place of the camera, s32[3] place of its target, then the data of the first moby. Field 20 is the number of the scene |
| 1060 | 38 | u32 | Offset of the data of the second moby in scene 2: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 3C | u32 | Offset of the data of the second moby in scene 3: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 40 | u32 | Offset of the data of the second moby in scene 4: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 44 | u32 | Offset of the data of the third moby in scene 2: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 48 | u32 | Offset of the data of the third moby in scene 3: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 4C | u32 | Offset of the data of the third moby in scene 4: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 50 | u32 | Offset of the data of the fourth moby in scene 2: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 54 | u32 | Offset of the data of the fourth moby in scene 3: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 58 | u32 | Offset of the data of the fourth moby in scene 4: s32[3] place, s32[3] angles, animation. If the place starts with −1, there is no moby |
| 1060 | 80 | u32 | Offset of a path |
| 1061 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1061 | 18 | u32 | Offset of a path |
| 1061 | 20 | s32 | Number of a [ground animation](42-ground-animation.md): 1 in the files |
| 1061 | 24 | s32 | Number of a moby of class 671 |
| 1062 | 00 | Box | Space that the code compares with the position of Spyro or of a moby |
| 1064 |  |  | The game has no code for this class, and does not use the data |
| 1065 | 04 | s32 | Number of a moby of class 680 |

## Values

| Class | Offset | Value | Description |
|---|---|---|---|
| 47 | 0C | 99 | It waits for moby 68 |
| 47 | 0C | 1 | It turns to Spyro |
| 97 | 84 | 0 | It has no work |
| 97 | 84 | 1 | It turns to moby 40 |
| 97 | 84 | 2 | It jumps on moby 28 and stays there |
| 97 | 84 | 3 | It jumps on moby 28, waits until Spyro is in box 48, and jumps on moby 40 |
| 450 | 28 | 1 | It rises again and again |
| 450 | 28 | 0 | It makes mobys of class 449 |
| 494 | 0C | 1 | It is visible only when the camera is in box 10 and above its center |
| 494 | 0C | −1 | It is visible only when the camera is in box 10 and below its center |
| 494 | 0C | 0 | It is always visible |
| 559 | 18 | 1 | It goes to the next point of its path from time to time |
| 559 | 18 | 0 | It stays at its place |
| 591 | 18 | 1 | It wakes up only when Spyro is nearer than 14336 |
| 591 | 18 | 0 | It wakes up when Spyro is nearer than 20480 |
| 1035 | 1C | 0 | It changes the flying height |
| 1035 | 1C | 1 | The time of superfly goes down faster in the box |

## Unknown

See [Appendix D](D-unknown.md#moby-data).
