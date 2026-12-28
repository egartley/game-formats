# Appendix F1: Moby data of S1

The fields of the [moby data](55-mobys.md#moby-data) of each class. The [names of the classes](E-classes.md#s1) are in Appendix E.

- **Offsets:** they count from the start of the moby data, and are hexadecimal. "Moby 04", "path 1C" or "box 30" is the field at this offset.
- **Types:** Home, Box and Wander are blocks of [Behavior of mobys](58-behavior.md). The paths are on the same page.
- **"Offset of":** the field has the offset of other data, from the start of the scene. Mobys can share this data.
- **"It":** the moby that has the data.
- **Units:** speeds, distances and heights are in position units. For a [step](58-behavior.md), see the same page. 256 units of an angle are one turn, if the text does not have another number.
- **"The game does not use it":** the field has a value in the files, but no code of the level reads it.
- **Classes that share data:** many mobys whose code does not use the data share the block of another class. For example, 206, 239 and 242 share the block of class 229 or 230, and 487 the block of class 28.
- Classes without a value in their data are not in the table. [Gems, containers and eggs](56-items.md) has the details of the classes for gems and eggs.

## Fields

| Class | Offset | Type | Description |
|---|---|---|---|
| 1 | 00 | s32 | Level index of the portal |
| 5 |  |  | The game has no code for this class, and does not use the data |
| 6 |  |  | The game has no code for this class, and does not use the data |
| 9 | 00 | s32 | −1 in the files. The game does not use it |
| 9 | 0C | s32 | Height of the vortex. The value 0 means 8192. The vortex catches Spyro below this height, and the game leaves the level when Spyro is above it |
| 10 | 00 | Home | Start position |
| 10 | 0C | u32 | Offset of a path |
| 13 | 00 | s32 | Number of a moby of class 401, 312 or 174 |
| 13 | 04 | Home | Start position |
| 13 | 18 | s32 | `from_owner` of the [spawn point](56-items.md#spawn-point) |
| 13 | 24 | s32 | `no_ground` of the [spawn point](56-items.md#spawn-point) |
| 18 | 00 | s32 | Number of its bit in moby 04 |
| 18 | 04 | s32 | Number of a moby of class 350 |
| 23 | 00 | Home | Start position |
| 23 | 30 | u32 | Offset of a shared word. No other field uses this word |
| 23 | 34 | s32 | Behavior. If the value is 2, it waits until moby 40 is gone |
| 23 | 38 | u32 | Offset of a path |
| 23 | 3C | s32 | Radius of the circle that it walks around the first point of the path |
| 23 | 40 | s32 | Number of a moby of class 395, or −1 if there is none |
| 28 | 00 | u32 | Offset of a path |
| 28 | 04 | s32 | Number of a moby of class 487 or 137, or −1 if there is none |
| 28 | 18 | s32 | 1 or 2 if the moby waits until moby 04 moves, else 0 |
| 28 | 20 | s32 | Distance for the first attack. If the value is less than 32, its unit is 1024 position units |
| 33 | 00 | u32 | Offset of a path |
| 33 | 08 | s32 | `behavior` of the [egg thief](56-items.md#egg-thief-s1-class-33) |
| 33 | 14 | s32 | Speed on path 00. The game sets it |
| 33 | 2C | s32 | Distance to Spyro, in units of 1024 position units: 5 to 14 in the files |
| 33 | 34 | s32 | `see` of the [egg thief](56-items.md#egg-thief-s1-class-33) |
| 33 | 44 | Box | Space that the code compares with the position of Spyro or of a moby |
| 35 | 00 | s32 | Behavior. See [Values](#values) |
| 35 | 1C | u32 | Offset of a path |
| 35 | 20 | s32 | Distance to Spyro, in units of 1024 position units: 7 to 17 in the files |
| 35 | 28 | s32 | Number of a moby of class 466, or −1 if there is none |
| 35 | 30 | Box | Space that the code compares with the position of Spyro or of a moby |
| 36 | 00 | Home | Start position |
| 36 | 0C | u32 | Offset of a path |
| 36 | 10 | s32 | Behavior. See [Values](#values) |
| 42 |  |  | The game has no code for this class, and does not use the data |
| 45 | 04 | s32 | Behavior. See [Values](#values) |
| 45 | 24 | Home | Start position |
| 46 | 04 | s32 | Behavior. See [Values](#values) |
| 46 | 24 | Home | Start position |
| 46 | 44 | s32 | 1 if the content of the moby flies to Spyro, else 0 |
| 48 | 04 | u32 | Offset of a path |
| 48 | 10 | s32[2] | Numbers of mobys (class 486), the lamps of its two places |
| 48 | 18 | s32[2] | Numbers of mobys (class 170), the guards of its two places |
| 48 | 28 | u32 | Offset of a path |
| 49 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 2 in the files |
| 49 | 08 | s32 | Number of a moby of class 250 |
| 50 | 00 | Home | Start position |
| 50 | 10 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 50 | 24 | s32 | Number of a moby of class 122, or −1 if there is none |
| 52 | 0C | s32 | Time between two shots, in 1/60 second |
| 53 | 0C | s32 | Number of a moby of class 122, or −1 if there is none |
| 61 | 00 | s32 | Number of a moby of class 88 |
| 62 | 00 | Home | Start position |
| 62 | 0C | s32 | Timer, in 1/60 second |
| 62 | 1C | u32 | Offset of a path |
| 62 | 20 | s32 | Point of path 1C at which it is. If the value is −1, the game sets it at the start |
| 62 | 24 | s32 | Behavior. See [Values](#values) |
| 64 |  |  | The game has no code for this class, and does not use the data |
| 65 | 00 | s32 | Time to the change of the state, in 1/60 second |
| 65 | 04 | s32 | Time that the pole is off, in 1/60 second |
| 65 | 08 | s32 | 100 in the files. The game does not use it |
| 65 | 0C | s32 | 0 or 1 in the files. The game does not use it |
| 65 | 10 | u32 | Offset of a shared counter of seconds |
| 65 | 14 | s32 | Start value of the counter, in seconds |
| 65 | 1C | s32 | Number of a moby of class 48 |
| 66 | 0C | s32 | Number of a moby of class 66 or 283, or −1 if there is none |
| 66 | 10 | s32 | Number of a moby of class 285, or −1 if there is none |
| 66 | 14 | s32 | 1 if nothing can hurt it until moby 10 is gone, else 0 |
| 66 | 18 | s32 | Point of the path of moby 10 from which moby 10 reaches it |
| 74 |  |  | The game has no code for this class, and does not use the data |
| 78 | 00 | s32 | Bonus time |
| 78 | 04 | s32 | Kind of the target: which counter of the speedway it adds to |
| 78 | 08 | s32 | Number of a moby of class 408 |
| 83 | 0C | s32 | Bits 16 to 23 are `support` of the [gem](56-items.md#gem-24-bytes) |
| 83 | 10 | s32 | Bits 24 to 31 are `phase` of the [gem](56-items.md#gem-24-bytes) |
| 84 | 0C | s32 | Bits 16 to 23 are `support` of the [gem](56-items.md#gem-24-bytes) |
| 84 | 10 | s32 | Bits 24 to 31 are `phase` of the [gem](56-items.md#gem-24-bytes) |
| 85 | 0C | s32 | Bits 16 to 23 are `support` of the [gem](56-items.md#gem-24-bytes) |
| 85 | 10 | s32 | Bits 24 to 31 are `phase` of the [gem](56-items.md#gem-24-bytes) |
| 86 | 0C | s32 | Bits 16 to 23 are `support` of the [gem](56-items.md#gem-24-bytes) |
| 86 | 10 | s32 | Bits 24 to 31 are `phase` of the [gem](56-items.md#gem-24-bytes) |
| 87 | 0C | s32 | Bits 16 to 23 are `support` of the [gem](56-items.md#gem-24-bytes) |
| 87 | 10 | s32 | Bits 24 to 31 are `phase` of the [gem](56-items.md#gem-24-bytes) |
| 88 | 00 | s32 | Number of a moby of class 300 |
| 88 | 04 | s32 | Number of a moby of class 88, or −1 if there is none |
| 88 | 08 | u32 | Offset of a path |
| 88 | 18 | s32 | Timer, in 1/60 second |
| 88 | 1C | s32 | Place in the circle around moby 00, 0 to 2 |
| 91 | 04 | s32 | Number of a moby (class 92) |
| 92 | 10 | s32 | Form. See [Values](#values) |
| 92 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 92 | 30 | u32 | Offset of a path |
| 92 | 34 | s32 | Flags. See [Flags](#flags) |
| 92 | 3C | s32 | Attack distance. Negative while it waits |
| 92 | 40 | s32 | Number of a moby of class 91 |
| 92 | 48 | s32 | Wake distance |
| 92 | 58 | s32 | 127 in the files. The game does not use it |
| 100 | 00 | s32 | Number of a moby of class 101, or −1 if there is none |
| 100 | 04 | s32 | Number of a moby. It is −1 in the files: there is none |
| 100 | 08 | s32 | 1 if it wakes its group when it wakes up, else 0 |
| 100 | 10 | s32 | 1 if it is active from the start, else 0 |
| 100 | 18 | Home | Start position |
| 100 | 24 | u32 | Offset of a path |
| 100 | 28 | s32 | Flags. See [Flags](#flags) |
| 100 | 44 | s32 | Attack distance |
| 100 | 48 | s32 | Wake distance |
| 100 | 4C | Box | Space that the code compares with the position of Spyro or of a moby |
| 100 | 64 | Box | Space that the code compares with the position of Spyro or of a moby |
| 100 | 8C | u32 | Offset of a shared word that is cleared when the enemy is gone |
| 101 | 00 | s32 | Number of a moby of class 101 or 100, or −1 if there is none |
| 101 | 04 | s32 | Number of a moby. It is −1 in the files: there is none |
| 101 | 08 | s32 | 1 if it wakes its group when it wakes up, else 0 |
| 101 | 0C | s32 | Number of a [ground animation](42-ground-animation.md): 0, 14 in the files |
| 101 | 10 | s32 | 1 if it is active from the start, else 0 |
| 101 | 18 | s32 | 2 if the boxes 3C and 54 select its half of the path, else 0 |
| 101 | 38 | u32 | Offset of a path |
| 101 | 3C | Box | Space that the code compares with the position of Spyro or of a moby |
| 101 | 54 | Box | Space that the code compares with the position of Spyro or of a moby |
| 101 | 7C | s32[2] | Numbers of mobys, its guards, one after the other, or −1 if there is none |
| 101 | 84 | s32 | Number of guards |
| 101 | 88 | u32 | Offset of a shared word that is cleared when the enemy is gone |
| 101 | 90 | s32 | Center of the guarded angles: it guards this angle ± 27. The value −1 means all angles |
| 102 | 00 | s32 | Number of a moby of class 170 or 102, or −1 if there is none |
| 102 | 04 | s32 | Number of a moby of class 48, or −1 if there is none |
| 102 | 10 | s32 | 1 if it is active from the start, else 0 |
| 102 | 14 | s32 | 1 if it goes to moby 04, which throws it, else 0. The game sets it when the enemy before it, which has this moby in field 00, is thrown |
| 102 | 18 | Home | Start position |
| 102 | 24 | u32 | Offset of a path |
| 102 | 28 | s32 | Flags. See [Flags](#flags) |
| 102 | 44 | s32 | Attack distance |
| 102 | 48 | s32 | Wake distance |
| 102 | 4C | Box | Space that the code compares with the position of Spyro or of a moby |
| 102 | 64 | Box | Space that the code compares with the position of Spyro or of a moby |
| 102 | 7C | s32 | How it goes to the next point of the path when moby 04 is off: 0, 1 or 2 |
| 102 | 8C | u32 | Offset of a shared word that is cleared when the enemy is gone |
| 102 | 90 | s32 | 0, 5 or 8, the same in the whole group. The game does not use it |
| 105 |  |  | The game has no code for this class, and does not use the data |
| 109 | 00 | s32 | Bits 0 and 1: side of the door where the fairy waits |
| 109 | 04 | u32 | Offset of a path |
| 109 | 08 | u32 | Offset of a path |
| 109 | 0C | u32 | Offset of a path |
| 109 | 10 | u32 | Offset of a path |
| 109 | 14 | u32 | Offset of a path |
| 109 | 18 | Home | Start position |
| 109 | 24 | s32 | Number of a moby of class 109, or −1 if there is none |
| 110 | 00 | s32 | Number of a moby of class 250 |
| 110 | 04 | s32 | Number of a moby of class 331, 332 or 333 |
| 114 | 00 | u32 | Offset of a path |
| 114 | 08 | s32 | Number of a moby of class 114 |
| 115 | 0C | s32 | Timer, in 1/60 second |
| 115 | 10 | s32 | Number of a moby. It is −1 in the files: there is none |
| 121 | 00 | Home | Start position |
| 121 | 30 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 122 | 00 | s32 | Behavior. See [Values](#values) |
| 122 | 18 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 8 in the files |
| 126 | 04 | s32 | Behavior |
| 126 | 08 | u32 | Offset of a path |
| 126 | 20 | Home | Start position |
| 126 | 30 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 9 in the files |
| 126 | 34 | s32 | Time that it waits, in 1/60 second |
| 126 | 44 | s32 | Number of a moby of class 126, or −1 if there is none |
| 126 | 54 | s32 | Number of a moby of class 45, 126 or 300 |
| 127 |  |  | The game has no code for this class, and does not use the data |
| 128 |  |  | The game has no code for this class, and does not use the data |
| 129 |  |  | The class has code, but its code does not use the data |
| 130 | 10 | s32 | Form. See [Values](#values) |
| 130 | 18 | Box | Space that the code compares with the position of Spyro or of a moby |
| 130 | 30 | u32 | Offset of a path |
| 130 | 34 | s32 | Flags. See [Flags](#flags) |
| 130 | 3C | s32 | Attack distance. Negative while it waits |
| 130 | 40 | s32 | Number of a moby of class 91 |
| 130 | 44 | s32 | Value for moby 40 when it uses it |
| 130 | 48 | s32 | Wake distance |
| 130 | 4C | s32 | Timer, in 1/60 second |
| 130 | 50 | s32 | Time between two attacks, in 1/60 second |
| 130 | 54 | s32 | Number of a moby of class 130, or −1 if there is none |
| 130 | 58 | s32 | Number of a moby of class 130, or −1 if there is none |
| 130 | 60 | s32 | Number of a moby (class 92), or −1 if there is none. The game does not use it |
| 130 | 64 | s32 | 1 if the content does not leave the moby after the first hit, else 0 |
| 134 | 0C | s32 | Flags. See [Flags](#flags) |
| 134 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 134 | 30 | s32 | Attack distance |
| 134 | 34 | u32 | Offset of a path |
| 134 | 38 | s32 | Number of a moby of class 136 or 142, or −1 if there is none |
| 134 | 3C | s32 | 0 or 30 in the files. The game does not use it |
| 134 | 40 | s32 | Number of a moby of class 136, or −1 if there is none |
| 136 | 10 | s32 | 1 if only 80000 opens the door, else 0 |
| 137 | 00 | s32 | Behavior. See [Values](#values) |
| 137 | 04 | Home | Start position |
| 137 | 14 | s32 | Distance to Spyro, in units of 1024 position units: 7 to 20 in the files |
| 137 | 18 | u32 | Offset of a path |
| 137 | 1C | u32 | Offset of a path |
| 137 | 40 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 137 | 48 | s32 | Number of a moby of class 28, or −1 if there is none |
| 137 | 4C | s32 | Class that it also runs into |
| 137 | 58 | s32 | 1 if it goes away and leaves its content if Spyro is near at the first step, else 0 |
| 137 | 5C | s32 | Speed. The value 0 means 350 |
| 138 |  |  | The game has no code for this class, and does not use the data |
| 141 |  |  | The game has no code for this class, and does not use the data |
| 142 | 00 | Home | Start position |
| 142 | 28 | u32 | Offset of a path |
| 142 | 30 | s32 | 1 if it is 500 lower and waits until moby 34 is gone, else 0 |
| 142 | 34 | s32 | Number of a moby of class 134, or −1 if there is none |
| 142 | 38 | s32 | Angle at rest. The value −1 means the angle that the moby has in the file |
| 145 | 00 | s32 | 1 if it waits until Spyro is in a box, else 0 |
| 145 | 18 | s32 | Time between two shots, in 1/60 second |
| 145 | 1C | u32 | Offset of a path |
| 145 | 20 | s32 | 0, 7000, 12000 or 16000 in the files. The game does not use it |
| 145 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 145 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 145 | 58 | Box | Space that the code compares with the position of Spyro or of a moby |
| 147 | 00 | s32 | 1 if it waits until Spyro is in a box, else 0 |
| 147 | 04 | u32 | Offset of a path |
| 147 | 1C | s32 | Smallest angle of the gun, or 255 if there is none |
| 147 | 20 | s32 | Largest angle of the gun, or 255 if there is none |
| 147 | 28 | s32 | Turn speed of the gun and its first direction |
| 147 | 34 | Box | Space that the code compares with the position of Spyro or of a moby |
| 147 | 4C | Box | Space that the code compares with the position of Spyro or of a moby |
| 147 | 64 | Box | Space that the code compares with the position of Spyro or of a moby |
| 148 | 00 | s32 | 1 if it waits until Spyro is in a box, else 0 |
| 148 | 10 | Box | Space that the code compares with the position of Spyro or of a moby |
| 148 | 28 | u32 | Offset of a path |
| 148 | 2C | u32 | Offset of a path |
| 148 | 34 | s32 | Timer, in 1/60 second |
| 148 | 3C | u32 | Offset of a path |
| 148 | 40 | s32 | Distance for a throw |
| 148 | 44 | Box | Space that the code compares with the position of Spyro or of a moby |
| 148 | 5C | Box | Space that the code compares with the position of Spyro or of a moby |
| 149 |  |  | The game has no code for this class, and does not use the data |
| 150 | 00 | u32 | Offset of a path |
| 150 | 2C | s32 | 23 in the files. The game does not use it |
| 150 | 30 | s32 | 11 in the files. The game does not use it |
| 150 | 38 | s32 | 100 in the files. The game does not use it |
| 150 | 54 | s32 | 3. The game sets it to 0. The game does not use it |
| 154 | 04 | s32 | Behavior. See [Values](#values) |
| 157 | 00 | s32 | Animation that it starts after a hit |
| 159 | 00 | u32 | Offset of a path |
| 159 | 04 | s32 | Number of the thief, 0 or 1 |
| 159 | 20 | s32 | Point where it leaves the path when it runs up |
| 159 | 24 | s32 | The same when it runs down |
| 159 | 28 | Box | Space that the code compares with the position of Spyro or of a moby |
| 159 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 159 | 60 | s32 | Number of a moby of class 181 |
| 160 | 00 | Wander | How the moby walks around its home |
| 161 | 00 | u32 | Offset of a path |
| 161 | 04 | u32 | Offset of a path |
| 161 | 08 | u32 | Offset of a path |
| 161 | 0C | s32[2] | Numbers of mobys (class 159), the two thieves. The game does not use them |
| 161 | 24 | s32[6] | 70, 70, 60, 60, 80, 60 in the files. The game does not use them |
| 161 | 3C | s32[5] | 28 to 32 in the files. The game does not use them |
| 161 | 60 | s32 | Timer, in 1/60 second |
| 161 | 70 | Box | Space that the code compares with the position of Spyro or of a moby |
| 161 | 88 | Box | Space that the code compares with the position of Spyro or of a moby |
| 161 | A0 | Box | Space that the code compares with the position of Spyro or of a moby |
| 161 | B8 | s32 | −1 in the files. The game does not use it |
| 161 | BC | s32 | Number of a moby of class 181 |
| 161 | C0 | s32 | Number of a moby of class 13 |
| 161 | C8 | u32 | Offset of a path |
| 161 | D4 | s32 | Number of a moby of class 13 |
| 161 | D8 | s32 | Number of a moby of class 13 |
| 161 | DC | s32 | Number of a moby of class 13 |
| 162 | 00 | u32 | Offset of a path |
| 162 | 04 | u32 | Offset of a path |
| 162 | 08 | u32 | Offset of a path |
| 162 | 0C | u32 | Offset of a path |
| 162 | 10 | u32 | Offset of a path |
| 162 | 14 | s32 | Number of the present path, 0 to 3 |
| 162 | 18 | s32 | Bonus time |
| 162 | 40 | s32 | Speed on the path |
| 163 | 00 | s32 | Bonus time |
| 163 | 04 | s32 | Kind of the target: which counter of the speedway it adds to |
| 163 | 0C | Home | Start position |
| 165 | 00 | u32 | Offset of a path |
| 165 | 04 | s32 | Behavior |
| 165 | 28 | s32 | Number of a moby of class 165, or −1 if there is none |
| 166 | 00 | u32 | Offset of a path |
| 170 | 00 | s32 | Number of a moby of class 102 or 170, or −1 if there is none |
| 170 | 04 | s32 | Number of a moby of class 48, or −1 if there is none |
| 170 | 10 | s32 | 1 if it is active from the start, else 0 |
| 170 | 14 | s32 | 1 if it goes to moby 04, which throws it, else 0. The game sets it when the enemy before it, which has this moby in field 00, is thrown |
| 170 | 38 | u32 | Offset of a path |
| 170 | 3C | Box | Space that the code compares with the position of Spyro or of a moby |
| 170 | 54 | Box | Space that the code compares with the position of Spyro or of a moby |
| 170 | 6C | s32 | How it goes to the next point of the path when moby 04 is off: 0, 1 or 2 |
| 170 | 74 | s32 | Attack distance: (value + 6) × 1024 |
| 170 | 78 | s32 | Number of a moby (pole) |
| 170 | 7C | s32 | Number of a moby (guard) |
| 170 | 80 | s32 | Number of a moby (guard) |
| 170 | 84 | s32 | Number of guards |
| 170 | 88 | u32 | Offset of a shared word that is cleared when the enemy is gone |
| 170 | 8C | s32 | 0, 5 or 8, the same in the whole group. The game does not use it |
| 170 | 90 | s32 | Center of the guarded angles: it guards this angle ± 27. The value −1 means all angles |
| 171 | 00 | s32 | −1 in the files. The game does not use it |
| 172 |  |  | The game has no code for this class, and does not use the data |
| 174 | 00 | s32 | Number of a moby of class 173 |
| 177 | 00 | u32 | Offset of a path |
| 177 | 04 | s32 | 1 if it does not fly along path 00 first, else 0 |
| 177 | 30 | s32 | Number of a [ground animation](42-ground-animation.md): 0, 3 in the files |
| 177 | 34 | u32 | Offset of a path |
| 177 | 38 | u32 | Offset of a path |
| 177 | 3C | u32 | Offset of a path |
| 177 | 40 | u32 | Offset of a path |
| 179 | 00 | u32 | Offset of a path |
| 179 | 04 | s32 | Number of a moby of class 181 |
| 179 | 08 | s32 | Behavior. See [Values](#values) |
| 179 | 10 | s32 | Speed upward after a hit. The game sets it |
| 179 | 1C | s32 | Number of steps. The game sets it |
| 181 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 4 in the files |
| 181 | 08 | Box | Space that the code compares with the position of Spyro or of a moby |
| 181 | 24 | s32 | Number of a moby of class 159, 179 or 177 |
| 181 | 28 | s32 | Number of a moby of class 185 |
| 181 | 2C | s32 | Number of the hint of this key that was shown, or 0 if there is none |
| 184 | 00 | u32 | Offset of a path |
| 185 |  |  | The game has no code for this class |
| 185 | 00 | s32 | Number of a moby (class 181) |
| 186 | 00 | Home | Start position |
| 186 | 0C | u32 | Offset of a path |
| 186 | 14 | s32 | Behavior. See [Values](#values) |
| 186 | 30 | s32 | Distance to Spyro, in units of 1024 position units: 0, 24, 30 in the files |
| 187 | 00 | s32 | Number of a moby (class 416), the balloon |
| 188 | 00 | s32 | Number of a moby (class 416), the balloon |
| 189 | 00 | s32 | Number of a moby (class 416), the balloon |
| 190 | 00 | s32 | Number of a moby (class 416), the balloon |
| 191 | 00 | s32 | Number of a moby (class 416), the balloon |
| 192 | 00 | s32 | Number of a moby (class 416), the balloon |
| 193 | 00 | Wander | How the moby walks around its home |
| 194 | 00 | s32 | 0, 1 or 2 in the files. The game does not use it |
| 194 | 04 | s32 | 1 if the code puts it on the ground in each step, else 0 |
| 199 | 00 | s32 | Number of a moby of class 207 or 202 |
| 200 | 00 | s32 | Number of a moby of class 154 |
| 201 | 00 | s32 | Number of a moby of class 202 or 207 |
| 202 | 00 | s32 | Timer, in 1/60 second |
| 202 | 0C | s32 | Speed up or down |
| 202 | 10 | s32 | Number of a moby of class 201 or 199 |
| 203 | 00 | s32 | Time between two shots, in 1/60 second |
| 203 | 04 | s32 | Behavior. See [Values](#values) |
| 203 | 08 | s32 | 1 if it is active from the start, else 0 |
| 203 | 0C | u32 | Offset of a path |
| 203 | 18 | s32 | Number of a moby of class 136, or −1 if there is none |
| 203 | 20 | s32 | Start value of the timer at 14 when class 204 starts this soldier, in 1/60 second |
| 204 | 00 | u32 | Offset of a path |
| 204 | 04 | u32 | Offset of a path |
| 204 | 08 | u32 | Offset of a path |
| 204 | 0C | u32 | Offset of a path |
| 204 | 10 | u32 | Offset of a path |
| 204 | 14 | u32 | Offset of a path |
| 204 | 18 | u32 | Offset of a path |
| 204 | 1C | u32 | Offset of a path |
| 204 | 20 | s32[8] | Numbers of mobys (class 203), the soldiers, or −1 if there is none |
| 204 | 40 | Box[7] | One for each soldier and place |
| 204 | 110 | Box | Space that the code compares with the position of Spyro or of a moby |
| 204 | 134 | Box | Space that the code compares with the position of Spyro or of a moby |
| 204 | 14C | Box | Space that the code compares with the position of Spyro or of a moby |
| 205 | 00 | s32 | Number of a moby (a gem on the lamp), or −1 if there is none |
| 206 |  |  | The class has code, but its code does not use the data |
| 207 | 00 | s32 | Timer, in 1/60 second |
| 207 | 0C | s32 | Speed up or down |
| 207 | 10 | s32 | Number of a moby of class 199 or 201 |
| 211 | 00 | u32 | Offset of a path |
| 211 | 10 | s32 | Distance to Spyro, in units of 1024 position units: 0, 15, 17 in the files |
| 211 | 14 | s32 | Speed when it runs from Spyro |
| 211 | 18 | s32 | Speed when it goes back |
| 211 | 24 | s32 | First limit of the angle on the circle, or 255 if there is none |
| 211 | 28 | s32 | Second limit |
| 211 | 2C | s32 | Timer, in 1/60 second |
| 212 | 00 | u32 | Offset of a path |
| 212 | 14 | s32 | Speed when it runs from Spyro |
| 212 | 18 | s32 | Speed when it goes back |
| 212 | 24 | s32 | First limit of the angle on the circle, or 255 if there is none |
| 212 | 28 | s32 | Second limit |
| 212 | 2C | s32 | Timer, in 1/60 second |
| 213 | 00 | Home | Start position |
| 214 | 00 | Wander | How the moby walks around its home |
| 214 | 20 | u32 | Offset of a path |
| 214 | 24 | s32 | Behavior, 0 to 11 |
| 214 | 30 | Home | Start position |
| 214 | 44 | s32 | Number of a moby of class 225 |
| 214 | 48 | s32 | Number of a moby of class 214, or −1 if there is none |
| 214 | 4C | s32 | Timer, in 1/60 second |
| 214 | 64 | s32 | 1 if it does a special action once, else 0 |
| 214 | 68 | Box | Space that the code compares with the position of Spyro or of a moby |
| 216 | 00 | Wander | How the moby walks around its home |
| 216 | 20 | u32 | Offset of a path |
| 216 | 24 | s32 | Behavior, 0 to 11 |
| 216 | 2C | s32 | Timer, in 1/60 second |
| 216 | 30 | Home | Start position |
| 216 | 44 | s32 | Number of a moby of class 146, or −1 if there is none |
| 216 | 48 | s32 | Number of a moby. It is −1 in the files: there is none |
| 216 | 64 | s32 | 1 if it does a special action once, else 0 |
| 216 | 68 | Box | Space that the code compares with the position of Spyro or of a moby |
| 217 | 00 | s32 | Timer, in 1/60 second. It runs when Spyro has all 14000 gems of the game. Then the ending in entry 7 of the WAD starts |
| 218 | 08 | s32 | Number of a moby of class 85, 83 or 84 |
| 225 | 00 | s32 | Number of a moby of class 214 |
| 225 | 04 | s32 | Number of a moby (class 225), the next cannon, or −1 if there is none |
| 225 | 08 | s32 | Number of a moby (class 417), or −1 if there is none |
| 225 | 24 | s32 | Sound |
| 226 | 00 | u32 | Offset of a path |
| 226 | 04 | u32 | Offset of a path |
| 226 | 1C | s32 | Behavior. See [Values](#values) |
| 226 | 20 | s32 | 0 or 500 in the files. The game does not use it |
| 226 | 28 | s32 | Distance to Spyro, in units of 1024 position units: 5, 6 in the files |
| 226 | 2C | s32 | Point of the path where it attacks |
| 227 | 00 | Home | Start position |
| 227 | 28 | u32 | Offset of a path |
| 227 | 34 | s32 | Number of a moby. It is −1 in the files: there is none |
| 227 | 38 | s32 | Angle at rest. The value −1 means the angle that the moby has in the file |
| 229 | 18 | s32 | Number of a moby of class 226, or −1 if there is none |
| 229 | 28 | s32 | Distance to Spyro, in units of 1024 position units: 10, 14 in the files |
| 229 | 2C | u32 | Offset of a shared word |
| 230 | 04 | s32 | Angle at rest. The value −1 means the angle that the moby has in the file |
| 230 | 08 | Home | Start position |
| 230 | 14 | s32 | Distance to Spyro, in units of 1024 position units: 14, 16, 18, 24 in the files |
| 230 | 2C | s32 | Kind of the attack. The value −1 means a random kind for each attack |
| 230 | 30 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 231 | 14 | Home | Start position |
| 236 | 00 | Wander | How the moby walks around its home |
| 236 | 28 | u32 | Offset of a shared word. The game does not use it |
| 236 | 2C | s32 | Timer, in 1/60 second |
| 238 | 00 | Wander | How the moby walks around its home |
| 238 | 28 | u32 | Offset of a shared word. The game does not use it |
| 239 |  |  | The class has code, but its code does not use the data |
| 240 |  |  | The game has no code for this class |
| 240 | 00 | s32 | Number of a moby (a gem on the lamp), or −1 if there is none |
| 241 | 00 | Home | Start position |
| 241 | 20 | s32 | Time of the superflame that it gives, in 1/60 second. See [Values](#values) |
| 241 | 28 | u32 | Offset of a path |
| 241 | 34 | s32 | Number of a moby. It is −1 in the files: there is none |
| 241 | 38 | s32 | Angle at rest. The value −1 means the angle that the moby has in the file |
| 242 |  |  | The class has code, but its code does not use the data |
| 243 |  |  | The game has no code for this class, and does not use the data |
| 250 | 00 | s32[3] | Position of the camera |
| 250 | 0C | s32[3] | Angles of the camera, 4096 is one turn |
| 250 | 18 | s32 | Number of the dragon in the level: subfile 4 + number is its cutscene |
| 250 | 1C | s32 | Angle of the new start point of Spyro, if 20 is −1 |
| 250 | 20 | s32 | Number of a moby of class 331, 332 or 333 |
| 250 | 24 | s32 | −1 if the scene of the dragon follows. With another value the dragon only counts, without a scene |
| 250 | 28 | s32 | Direction from the dragon to the place of Spyro in the cutscene, 4096 is one turn |
| 250 | 2C | s32 | Distance from the dragon to this place |
| 250 | 30 | s32 | Angle of the dragon in the cutscene, 4096 is one turn |
| 250 | 34 | s32 | 1 if the player cannot skip the cutscene, else 0 |
| 250 | 38 | s32 | Number of the dragon in the whole game. Unique in the first five homeworlds. In the last one, some have the number of another dragon. The game does not use it |
| 250 | 3C | s32 | Sample rate of the speech |
| 250 | 40 | s32 | Time from the start of the cutscene to the start of the speech |
| 253 | 00 | Home | Start position |
| 253 | 0C | u32 | Offset of a path |
| 253 | 10 | s32 | Behavior, 0 to 5 |
| 253 | 14 | s32 | Angle at rest. The value −1 means the angle that the moby has in the file |
| 253 | 20 | s32 | Number of a moby of class 271 or 270, or −1 if there is none |
| 253 | 2C | s32 | Class 271 writes 10 or 14 here. The game does not use it |
| 253 | 38 | s32 | Distance to Spyro, in units of 1024 position units: 8, 12 in the files |
| 270 | 00 | u32 | Offset of a path |
| 270 | 04 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 8 in the files |
| 270 | 08 | s32 | Number of a moby of class 328, or −1 if there is none |
| 270 | 0C | s32 | Number of a moby of class 326 or 253, or −1 if there is none |
| 270 | 10 | s32 | Behavior. If the value is 2, it works together with moby 0C |
| 270 | 18 | s32 | Time between two attacks, in 1/60 second |
| 270 | 1C | s32 | Time after an attack, in 1/60 second |
| 270 | 20 | s32 | 1 if its attack distance is 3072 smaller while Spyro charges, else 0 |
| 270 | 28 | s32 | Distance to Spyro, in units of 1024 position units: −1, 4, 5, 8 in the files |
| 270 | 2C | s32 | Distance to Spyro, in units of 1024 position units: 0, 6, 10 in the files |
| 270 | 30 | s32 | 1 if the camera also turns to it while its ground animation is at rest, else 0 |
| 270 | 34 | s32 | Distance to Spyro, in units of 1024 position units: 0 to 8 in the files |
| 270 | 40 | s32 | 1 if the ground animation runs when it attacks, else 0 |
| 270 | 44 | s32 | 1 if it moves with the ground, else 0 |
| 270 | 4C | s32 | Timer, in 1/60 second |
| 271 | 00 | u32 | Offset of a path |
| 271 | 04 | Home | Start position |
| 271 | 10 | s32 | Angle at rest. The value −1 means the angle that the moby has in the file |
| 271 | 14 | s32 | Behavior, 0 to 10 |
| 271 | 24 | s32 | Number of a moby of class 271 or 253, or −1 if there is none |
| 271 | 28 | s32 | Number of a moby of class 253, or −1 if there is none |
| 271 | 34 | s32 | Side of Spyro to which it runs. See [Values](#values) |
| 271 | 3C | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 271 | 48 | s32 | Distance to Spyro, in units of 1024 position units: 11, 12 in the files |
| 283 | 00 | u32 | Offset of a path |
| 283 | 04 | s32 | 1 if it goes to the start of its path when it wakes up, else 0 |
| 283 | 0C | s32 | Angle that it goes around Spyro |
| 283 | 10 | s32 | Timer, in 1/60 second |
| 283 | 14 | s32 | First point of the path |
| 283 | 18 | s32 | Number of a moby of class 283, or −1 if there is none |
| 284 | 0C | s32 | Number of a moby of class 66 or 284 |
| 284 | 10 | s32 | Value for moby 0C: what the wizard does with it, 4 to 6 |
| 284 | 14 | Home | Start position |
| 285 | 08 | s32 | Number of a moby of class 66, or −1 if there is none |
| 285 | 0C | u32 | Offset of a path |
| 285 | 10 | s32 | Flags. See [Flags](#flags) |
| 285 | 14 | s32 | Angle at rest |
| 285 | 18 | s32 | Attack distance |
| 286 | 00 | s32 | Kind of the sound, 0 to 8 |
| 286 | 04 | s32 | Value for `sound_range` |
| 286 | 08 | u32 | Offset of a path |
| 286 | 0C | s32 | Timer, in 1/60 second |
| 286 | 14 | s32 | Speed on the path. The source goes to random points |
| 286 | 24 | s32 | Number of steps to the next move |
| 293 | 00 | s32 | Radius of the circle on which it runs |
| 293 | 04 | u32 | Offset of a path |
| 293 | 08 | u32 | Offset of a path |
| 293 | 18 | s32 | Number of a moby of class 100 |
| 293 | 20 | s32 | Timer, in 1/60 second |
| 293 | 28 | s32 | Distance where it starts |
| 293 | 34 | Box | Space that the code compares with the position of Spyro or of a moby |
| 293 | 4C | Box | Space that the code compares with the position of Spyro or of a moby |
| 294 | 00 | s32 | Radius of the circle on which it runs |
| 294 | 04 | u32 | Offset of a path |
| 294 | 08 | u32 | Offset of a path |
| 294 | 18 | s32 | Number of a moby of class 101 |
| 294 | 24 | s32 | Part of the chase. See [Values](#values) |
| 294 | 28 | s32 | Distance where it starts |
| 294 | 34 | Box | Space that the code compares with the position of Spyro or of a moby |
| 294 | 4C | Box | Space that the code compares with the position of Spyro or of a moby |
| 296 | 00 | s32 | Number of a moby of class 298 |
| 296 | 04 | s32 | Angle of its movement up and down |
| 296 | 08 | Home | Start position |
| 296 | 10 | s32 | Height |
| 296 | 14 | s32 | 1 if it does not move, else 0 |
| 298 | 00 | s32 | Number of a moby of class 296 |
| 298 | 04 | s32 | Speed |
| 298 | 0C | s32 | Angle of the speed |
| 299 | 00 | s32 | `bonus` of the [container](56-items.md#containers): seconds that the timer gets |
| 299 | 04 | s32 | `kind` of the [container](56-items.md#containers): which counter of the speedway it adds to |
| 299 | 08 | s32 | Always 128. The game does not use it |
| 300 | 00 | s32 | Height |
| 300 | 04 | s32 | Radius |
| 300 | 08 | s32 | Flags. See [Flags](#flags) |
| 300 | 10 | s32 | Number of a moby of class 250 or 83, or −1 if there is none |
| 301 | 00 | s32 | Number of a moby of class 303 or 302 |
| 302 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 0, 1, 2, 3 in the files |
| 302 | 04 | s32 | 1 if it moves with the ground, else 0 |
| 302 | 08 | u32 | Offset of a path |
| 302 | 0C | s32 | Number of a moby (class 301), or −1 if there is none |
| 302 | 10 | s32 | Number of the triangle of the [collision](60-collision.md) under it. If the value is −1, it is not known yet. The game sets it |
| 303 | 00 | u32 | Offset of a path |
| 303 | 10 | s32 | Number for the tornado that it makes |
| 305 | 00 | u32 | Offset of a path |
| 305 | 04 | u32 | Offset of a path |
| 305 | 08 | u32 | Offset of a path |
| 305 | 0C | u32 | Offset of a path |
| 305 | 10 | s32 | Flags. See [Flags](#flags) |
| 305 | 28 | s32 | 192 in the files. The game does not use it |
| 305 | 2C | s32 | Speed |
| 305 | 30 | s32 | Attack distance |
| 305 | 34 | s32 | −1 in the files. The game does not use it |
| 308 | 00 | u32 | Offset of a path |
| 308 | 04 | s32 | Bonus time |
| 308 | 08 | s32 | Kind of the target: which counter of the speedway it adds to |
| 308 | 2C | s32 | Speed on the path |
| 314 | 00 | u32 | Offset of a path |
| 314 | 04 | u32 | Offset of a path |
| 314 | 08 | s32[2] | Numbers of the points of path 00 where it stops, one after the other |
| 314 | 20 | s32 | Number of a moby of class 314 |
| 314 | 28 | s32 | Number of a moby of class 351, or −1 if there is none |
| 323 | 00 | s32 | Class of the animals |
| 323 | 08 | s32 | `interval` of the [respawner](56-items.md#respawner), in 1/60 second |
| 326 | 08 | s32 | Number of a moby of class 270, or −1 if there is none |
| 326 | 0C | u32 | Offset of a path |
| 326 | 10 | s32 | 1 if nothing hurts it, else 0 |
| 326 | 18 | s32 | Attack distance |
| 326 | 30 | s32 | Time between two attacks, in 1/60 second |
| 328 | 00 | s32 | Number of the triangle of the [collision](60-collision.md) under it. If the value is −1, it is not known yet. The game sets it |
| 332 |  |  | The class has code, but its code does not use the data |
| 335 | 00 | u32 | Offset of a path |
| 335 | 08 | Home | Start position |
| 335 | 20 | s32 | 1900, 2200 or 3000 in the files. The game does not use it |
| 335 | 24 | s32 | Number of a moby (class 349), or −1 if there is none. The game does not use it |
| 335 | 28 | s32 | −1 in the files. The game does not use it |
| 335 | 30 | s32 | Hits that it takes before it goes |
| 335 | 34 | s32 | Angle at rest. The value −1 means the angle that the moby has in the file |
| 335 | 38 | s32 | 0 or 1. The game sets it to 0. The game does not use it |
| 335 | 3C | s32 | 0 or 1 in the files. The game does not use it |
| 335 | 40 | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 335 | 44 | s32 | 140, 158 or 257 in the files. The game does not use it |
| 336 |  |  | The class has code, but its code does not use the data |
| 339 | 08 | u32 | Offset of a path |
| 339 | 0C | s32 | 3 in the files. The game does not use it |
| 339 | 10 | s32 | Number of a moby of class 351 |
| 339 | 14 | s32 | Number of a moby (class 351), the first of a list. The moby takes the content of all of them. The first word of each one is the number of the next moby. If the value is −1, the list ends |
| 340 | 00 | s32 | Plane of the ring: s32[3] normal, 1024 = 1 |
| 340 | 0C | s32 | Distance of the plane. (normal × position) / 1024 + distance = 0 |
| 340 | 14 | s32 | Bonus time |
| 342 |  |  | The class has code, but its code does not use the data |
| 348 |  |  | The game has no code for this class |
| 348 | 08 | u32 | Offset of a path |
| 348 | 0C | s32 | 3 in the files. The game does not use it |
| 351 |  |  | The game has no code for this class, and does not use the data |
| 353 | 00 | s32 | Plane of the arch: s32[3] normal, 1024 = 1 |
| 353 | 0C | s32 | Distance of the plane |
| 353 | 14 | s32 | Bonus time |
| 353 | 18 | s32 | Kind of the target: which counter of the speedway it adds to |
| 354 |  |  | The game has no code for this class, and does not use the data |
| 355 |  |  | The game has no code for this class, and does not use the data |
| 356 |  |  | The game has no code for this class, and does not use the data |
| 358 | 00 | s32 | Time limit, in 1/60 second |
| 358 | 74 | s32[4] | Classes of the four icons at the edge of the screen |
| 358 | 84 | u8[4][4] | Colors of the four icons. Byte 3 is always 10 |
| 370 | 18 | s32 | Distance to Spyro, in units of 1024 position units: 0, 11 in the files |
| 370 | 28 | s32 | Number of a moby of class 370, or −1 if there is none |
| 370 | 2C | s32 | Number of a moby of class 372 |
| 370 | 30 | s32 | 1 if it goes along path 34 first, else 0 |
| 370 | 34 | u32 | Offset of a path |
| 370 | 38 | s32 | Timer, in 1/60 second |
| 370 | 3C | u32 | Offset of a path |
| 370 | 40 | Box | Space that the code compares with the position of Spyro or of a moby |
| 370 | 58 | Box | Space that the code compares with the position of Spyro or of a moby |
| 371 | 14 | s32 | −1 in the files. The game does not use it |
| 371 | 20 | u32 | Offset of a path |
| 371 | 24 | u32 | Offset of a path |
| 371 | 2C | s32 | 6 in the files. The game does not use it |
| 371 | 30 | s32 | 10 in the files. The game does not use it |
| 371 | 3C | s32 | Number of a moby of class 351 |
| 372 | 18 | s32 | Number of a moby of class 370, or −1 if there is none |
| 372 | 28 | s32 | Distance to Spyro, in units of 1024 position units: 12 to 16 in the files |
| 372 | 2C | s32 | Timer, in 1/60 second |
| 391 | 00 | s32 | Number of the triangle of the [collision](60-collision.md) under it. If the value is −1, it is not known yet. The game sets it |
| 395 | 00 | u32 | Offset of a path |
| 395 | 08 | u8[4] | Bytes 2 and 3: random turn after a hit. The game sets it |
| 395 | 0C | s32 | Distance from the center of path 00 when it circles |
| 395 | 10 | s32 | Number of a moby of class 23 |
| 395 | 14 | Home | Start position |
| 397 | 00 | s32 | Kind of the target: which counter of the speedway it adds to |
| 397 | 04 | s32 | Bonus time |
| 397 | 08 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 7 in the files |
| 398 | 00 | u32 | Offset of a path |
| 398 | 10 | s32 | 0 or 1 in the files. The game does not use it |
| 398 | 14 | s32 | Angle of Spyro behind the portal |
| 398 | 18 | s32 | Number of a sky effect, or −1 if there is none |
| 402 | 00 | s32 | Number of a moby of class 401 |
| 402 | 14 | u32 | Offset of a path |
| 402 | 18 | s32 | `start` of the [rocket](56-items.md#rocket-s1-class-402) |
| 403 | 00 | s32 | Behavior. See [Values](#values) |
| 403 | 04 | u32 | Offset of a path |
| 403 | 18 | s32 | Timer, in 1/60 second |
| 407 | 00 | u32 | Offset of a path |
| 407 | 04 | s32 | Speed on the path |
| 408 | 00 | u32 | Offset of a path |
| 408 | 04 | s32 | Speed on the path |
| 412 | 00 | Wander | How the moby walks around its home |
| 412 | 20 | s32 | Timer, in 1/60 second |
| 413 | 00 | Wander | How the moby walks around its home |
| 413 | 28 | s32 | Timer, in 1/60 second |
| 416 | 00 | s32 | Height at rest. The code sets it at the start |
| 417 | 00 | s32 | Behavior. See [Values](#values) |
| 417 | 04 | s32 | 0 or −1 in the files. The game does not use it |
| 421 | 14 | s32 | `follow` of the [container](56-items.md#containers) |
| 453 | 00 | Home | Start position |
| 453 | 0C | u32 | Offset of a path |
| 453 | 20 | s32 | Number of a moby. It is −1 in the files: there is none |
| 453 | 24 | s32 | Number of a moby. It is −1 in the files: there is none |
| 453 | 28 | s32 | −1 in the files. The game does not use it |
| 453 | 2C | Box | Space that the code compares with the position of Spyro or of a moby |
| 461 | 00 | s32 | Number of a [ground animation](42-ground-animation.md): 0 to 8 in the files |
| 461 | 04 | s32 | Timer, in 1/60 second |
| 461 | 20 | s32 | Time between two shocks, in 1/60 second |
| 466 | 00 | Home | Start position |
| 466 | 0C | u32 | Offset of a path |
| 466 | 1C | s32 | 1 if it runs once along path 0C when Spyro is near, into the trap of the gnorc 20, and starts him, else 0 |
| 466 | 20 | s32 | Number of a moby of class 466 or 28, or −1 if there is none |
| 466 | 24 | s32 | Number of a moby of class 35, or −1 if there is none |
| 466 | 28 | s32 | Number of the electric floor of class 461 that shocks it while it is in box 2C, or −1 if there is none |
| 466 | 2C | Box | Space that the code compares with the position of Spyro or of a moby |
| 467 | 00 | s32 | Behavior |
| 467 | 04 | u32 | Offset of a path |
| 467 | 08 | s32 | Distance to Spyro, in units of 1024 position units: 0 to 14 in the files |
| 467 | 28 | s32 | 1 if it is active from the start, else 0 |
| 475 |  |  | The class has code, but its code does not use the data |
| 476 | 00 | u32 | Offset of a path |
| 476 | 08 | Home | Start position |
| 476 | 2C | u32 | Offset of a shared word: only one moby with the same word attacks at a time |
| 484 |  |  | The game has no code for this class, and does not use the data |
| 485 |  |  | The game has no code for this class, and does not use the data |
| 486 |  |  | The game has no code for this class, and does not use the data |
| 487 |  |  | The class has code, but its code does not use the data |
| 495 | 04 | Home | Start position |
| 495 | 14 | u32 | Offset of a path |
| 495 | 24 | s32 | Place between two points of path 14, set by the game |
| 495 | 30 | u32 | Offset of a path |
| 495 | 34 | u32 | Offset of a path |
| 495 | 38 | u32 | Offset of a path |
| 495 | 3C | u32 | Offset of a path |
| 495 | 40 | u32 | Offset of a path |
| 495 | 54 | s32 | 120 in the files. The game does not use it |
| 495 | 64 | s32 | Number of a moby of class 351 |
| 495 | 74 | Box | Space that the code compares with the position of Spyro or of a moby |
| 497 | 00 | s32 | Number, 1 to 5. Animation 10 is this number + 2. The game does not use it |
| 497 | 04 | Home | Start position |
| 497 | 10 | s32 | Number of a [ground animation](42-ground-animation.md): 3, 4, 5, 7 in the files |
| 497 | 14 | s32 | Timer, in 1/60 second |
| 497 | 18 | s32 | Time between two movements of the ground, in 1/60 second |
| 497 | 1C | s32 | Number of a moby (class 495). The game does not use it |
| 497 | 24 | s32 | 2 in the files. The game does not use it |
| 497 | 30 | s32 | Number of a moby (class 328), where its particles start |
| 501 |  |  | The game has no code for this class, and does not use the data |
| 503 |  |  | The game has no code for this class, and does not use the data |
| 504 |  |  | The game has no code for this class, and does not use the data |

## Values

| Class | Offset | Value | Description |
|---|---|---|---|
| 35 | 00 | 0 | Usual |
| 35 | 00 | 1 | It attacks when Spyro is in box 30 or in the range |
| 35 | 00 | 2 | It goes for moby 28 |
| 36 | 10 | 1 | The path is a circle |
| 36 | 10 | 0 | It turns around at both ends of the path |
| 45, 46 | 04 | 1 | It attacks |
| 45, 46 | 04 | 0 | It only stands |
| 62 | 24 | 0 | It stays at its home and turns to Spyro |
| 62 | 24 | 1 | It goes along path 1C |
| 92, 130 | 10 | 1 | It uses the animations 0 to 3, and a charge has no effect |
| 92, 130 | 10 | 0 | It uses the animations 4 to 7. A shot of the cannon changes the form |
| 122 | 00 | 0 | It switches by itself, with timer 04 |
| 122 | 00 | 1 | It does not switch by itself |
| 137 | 00 | 0 | It stays at home |
| 137 | 00 | 1, 3 | It follows path 18 |
| 137 | 00 | 2 | It waits |
| 154 | 04 | 0 | It makes a moby of class 202 |
| 154 | 04 | 1 | It makes a moby of class 207 |
| 179 | 08 | 0 | It chooses the direction on path 00 by the place of Spyro |
| 179 | 08 | 1 | It runs away from Spyro, and faster when he is near |
| 186 | 14 | 1 | It stands and shoots |
| 186 | 14 | 0 | It also walks |
| 203 | 04 | 1 | It shoots along the path |
| 203 | 04 | 0 | It shoots at Spyro |
| 226 | 1C | 0 | It does not use a path |
| 226 | 1C | 1 | It goes along path 04 |
| 226 | 1C | 2 | It goes along path 00 |
| 241 | 20 | 0 | The time is 900 (15 seconds) |
| 241 | 20 | 2 | The time is 780 (13 seconds) |
| 241 | 20 | 1, 3 | The time is 155520000, so the superflame does not end. With the value 3 the moby sees Spyro from a distance of 3400, else from 2700 |
| 271 | 34 | 0 | It runs straight to Spyro |
| 271 | 34 | 1 | It runs to the angle −64 |
| 271 | 34 | 2 | It runs to the angle +64. With a second enemy, the game gives each one another side |
| 294 | 24 | 0 | It starts groups 0 and 1 |
| 294 | 24 | 1 | It starts group 2 |
| 403 | 00 | 0 | It jumps along the path |
| 403 | 00 | 1 | It stays at its place |
| 417 | 00 | 1 | It drops gems and pieces when it breaks |
| 417 | 00 | 0 | It only goes away |

## Flags

A field can have more than one flag.

| Class | Offset | Flag | Description |
|---|---|---|---|
| 92, 130 | 34 | 1 | It sleeps until its group wakes up |
| 92, 130 | 34 | 2 | It wakes up when Spyro is closer than 48 |
| 92, 130 | 34 | 4 | It does not leave its place |
| 100, 102 | 28 | 1 | It waits until Spyro is in box 4C or 64 |
| 100, 102 | 28 | 2 | The boxes select its half of the path |
| 134 | 0C | 1 | It waits until Spyro is in box 10 |
| 134 | 0C | 2 | It starts moby 38 when it goes |
| 285 | 10 | 1 | It is ready to attack |
| 285 | 10 | 2 | It goes along its path to the gnorcs of class 66 |
| 285 | 10 | 4 | It has reached the end of the path |
| 285 | 10 | 8 | It does not attack from its place |
| 300 | 08 | 1 | It has other colors |
| 300 | 08 | 2 | It is off until Spyro comes near |
| 300 | 08 | 4 | It goes off again when Spyro has left it |
| 300 | 08 | 8 | It appears when moby 10 is gone or used |
| 305 | 10 | 1, 2 | These flags select the paths that it uses |
| 305 | 10 | 4 | It is at the end of path 04 |
| 305 | 10 | 20 | It goes to point 0 of path 00 again and again |

## Unknown

See [Appendix D](D-unknown.md#moby-data).
