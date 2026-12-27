# Appendix F2: Object data of Spyro 2

The fields of the [object data](55-objects.md#object-data) for each class. The names of the blocks and types are in
[Behavior of objects](58-behavior.md). The type comes from the code of the class, the values in parentheses from all files.

- Bold: the offset. "×" and "distance" are in position units. A box or an object that is named by a number is the field at this offset.
- "sound": the number of a sound that the object plays, −1 in the file. The game writes it.
- "Not known" has the offsets of fields with values that the code of the class does not use directly. They can belong to a block in front of them.
- "No code uses the data": the class has values, but no code reads them.
- "Its code does not use the data": the class has code, but it never reads the block. Many of these objects share the block of another class,
  for example 32 the block of class 374, and 65 and 115 the block of class 49.
- "No code uses it": the field has this value in the files, but no code of the level reads it.
- "The class has no code": the class does nothing itself. Other objects use its fields, or the values show the meaning.
- Classes without a value in their data are not in the table. All offsets are hexadecimal.
- [Gems, containers and eggs](56-items.md) has more about the classes of these objects.
- The names of the classes are in [Appendix E](E-classes.md#spyro-2).

| Class | Objects | Fields | Not known |
|---|---|---|---|
| 1 | 1669 | **10** angles on the ground; **14** u8[1] 1: it has touched steep ground and cannot land before it bounces. Set by the game |  |
| 3 | 23 | **00** class of the animals that it brings back; **08** time between two checks |  |
| 7 | 174 | **00** first number of the common sound; **04** last number. The game takes a number between them. 0: only the first; **08** shortest time between two sounds; **0C** longest time between two sounds; **14** object (-1); **1C** sound; **20** Path |  |
| 17 | 6 | **00** 1: the game must set the start values. Then it is 0; **04** object (class 105) at which it hangs |  |
| 21 | 10 | **10** Home |  |
| 23 | 1 | **00** object (class 21); **04** object (class 21); **0C** Path |  |
| 26 | 4 | **00** Path; **28** behavior. 2: it attacks only when Spyro is in box 30; **2C** 1: it still has to be counted; **30** Box |  |
| 30 | 3 | **00** Box, empty in the files; **18** timer; **1C** object (-1) |  |
| 31 | 3 | **00** Box; **1C** object (class 487) |  |
| 32 | 50 | Its code does not use the data |  |
| 33 | 2 | **00** field of class 35, which shares the block. No code uses it; **04** Path; **18** s32[3] field of class 35; **2C** field of class 35 |  |
| 35 | 1 | **00** object (class 403); **04** Path; **18** Home; **2C** angle at rest |  |
| 38 | 12 | **0C** Path; **10** behavior. 4: it flies in a different way; **14** object (class 57); **20** timer; **24** point of the path at which it stays in the air when Spyro is farther than 8000. At other points it lands. −1: none; **28** present point of the path; **30** height above the ground; **34** 1: it waits for timer 20 |  |
| 40 | 8 | **10** distance that its attack has reached. It grows to 6500. −1: no attack; **20** Path; **24** object (class 40, 57, 122); **28** behavior. 3: it guards object 24; **2C** Path; **30** Path; **34** Box; **4C** Box; **6C** Box |  |
| 42 | 1 | **00** Wander; **14** object (class 21); **18** object (class 21); **1C** sound; **24** Path |  |
| 43 | 1 | **00** Wander |  |
| 44 | 14 | **0C** object (class 48); **14** distance to Spyro at which it starts. 0: at once; **18** timer; **20** timer; **24** s16[1] distance to Spyro at which it leaves its place. 0: never; **28** object (class 91); **2C** Path |  |
| 46 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 47 | 12 | **0C** 99: it waits for object 68. 1: it turns to Spyro; **14** Path; **18** object[3] (class 53), the switches that it goes to. −1: none; **40** Home; **50** object (class 92); **58** pointer to a shared counter; **60** object (class 49). −1: none. No code uses it; **64** object (class 47); **68** object (class 52); **6C** 1: it attacks |  |
| 48 | 8 | **10** Path; **20** Home; **2C** object (class 44); **38** 0, 700 or 2400. No code uses it; **3C** highest speed; **50** sound |  |
| 49 | 6 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **34** object (class 92). −1: none. No code uses it; **38** object (class 47, 1024); **3C** object (class 47); **40** Path; **44** object (class 52); **50** Box; **68** Box; **80** Box; **98** Path |  |
| 50 | 4 | **00** object (class 50); **04** Path |  |
| 51 | 9 | No code uses the data |  |
| 52 | 8 | **00** Home; **30** Path |  |
| 53 | 8 | **00** Path; **04** Path; **08** Path; **0C** 2. No code uses it; **18** object (class 92). No code uses it; **1C** object[5] (class 64), the lightning that it switches on; **30** animation (11 to 22) |  |
| 55 | 12 | **00** Path; **04** point of the path of object 14 at which it starts; **14** object (class 81); **18** distance to object 14, in points |  |
| 56 | 6 | **08** number of the present box, 0 or 1. −1: none; **0C** animation[2], one for each box; **14** Box[2], where Spyro can turn it on; **48** object[2], one for each box; **54** object[2], switched on together with the box. −1: none |  |
| 57 | 18 | **00** Home; **10** behavior; **14** Path; **18** object (class 73, 40, 38); **4C** 2: it exists only in one state of the level |  |
| 59 | 32 | No code uses the data |  |
| 60 | 8 | **00** sound |  |
| 62 | 6 | **00** animation (6 to 16); **04** timer; **08** number of steps; **0C** s32[2] time to the next step, for each step; **2C** last frame of its animation |  |
| 64 | 8 | No code uses the data |  |
| 65 | 4 | Its code does not use the data |  |
| 69 | 8 | **00** Path; **0C** speed of what it throws |  |
| 72 | 1 | **00** Path |  |
| 73 | 16 | **00** Home; **18** Path; **30** start value of timer 34, when its group starts; **44** object (class 57); **4C** start value of timer 50, when its group starts; **54** Path; **5C** shared word: only one object with the same word attacks at a time; **60** direction from it to the camera while it holds Spyro, added to its own angle; **64** 2: it exists only in one state of the level; **74** distance from it to this camera |  |
| 74 | 1 | **00** first number of the common sound. The layout of class 7; its code does not use it; **08** shortest time between two sounds; **0C** longest time between two sounds; **14** object that carries the sound. −1: none; **1C** sound |  |
| 77 | 3 | **1C** lowest speed |  |
| 78 | 8 | **0C** u8[4] byte 3: timer; **10** attack distance; **14** Home; **20** shared word: only one object with the same word attacks at a time |  |
| 79 | 12 | **0C** object[3] that it watches. It acts when the state of one of them is not 0. −1: none; **18** number of objects at 0C; **28** attack distance; **2C** object (class 79); **30** 1: it can shoot; **34** timer |  |
| 80 | 18 | **0C** Home; **20** angle at rest; **24** behavior; **28** Path; **30** object[2] that it watches. It acts when their state is 50; **38** number of objects at 30; **44** timer; **5C** sound |  |
| 81 | 1 | **00** pointer; **24** sound |  |
| 83 | 1 | Its code does not use the data |  |
| 89 | 8 | **0C** Path; **14** kind of the attack, 1 or 2; **18** −1 or 53. No code uses it |  |
| 90 | 3 | **00** Home |  |
| 91 | 6 | **10** height between two parts; **14** sound; **18** 1: it runs from the start |  |
| 92 | 1 | **00** number of lamps that must be on. Then the lightning starts after 600 to 1200 ticks; **10** animation (13) |  |
| 94 | 1 | **00** Path; **04** Path; **08** Path; **0C** Path; **18** sound; **28** object[3] (class 90); **38** pointer to the list of areas where it can walk; **3C** Fence; **40** Fence; **44** Fence; **48** Fence; **4C** Fence; **50** Fence; **54** Path; **58** Path; **5C** object (class 198) |  |
| 95 | 16 | **00** number of its color and animation; **04** Path; **08** object (class 95); **10** shared word: only one object with the same word attacks at a time; **14** Home |  |
| 96 | 19 | **00** 1: only one kind of attack hurts it; **04** shared word: only one object with the same word attacks at a time; **0C** Home; **30** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 97 | 10 | **00** Dialogue; **14** pointer; **18** Path; **1C** Path; **28** object (class 79, 97); **2C** object (class 97); **40** object (class 153, 147); **48** Box; **60** pointer to the movement after a hit: s8[2] angles for each second frame; **78** group that must be gone first. −1: none; **7C** pointer to a shared counter; **84** kind of its work. 0: none. 1: it turns to object 40. 2: it jumps on object 28 and stays there. 3: as 2, then it waits until Spyro is in box 48 and jumps on object 40 |  |
| 98 | 4 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** Path; **34** Path; **3C** animation (-1, 0); **40** object (class 102); **48** Path; **4C** Path |  |
| 100 | 8 | **04** timer; **08** pointer to a shared word. The hat writes 1 |  |
| 102 | 1 | **00** Path; **04** Path; **50** pointer to its sounds, 8 bytes each; **54** pointer to its animations, 6 bytes each |  |
| 103 | 1 | **0C** object (class 89) |  |
| 105 | 9 | **00** not −1: it carries an object of class 106 |  |
| 113 | 7 | **10** u16[1] flags of the state; **12** u16[1] number of the orb: the bit in the orbs of the level |  |
| 114 | 3 | **00** place in its movement up and down, 256 is one turn; **0C** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 115 | 4 | Its code does not use the data |  |
| 117 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 118 | 5 | **00** Path; **14** point of path 18 to which it goes; **18** Path |  |
| 119 | 8 | **00** Dialogue; **20** pointer; **24** pointer; **28** animation (-1 to 6); **2C** Path; **30** Home; **3C** timer; **40** −1. No code uses it; **44** object (class 1034); **48** number of its price; **4C** s16[2] portal that opens at the end, and its new `range`. −1: none |  |
| 121 | 1 | **00** sound |  |
| 122 | 7 | **00** Wander; **14** timer |  |
| 123 | 3 | **00** number of the button: its bit; **04** Path; **0C** object (class 77); **10** object (class 65) |  |
| 124 | 1 | **00** Path |  |
| 125 | 5 | **08** sound |  |
| 127 | 12 | **00** Wander; **14** timer; **24** shared word: only one object with the same word attacks at a time |  |
| 128 | 190 | **00** object (class 203, 206, 202); **04** Home; **14** pointer |  |
| 133 | 4 | **00** Dialogue; **1C** pointer; **20** number of times that the rest animation still runs; **24** Path |  |
| 134 | 17 | **04** Home; **24** object (class 141); **30** Path; **44** object (class 137); **48** −1. No code uses it |  |
| 136 | 6 | **00** Wander; **14** timer; **24** object (class 138); **28** angle at rest |  |
| 137 | 1 | **00** Dialogue; **38** Path; **3C** object[7] (class 134), the Earthshapers, one after the other; **5C** Path; **64** number of the present object of 3C. −1: before the first; **74** object (class 276) |  |
| 138 | 6 | **00** Dialogue; **20** pointer to the number of satyrs that are free; **24** Path; **30** number of the camera path; **34** object[6] (class 443). No code uses them |  |
| 139 | 1 | **00** object (class 92); **04** Path; **0C** sound; **10** object (class 49) |  |
| 140 | 16 | **10** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 141 | 1 | **00** Dialogue; **24** Path; **28** object (class 137); **2C** Path; **38** Path; **3C** Path |  |
| 142 | 1 | No code uses the data |  |
| 143 | 1 | **00** 1: Spyro has had no hit in this fight; **04** object[7] (class 445), the places between which it goes; **20** number of the present place; **24** pointer; **40** sound; **60** pointer; **64** pointer; **68** pointer; **6C** pointer; **70** pointer; **74** pointer; **78** pointer; **7C** pointer; **80** pointer; **84** pointer; **88** pointer; **8C** pointer; **90** pointer; **94** pointer; **98** pointer; **9C** pointer; **A0** pointer; **A4** pointer; **A8** pointer; **AC** pointer; **B0** pointer; **B4** pointer; **B8** pointer; **BC** pointer; **C0** pointer; **C8** u8[8] [texture](40-textures.md) of a beam, 8 bytes; **D0** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 145 | 9 | **14** sound |  |
| 147 | 1 | **00** pointer; **04** animation[4]. The first ones start together when the ball is at the end of its path; **14** number of the animations that it uses; **18** 137. No code uses it; **20** object (class 142); **24** sound; **28** object (class 443); **2C** object (class 198) |  |
| 153 | 1 | **00** animation (5) |  |
| 155 | 14 | **00** Wander; **14** timer; **24** behavior; **2C** Path; **30** object (class 321); **34** Path; **38** attack distance; **3C** timer; **40** pointer to places on the model: s32[3] for each one |  |
| 156 | 10 | **00** angle on the circle; **04** Path; **08** pointer to the angle of the circle that a group shares; **0C** shared word: only one object with the same word attacks at a time; **1C** s16[2] the second: distance that it moves in each frame of an attack; **20** radius of the circle |  |
| 160 | 1 | **04** object (class 329); **08** sound |  |
| 161 | 9 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** Wander; **3C** object (class 321); **40** object (class 172); **44** Path; **48** Path; **60** object (class 351, 353, 352); **68** object (class 164); **6C** number, 0 to 6. No code uses it |  |
| 163 | 5 | **00** Path; **04** timer; **14** Box; **2C** object (class 321); **40** object[3], other targets. It changes between them. −1: none; **4C** number of objects at 40; **50** timer; **54** attack distance |  |
| 164 | 1 | **00** Dialogue; **24** pointer; **28** object (class 337); **2C** Path; **30** Path |  |
| 165 | 22 | **00** pointer that the game sets: with the substate 99 it takes the `hits` of this object; **04** the class does not use it |  |
| 166 | 5 | **00** Wander; **14** timer |  |
| 167 | 1 | **00** object (class 379); **08** sound |  |
| 168 | 8 | **00** Wander; **14** timer; **24** object (class 321, 334) |  |
| 172 | 1 | **00** Wander; **14** object (class 161); **18** object (class 334); **1C** timer; **20** object[30] all pieces of the doors (class 338). −1: none. No code uses them |  |
| 174 | 1 | **00** Dialogue; **24** pointer; **30** −1. No code uses it |  |
| 175 | 6 | **0C** Path; **14** sound; **18** object (class 176); **1C** timer; **20** 1: it waits for object 18 |  |
| 176 | 5 | **14** Path |  |
| 177 | 6 | **10** Path; **14** Home |  |
| 178 | 3 | **00** s16[2] 1: it has started; its number, 1 to 3; **04** Path; **0C** object (class 182). No code uses it; **10** object[4] (class 188), the plates that it steps on; **24** timer; **2C** Wander; **40** u8[4] its color; **44** Box |  |
| 179 | 21 | **0C** timer; **10** sound; **18** Wander; **2C** object (class 186) |  |
| 181 | 5 | **04** Path; **08** Path; **0C** pointer to the list of areas where it can walk; **10** Fence; **20** number of the areas; **2C** Home; **3C** timer; **40** 0 or 1. No code uses it |  |
| 182 | 4 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** Path; **2C** object (class 462) |  |
| 183 | 7 | **00** Wander; **14** timer; **28** 1: the big kind. A charge does not hurt it and it does not run from Spyro |  |
| 185 | 6 | No code uses the data |  |
| 186 | 7 | **00** pointer |  |
| 187 | 1 | **00** Dialogue; **28** pointer; **2C** pointer; **30** object (class 293); **34** Path; **38** Path; **3C** pointer to its throws: s16[2] each, point of path 34 and time; **40** u8[2] number of throws of round 1 and 2; **4C** Box; **64** Box; **7C** Path; **84** Path; **88** Path; **8C** Fence; **90** Path; **98** Box |  |
| 188 | 4 | **00** animation (0, 1, 2, 3); **04** object[3], they hold the plate down. −1: none; **10** number of objects at 04; **18** state; **1C** Path; **20** kind. 0: it goes up again |  |
| 189 | 4 | **00** Home; **0C** object (class 189); **24** sound |  |
| 190 | 4 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** object (class 270, 493); **2C** number of times that the rest animation still runs; **30** object (class 192); **40** number of the camera path; **44** animation (-1, 8); **48** 1: it starts its story by itself; **4C** object (class 443) |  |
| 191 | 11 | **04** timer; **14** Path; **18** object (class 259); **1C** when Spyro is closer than this, but not closer than 4097, it runs along path 14 |  |
| 192 | 9 | **0C** pointer to the shared radius of the circle; **14** object (class 192); **18** object[5] (class 191), its targets. −1: end of the list; **34** Path; **38** Path; **3C** path that it flies now; **40** Box |  |
| 195 | 1 | **00** Dialogue; **30** Path |  |
| 196 | 7 | **00** Wander; **24** number of the calf; **28** Path; **2C** 1: it still has to be counted; **34** Box; **4C** Path; **50** number of its present place. −1: none |  |
| 197 | 2 | **00** Dialogue; **2C** number of times that the rest animation still runs; **34** 1: at the start the game sets byte 02 (the present text) back to 0, but not if it is 4 |  |
| 198 | 3 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **34** object (class 464, 94, 142); **3C** pointer to places: camera, target and Spyro |  |
| 199 | 10 | **00** 0: it turns to Spyro; **08** 0 or 372. No code uses it; **0C** object (class 493, 301) |  |
| 201 | 250 | **10** 1: it stays on moving ground; **18** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 202 | 5 | **10** 1: it stays on moving ground; **18** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 203 | 20 | **10** 1: it stays on moving ground; **18** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 204 | 6 | **00** object (class 203); **04** Path; **1C** 1: it flies along path 04; **20** sound |  |
| 205 | 6 | Its code does not use the data |  |
| 206 | 4 | **00** Path |  |
| 207 | 26 | **18** sound; **1C** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 209 | 50 | **00** object. The bottle moves if there is no object or if the state of the object is not 0. −1: none |  |
| 254 | 1 | **00** Dialogue; **24** object (class 267) |  |
| 258 | 2 | **04** Path |  |
| 259 | 8 | **00** Wander; **14** timer; **24** Path; **2C** object (class 191) |  |
| 263 | 11 | **00** Wander; **1C** Path |  |
| 264 | 3 | **00** Path; **04** flags 0x100, 0x200: the way of the cart is open; **14** Path; **18** speed when Spyro is nearer than 4000. From 190 it runs, below it walks; **1C** speed at which it goes to a point of its path |  |
| 265 | 5 | **00** Wander; **20** Path; **3C** pointer to places on the model: s32[3] for each one |  |
| 267 | 1 | **08** sound |  |
| 268 | 2 | **00** path of the cart; **04** point of path 00 that it changes; **08** value for this point. The switch adds 0x100 |  |
| 269 | 4 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** object[4] (class 378), the robots that Spyro must defeat; **40** object (class 460); **44** object (class 1024); **48** object (class 1024); **4C** object (class 641); **50** Path |  |
| 270 | 6 | **10** object (class 190); **14** angle of the barrel, 0 to 120; **18** sound |  |
| 271 | 6 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** pointer; **3C** pointer; **40** pointer; **44** pointer; **48** pointer; **4C** pointer; **50** pointer; **54** pointer; **5C** object (class 1027, 282, 279); **60** object (class 279); **64** object (class 275); **70** Path; **74** Box; **8C** object (class 1024) |  |
| 272 | 40 | **00** Dialogue; **14** pointer; **18** u8[4] byte 0: 1: she has not started. Byte 2: 1: she waits at this place to talk to Spyro. The game sets it to 0 when she has talked; **1C** u8[1] angle of Spyro when he comes back at this place. 0: the angle of Zoe + 128 |  |
| 273 | 8 | **00** object (class 273); **10** timer; **14** attack distance; **18** Home; **24** shared word: only one object with the same word attacks at a time |  |
| 275 | 1 | **00** Path; **04** object (class 279); **2C** Home |  |
| 276 | 1 | **00** first number of the common sound. The layout of class 7; its code does not use it; **08** shortest time between two sounds; **0C** longest time between two sounds; **14** object that carries the sound. −1: none; **1C** sound |  |
| 278 | 6 | **0C** pointer |  |
| 279 | 2 | **00** Path; **04** object (class 275); **10** Box; **34** number of the points that it uses, 4 or 7; **38** Home; **44** s8[1] number of the first sound that it plays. −1: none. Set by the game; **48** s8[1] number of the second sound |  |
| 280 | 4 | **10** attack distance; **14** Home; **20** shared word: only one object with the same word attacks at a time; **34** sound |  |
| 281 | 4 | **00** Wander; **14** timer |  |
| 282 | 1 | **04** Box; **20** Path; **24** object (class 33); **28** object (class 33); **2C** object (class 271) |  |
| 283 | 1 | **00** first number of the common sound. The layout of class 7; its code does not use it; **08** shortest time between two sounds; **0C** longest time between two sounds; **14** object that carries the sound. −1: none; **1C** sound |  |
| 284 | 5 | **00** object (class 285, 294); **04** object (-1); **08** kind of the work; **10** animation (0 to 4); **14** Path; **18** Path; **1C** Path; **20** Path; **24** Home; **3C** object (class 421) |  |
| 285 | 3 | **00** object (class 284); **04** kind; **0C** Path |  |
| 286 | 7 | **00** Wander; **14** timer |  |
| 289 | 6 | **00** object (class 416); **04** object (class 290); **14** Path; **1C** shared word: only one object with the same word attacks at a time |  |
| 290 | 1 | **0C** Home; **20** object (class 562) |  |
| 292 | 5 | **00** Dialogue; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **34** object (class 1028, 485); **38** object (class 489); **3C** Path; **40** Path; **44** object (class 292); **48** object (class 547); **4C** object (class 1048) |  |
| 293 | 1 | **00** Path; **14** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 294 | 2 | **00** object (class 284) |  |
| 296 | 12 | **0C** timer |  |
| 298 | 59 | **00** Box in which the particles start; **18** chance of 1024 in each frame |  |
| 300 | 9 | **00** Home; **14** Path |  |
| 301 | 2 | **00** 1. No code uses it; **04** object[4], the planks that fall down. −1: none |  |
| 302 | 8 | **00** animation (0 to 7) |  |
| 304 | 1 | **00** object (class 21); **04** object (class 377); **0C** Path |  |
| 312 | 1 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** object (class 190); **28** Path; **3C** 1: she starts at the end of the path |  |
| 315 | 6 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** Path; **28** the goal is reached when the object is closer than this to the first point of path 24; **34** Home; **40** sound; **44** object (class 460, 1025) |  |
| 317 | 4 | **00** Wander; **14** timer |  |
| 318 | 4 | **04** Path |  |
| 321 | 3 | **00** u8[5] number of the ground animation that starts. 255: none; **05** u8[5] number of the water that moves. 255: none; **0C** s16[5] change of the height of each water; **18** u8[5] number of the sky part that changes. 255: none; **20** Path; **24** number of the ground animation of the button; **2C** sound; **30** Path; **34** object[5], they must be on first. −1: none |  |
| 322 | 28 | **00** 1: a ring of the flight with Hunter; **04** object (class 358); **14** sound |  |
| 323 | 8 | **00** pointer |  |
| 324 | 8 | **00** Path; **14** s16[2] 1: the game must set the values for the start; −1; **2C** pointer to places on the model: s32[3] for each one |  |
| 325 | 6 | **00** u8[2] numbers of two animations of the ground. No code uses them; **02** s16[1] timer |  |
| 328 | 3 | **04** Home |  |
| 329 | 1 | **00** Dialogue; **24** pointer; **28** animation (-1); **30** Path; **34** object (class 160); **38** pointer; **3C** object (class 321); **40** Path |  |
| 330 | 1 | **00** Dialogue; **34** pointer; **3C** Path; **44** Home |  |
| 331 | 3 | **00** Path; **04** pointer to the places: point and bit; **24** pointer to the bits of the places in use |  |
| 332 | 5 | **0C** object (class 525); **24** object (class 263) |  |
| 333 | 4 | **10** timer; **14** sound |  |
| 334 | 1 | **00** Dialogue; **4C** Path; **50** Path; **54** object (class 172); **58** Path |  |
| 335 | 3 | **00** object (class 455) |  |
| 336 | 3 | No code uses the data |  |
| 337 | 1 | **00** Wander. The same data as class 172; its code does not use it; **14** object (class 161); **18** object (class 334); **1C** timer; **20** object[30] all pieces of the doors (class 338). −1: none. No code uses them |  |
| 338 | 26 | **00** plane of the arch: s32[3] normal, 1024 = 1; **0C** distance of the plane. (normal × position) / 1024 + distance = 0 |  |
| 341 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 342 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 343 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 344 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 345 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 346 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 347 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 348 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 349 | 1 | **00** plane of the ring: s32[3] normal, 1024 = 1; **0C** distance of the plane |  |
| 350 | 1 | **00** Dialogue; **10** pointer; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** Wander. The same data as an object of class 161; its code does not use it; **3C** object (class 321); **40** object (class 172); **44** Path; **48** Path; **60** object (class 351, 353, 352); **68** object (class 164) |  |
| 351 | 1 | **00** Wander. The same data as class 172; its code does not use it; **14** object (class 161); **18** object (class 334); **1C** timer; **20** object[30] all pieces of the doors (class 338). −1: none. No code uses them |  |
| 352 | 1 | **00** Wander. The same data as class 172; its code does not use it; **14** object (class 161); **18** object (class 334); **1C** timer; **20** object[30] all pieces of the doors (class 338). −1: none. No code uses them |  |
| 353 | 1 | **00** Wander. The same data as class 172; its code does not use it; **14** object (class 161); **18** object (class 334); **1C** timer; **20** object[30] all pieces of the doors (class 338). −1: none. No code uses them |  |
| 356 | 8 | **00** Path; **14** s16[2] 1: the game must set the values for the start; −1; **24** pointer to places on the model: s32[3] for each one |  |
| 357 | 8 | **10** pointer to the time that all fans share; **14** delay of its jump; **18** 1: it starts the wave |  |
| 358 | 1 | **00** Path |  |
| 360 | 4 | **10** pointer to the time that all fans share; **14** delay of its jump; **18** 1: it starts the wave |  |
| 361 | 8 | **00** Home; **0C** Path; **20** object[2] (class 379), the bonfires that it goes to. −1: none; **28** pointer to the list of areas where it can swim; **30** object (class 362); **34** 0 or 1. No code uses it |  |
| 362 | 8 | **00** Home; **20** object[2] (class 379), the bonfires that it goes to. −1: none; **28** pointer to the list of areas where it can swim; **30** object (class 361, 368); **34** 1: it stays on the water |  |
| 364 | 1 | **00** Dialogue; **2C** Path |  |
| 365 | 8 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** object (class 113, 1024); **3C** animation (-1 to 8); **40** object (class 1034); **44** pointer to the places that he can show, 28 bytes each: s32 number of the level, that Spyro has not visited yet, s32[3] place of the camera, s32 its angle, s32[2] numbers of prices: the first must be paid, the second not. −1: none; **48** pointer to the places of the camera; **4C** s16[2] portal that opens at the end, and its new `range`. −1: none; **54** −1 or 138. No code uses it |  |
| 366 | 3 | **00** object (class 370); **08** object (class 371) |  |
| 367 | 8 | **00** kind, 0 to 2; **04** Path; **2C** 1: it still has to be counted |  |
| 368 | 8 | **00** Wander; **14** timer |  |
| 369 | 3 | **00** object (class 370); **08** object (class 371) |  |
| 370 | 4 | **00** path of the cart; **04** point of path 00 at which it starts; **08** second path of the cart. 0: none; **0C** point of path 08 at which it starts; **10** object, the cart; **14** kind |  |
| 371 | 1 | **04** Path; **08** Path; **0C** Path; **10** Path; **14** Path; **18** Path; **1C** Path; **54** sound; **58** Box; **70** Home; **80** pointer to places on the model: s32[3] for each one |  |
| 372 | 6 | **00** object (class 602) |  |
| 373 | 9 | **00** Home; **20** Path; **30** sound |  |
| 374 | 2 | **00** object (class 167); **04** Path; **1C** object (class 374) |  |
| 376 | 5 | No code uses the data |  |
| 377 | 1 | **00** object (class 21); **04** Path |  |
| 378 | 4 | **00** object[3], where it goes one after the other; **10** object[3], a second group. −1: none; **1C** −1. No code uses it; **20** s32[2] speed for each group; **28** s32[2] for each group: distance to Spyro at which it goes on; **34** timer; **3C** Path; **40** sound |  |
| 379 | 6 | **08** 1: it stays on the ground; **0C** sound; **10** animation (-1 to 4); **14** 0 or 1. No code uses it |  |
| 381 | 1 | **00** object (class 1024); **04** object (class 379); **0C** sound |  |
| 382 | 3 | **04** object (class 50); **08** object (class 427); **0C** Path; **10** 1: the player can only skip the camera if Spyro has visited the level before |  |
| 384 | 4 | **00** Dialogue; **18** pointer; **1C** pointer; **20** number of times that the rest animation still runs; **24** object (class 371) |  |
| 392 | 2 | **00** Dialogue; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** pointer; **40** pointer to the list of the seeds of both rounds: s16[2] for each one, point of path 4C and time to the next one; **44** u8[2] number of the seeds in the first and in the second round; **4C** Path; **60** object (class 463) |  |
| 393 | 1 | **00** Dialogue; **38** object (class 525); **5C** Path; **60** Path; **64** Path; **68** Path; **6C** Path; **70** Path; **74** Path; **78** pointer; **8C** object (class 1024) |  |
| 397 | 18 | **00** object (class 1); **04** height of the water. −1: the height of the gem at the start |  |
| 401 | 1 | **00** 1: Spyro has had no hit in this fight; **0C** object[3] (class 409); **18** timer; **1C** Home |  |
| 402 | 10 | No code uses the data |  |
| 403 | 1 | **00** Dialogue; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** object (class 35); **44** Path |  |
| 404 | 6 | **00** Wander |  |
| 409 | 3 | **00** Home; **0C** Path; **10** u8[1] 1: it is the first of the three. It starts the flight of all, flies higher at the start and in the other direction; **12** s16[1] time until they come back. All three must be at 0; **14** object (class 409); **18** object (class 409); **20** pointer to a shared counter; **28** 1: it only comes when byte 05 of the data of Gulp is above 3 |  |
| 415 | 17 | **00** number of its color and animation; **04** Path; **08** object (class 415); **10** shared word: only one object with the same word attacks at a time; **1C** Home; **28** object (class 1028) |  |
| 416 | 6 | **00** object (class 289). No code uses it |  |
| 419 | 13 | **00** Home; **0C** attack distance; **10** wake distance; **20** Path; **24** −1. No code uses it; **34** shared word: only one object with the same word attacks at a time |  |
| 422 | 3 | **00** Dialogue; **28** object (class 427); **2C** Path; **30** Path; **34** point of path 2C at which it starts to run; **48** Box; **64** object (class 50). −1: none. No code uses it; **6C** Path; **70** s16[2] 0 to 2 and 2 to 4. No code uses it; **78** shared word: only one object with the same word talks at a time; **84** Path; **8C** object (class 431) |  |
| 423 | 5 | **00** object (class 495); **04** −1. No code uses it; **08** near distance: it stops; **0C** attack distance; **10** wake distance; **14** Path |  |
| 424 | 6 | **00** object (class 428); **04** object (class 441); **08** Path |  |
| 427 | 3 | **00** 2, 3 or 4. The game replaces it with a pointer to the object that carries the flag; **04** object (class 432); **0C** angle in which it flies; **14** object (class 1024) |  |
| 428 | 6 | Its code does not use the data |  |
| 431 | 1 | **00** Dialogue; **38** object (class 432). No code uses it; **3C** Path; **40** object (class 422); **44** object (class 422); **48** object (class 422); **50** object (class 460) |  |
| 432 | 2 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** object (class 431). No code uses it |  |
| 435 | 10 | No code uses the data |  |
| 436 | 8 | **00** Wander |  |
| 438 | 3 | **00** Dialogue; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** number of times that the rest animation still runs; **38** animation (1, 2, 8); **3C** 0 or 14. No code uses it; **40** portal that opens at the end. −1: none; **44** its new `range`; **48** object (class 1034) |  |
| 440 | 2 | **00** u8[8] [texture](40-textures.md) of a beam, 8 bytes; **08** u8[4] byte 1: number of the pieces. Bytes 2 and 3 (s16): size, × 1024; **0C** distance to the camera at which it is brightest, × 1024; **10** range around this distance, × 1024. Full brightness up to half of it, then it becomes darker, and 0 at the end; **14** brightness: the color in the middle is this value × 64 / 5 |  |
| 441 | 1 | **00** Dialogue; **2C** pointer; **30** pointer; **34** pointer; **38** Path; **3C** object[6] (class 424), where Spyro must go, one after the other |  |
| 443 | 8 | **00** number of the paths; **04** class that it makes; **08** s16[2] speed of the objects; their `scale`; **0C** first path |  |
| 444 | 3 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** Path; **48** Home; **54** Box |  |
| 445 | 7 | No code uses the data |  |
| 450 | 15 | **00** pointer; **1C** timer; **20** Path; **24** sound; **28** 1: it rises again and again. 0: it makes objects of class 449; **2C** time between two of them; **30** object (class 161); **34** height where it starts again; **38** highest height; **3C** object (class 353, 351, 349) |  |
| 454 | 19 | **00** Wander; **14** timer |  |
| 455 | 6 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** object (class 456); **38** Path; **3C** object (class 30, 1024); **40** Path |  |
| 457 | 5 | **10** u8[4] byte 1: number of shots that are left. Bytes 2 and 3 (s16): time to the next shot; **14** attack distance; **18** object (class 456); **1C** sound |  |
| 460 | 12 | **00** number of paths at 04; **04** path[19], the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate; **58** duration of the power in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump, 0: 6400; **60** kind of the power; **64** number of spirits that it needs; **88** sound |  |
| 461 | 5 | **00** number of paths at 04; **04** path[19], the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate; **58** duration of the power in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump, 0: 6400; **60** kind of the power; **64** number of spirits that it needs; **88** sound |  |
| 462 | 1 | **00** number of paths at 04; **04** path[19], the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate; **58** duration of the power in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump, 0: 6400; **60** kind of the power; **64** number of spirits that it needs; **88** sound |  |
| 463 | 3 | **00** number of paths at 04; **04** path[19], the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate; **58** duration of the power in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump, 0: 6400; **60** kind of the power; **64** number of spirits that it needs; **88** sound |  |
| 464 | 1 | **00** number of paths at 04; **04** path[19], the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate; **58** duration of the power in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump, 0: 6400; **60** kind of the power; **64** number of spirits that it needs; **88** sound |  |
| 465 | 1 | **00** number of paths at 04; **04** path[19], the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate; **58** duration of the power in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump, 0: 6400; **60** kind of the power; **64** number of spirits that it needs; **88** sound |  |
| 466 | 1 | **00** number of paths at 04; **04** path[19], the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate; **58** duration of the power in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump, 0: 6400; **60** kind of the power; **64** number of spirits that it needs; **88** sound |  |
| 467 | 1 | **00** number of paths at 04; **04** path[19], the ways of the spirits to the gate. If the value of the last point is −1, the game puts this point at the gate; **58** duration of the power in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump, 0: 6400; **60** kind of the power; **64** number of spirits that it needs; **88** sound |  |
| 472 | 1 | **00** animation (5); **04** object[3], they hold the plate down. −1: none; **10** number of objects at 04; **18** state; **20** kind. 0: it goes up again |  |
| 476 | 10 | **00** Home; **0C** attack distance; **10** nearest distance for a shot; **20** object[5], targets that it shoots at. −1: none; **34** s16[1] number of objects at 20; **3C** longest distance for a shot; **40** object. It shoots only if the state of this object is not 0. −1: none; **44** s16[2] shortest and longest time between two shots |  |
| 479 | 1 | No code uses the data |  |
| 484 | 10 | **00** timer; **04** object (class 403); **08** object (class 35) |  |
| 485 | 8 | **00** s16[2] side that it shows, 0 or 1; side that it must show; **04** object[2] (class 485), its neighbors |  |
| 487 | 1 | **00** Dialogue; **28** Path; **38** object[3], the shelves that fall; **44** Box; **5C** Path; **60** Box |  |
| 489 | 1 | Its code does not use the data |  |
| 491 | 7 | **00** attack distance; **14** Path; **18** Path; **1C** object (class 491) |  |
| 492 | 4 | **00** first number of the common sound. The layout of class 7; its code does not use it; **08** shortest time between two sounds; **0C** longest time between two sounds; **14** object that carries the sound. −1: none; **1C** sound |  |
| 493 | 2 | **04** object (class 333); **08** object (class 333); **0C** object (class 333); **10** object (class 333) |  |
| 494 | 10 | **04** Path; **0C** 1: it is only visible when the camera is in box 10 and above its center. −1: only when the camera is in box 10 and below it. 0: always; **10** Box; **2C** object (class 460); **30** kind |  |
| 495 | 5 | No code uses the data |  |
| 496 | 9 | **00** Path; **04** u16[1] attack distance; **10** object (class 554, 544); **14** Path; **18** sound |  |
| 498 | 4 | **10** Home; **1C** attack distance; **24** Path; **28** Path; **2C** object (class 499) |  |
| 499 | 15 | **10** behavior; **14** Path; **18** object (class 498) |  |
| 500 | 5 | **00** object, the next one of the chain. They go together |  |
| 505 | 7 | **04** pointer to a shared counter |  |
| 506 | 7 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 507 | 2 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer |  |
| 508 | 8 | **10** behavior |  |
| 509 | 9 | **10** Path; **14** behavior |  |
| 510 | 1 | **00** Dialogue |  |
| 511 | 1 | No code uses the data |  |
| 515 | 1 | **00** object (class 21); **04** object (class 21); **0C** Path |  |
| 517 | 1 | **00** Dialogue; **2C** Path |  |
| 518 | 8 | **04** animation (1 to 10); **08** animation (-1, 3, 8) |  |
| 520 | 8 | **00** pointer |  |
| 525 | 4 | **00** object (class 500); **04** object (class 393); **0C** s16[2] number of the gate; class of the pieces into which it breaks; **10** pointer to places on the model: s32[3] for each one |  |
| 526 | 1 | **00** object (class 525); **04** object (-1); **0C** s16[2] number of the gate; class of the pieces into which it breaks; **10** pointer to places on the model: s32[3] for each one |  |
| 528 | 11 | **10** s16[2] distance from its home to which it attacks; attack distance; **14** Home; **20** shared word: only one object with the same word attacks at a time; **28** distance at which it also attacks while Spyro is in the air. 0: never; **2C** object (class 30) |  |
| 536 | 1 | No code uses the data |  |
| 540 | 12 | **00** number of the lamp, 0 to 5; **04** object (class 1036), the tower; **14** pointer to the colors of the lamps: u8[3] each; **1C** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 544 | 1 | **00** Dialogue; **2C** Path |  |
| 545 | 9 | **00** Home; **14** Path |  |
| 546 | 4 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 547 | 1 | **04** object (class 1028); **08** object (class 292) |  |
| 548 | 1 | **00** number of the shape, 1 to 5; **04** object (class 1028), the door; **08** object (class 292) |  |
| 549 | 1 | **00** number of the shape, 1 to 5; **04** object (class 1028), the door; **08** object (class 292) |  |
| 550 | 1 | **00** number of the shape, 1 to 5; **04** object (class 1028), the door; **08** object (class 292) |  |
| 551 | 1 | **00** number of the shape, 1 to 5; **04** object (class 1028), the door; **08** object (class 292) |  |
| 552 | 1 | **00** number of the shape, 1 to 5; **04** object (class 1028), the door; **08** object (class 292) |  |
| 554 | 5 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** Path; **28** object (class 496); **2C** Path; **30** object (class 460); **34** object (class 1036) |  |
| 555 | 5 | **00** s16[2] distances to Spyro: it wakes up; it attacks |  |
| 559 | 6 | **00** Path; **14** object (class 574); **18** 1: it goes to the next point of its path from time to time. 0: it stays at its place |  |
| 562 | 1 | **00** Dialogue; **28** object (class 460). It sets a flag when the state of this object is 1 |  |
| 563 | 23 | **08** object (class 321) |  |
| 571 | 12 | **00** object (class 1034), the title; **04** index of the homeworld to which it goes: 0, 9 or 21; **08** number of the place where Spyro arrives |  |
| 574 | 6 | No code uses the data |  |
| 578 | 1 | **00** Dialogue; **30** Path; **38** object[6] (class 559), the lamps, one after the other |  |
| 580 | 3 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 581 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 582 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 583 | 3 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 591 | 6 | **00** Path; **18** u8[1] 1: it wakes up only when Spyro is nearer than 14336. 0: from 20480; **1C** sound |  |
| 592 | 3 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** object (-1); **34** object (class 595) |  |
| 593 | 1 | **00** Dialogue; **30** object (class 460); **34** object (class 594) |  |
| 594 | 9 | **04** Path; **08** Path; **50** object (class 1031); **54** sound |  |
| 595 | 1 | **04** object (class 654); **08** number of hits |  |
| 596 | 12 | **0C** object (class 596); **18** Path; **1C** Path |  |
| 600 | 1 | No code uses the data |  |
| 601 | 1 | No code uses the data |  |
| 603 | 9 | No code uses the data |  |
| 604 | 1 | **00** Dialogue; **34** pointer; **38** object (class 21); **40** Path |  |
| 609 | 8 | **00** Path; **14** pointer to places on the model: s32[3] for each one |  |
| 612 | 8 | **00** Path |  |
| 613 | 8 | **00** Path; **18** object (class 613); **24** sound; **28** pointer to places on the model: s32[3] for each one |  |
| 617 | 4 | **10** kind, 0 to 2; **14** object (class 1024). −1: none. No code uses it; **18** object (class 1024). −1: none. No code uses it; **1C** −1 or 3. No code uses it |  |
| 620 | 5 | **00** Wander |  |
| 632 | 4 | **00** Home; **14** Path |  |
| 633 | 6 | **00** Path; **0C** speed of what it throws |  |
| 635 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 636 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 637 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 638 | 2 | **00** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 640 | 13 | No code uses the data |  |
| 641 | 6 | **00** pointer to a shared counter |  |
| 642 | 2 | **00** pointer to a shared counter |  |
| 643 | 29 | No code uses the data |  |
| 646 | 3 | **00** object (class 1046); **04** s32[2] its two heights; **10** sound; **14** u8[2] angle of the camera at each height; **17** u8[1] number of the present height, 0 or 1 |  |
| 647 | 1 | **00** object (class 1046); **04** s32[2] its two heights; **10** sound; **14** u8[2] angle of the camera at each height; **17** u8[1] number of the present height, 0 or 1 |  |
| 648 | 3 | **00** Dialogue; **14** pointer; **18** 1: she has not started. The code of the level selects if she talks |  |
| 651 | 1 | **00** Dialogue; **30** Path; **48** Path; **4C** Home; **60** object (class 650); **6C** sound |  |
| 653 | 8 | **00** pointer |  |
| 654 | 1 | **00** pointer to the object that it made last. Set by the game; **04** timer; **08** Path; **0C** number of the next direction, 0 to 3 |  |
| 656 | 50 | **00** sound; **04** path of Hunter; **08** 1: it is visible; **0C** first point of path 04 for this ring; **10** point after which it is lost; **14** number of the ring |  |
| 657 | 4 | **20** object (class 596); **24** u8[1] 1: it is at the start of path 00 |  |
| 658 | 4 | **00** Path; **2C** Home; **3C** Box; **54** −1. No code uses it; **58** bits of its passengers |  |
| 659 | 1 | **14** sound; **18** Home; **28** pointer to places on the model: s32[3] for each one; **3C** timer |  |
| 660 | 72 | **00** bits: in which rounds of the game it exists. Bit 0: the first round |  |
| 662 | 1 | **04** Path; **08** Box |  |
| 664 | 3 | **00** Path; **24** pointer to its movements, 20 bytes each; **28** point where it starts; **2C** pointer; **30** pointer; **34** sound |  |
| 671 | 6 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** pointer; **3C** pointer; **40** number of times that the rest animation still runs; **48** object (class 1054, 662, 1052); **4C** object (class 719); **50** animation (-1, 1, 2) |  |
| 672 | 1 | **00** object (class 662); **04** number of its turn, 0 to 2 |  |
| 674 | 4 | **00** bits: in which rounds of the game it exists. Bit 0: the first round |  |
| 675 | 4 | **00** object (class 658) |  |
| 680 | 5 | **00** 0 or −1. No code uses it; **14** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 682 | 1 | **00** 0 or −1. No code uses it; **14** pointer to the movement after a hit: s8[2] angles for each second frame |  |
| 684 | 1 | **00** Path; **04** Path; **08** timer; **0C** object (class 687); **10** radius of its circle |  |
| 685 | 1 | **00** Path; **04** Path; **34** Path; **38** Path; **3C** timer; **40** sound |  |
| 687 | 1 | **00** 1: Spyro has had no hit in this fight; **18** Path; **1C** Path; **20** Path; **24** Path; **28** Path; **48** object (class 685); **4C** object (class 684); **54** 1. No code uses it; **6C** sound; **A0** u8[8] [texture](40-textures.md) of a beam, 8 bytes; **A8** u8[8] [texture](40-textures.md) of a beam, 8 bytes; **B0** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 688 | 1 | **10** s16[2] angle of the beam to the side, −224 to 224; direction in which it moves, 1 or −1; **34** object (class 687); **54** sound; **64** object (class 1064); **98** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 698 | 1 | **00** object (class 662); **04** number of its turn, 0 to 2 |  |
| 701 | 1 | **00** object (class 662); **04** number of its turn, 0 to 2 |  |
| 709 | 1 | **00** Dialogue; **30** pointer; **34** pointer; **38** pointer; **3C** pointer; **40** pointer to the places of the camera and its target; **44** Path |  |
| 710 | 1 | **00** path of the flight; **3C** sound |  |
| 711 | 25 | **00** object, the plane; **04** point of the path of object 00 at which it appears; **08** point at which it is lost; **0C** kind; **10** Path; **14** speed. Kind 1: straight up. Kind 2: along path 10. Kind 0: no code uses it |  |
| 712 | 8 | **00** sound |  |
| 715 | 4 | No code uses the data |  |
| 718 | 3 | No code uses the data |  |
| 719 | 1 | **14** sound; **18** Home; **28** pointer to places on the model: s32[3] for each one; **3C** timer |  |
| 748 | 6 | **00** Wander; **14** timer |  |
| 1024 | 26 | **00** height; **04** radius; **08** kind; **10** sound |  |
| 1025 | 1 | **10** Path; **14** Box; **2C** animation (1); **30** object (class 1024) |  |
| 1026 | 4 | **04** u8[8] texture of the picture that the counter shows |  |
| 1027 | 3 | **00** animation (0, 1, 6) |  |
| 1028 | 2 | **10** s16[2] number of stones for the first door. 0: the object is the second door; timer |  |
| 1029 | 3 | **00** kind of the movement; **04** animation (-1, 7, 9); **08** number of the water that moves. −1: none; **0C** object[2], they must be gone first. −1: none; **14** time of the movement; **18** change of the height; **20** Box; **3C** Path; **40** sound at the start. −1: none; **44** sound at the end. −1: none; **48** object (class 1029) |  |
| 1030 | 6 | **00** height |  |
| 1031 | 30 | The class has no code; **00** offset of the present buffer, 0 to 1620; **04** u8[8] [texture](40-textures.md) of a beam, 8 bytes. A new shot copies it; **0C** six buffers for the points and faces of shots, 324 bytes each |  |
| 1032 | 2 | **00** plane of the door: s32[3] normal, 1024 = 1; **0C** distance of the plane; **10** ground animation of the break; **14** −1. No code uses it |  |
| 1033 | 20 | **00** object (class 379); **08** time that it waits |  |
| 1034 | 39 | **00** level index; **04** 1: it has letters on both sides |  |
| 1035 | 3 | **00** Box; **18** added to the highest flying height of the level when Spyro is in the box; **1C** 0: it changes the flying height. 1: the time of superfly goes down faster in the box |  |
| 1036 | 2 | **00** pointer; **24** Path; **28** 0 or 1, the same as 30. No code uses it; **30** kind |  |
| 1037 | 7 | **00** Box |  |
| 1038 | 1 | **00** Path; **0C** speed of what it throws |  |
| 1039 | 22 | **00** Box in which the particles start; **18** chance of 1024 in each frame |  |
| 1042 | 11 | **04** s16[3] size of the space in which it places the objects |  |
| 1043 | 1 | **00** object (class 21), the egg that comes. It disappears when it is closer than 6144; **04** object (class 21), the egg that it throws; **08** timer; **0C** Path |  |
| 1045 | 3 | Its code does not use the data |  |
| 1046 | 1 | No code uses the data |  |
| 1047 | 1 | **04** Box |  |
| 1048 | 2 | **00** Box; **18** Box |  |
| 1049 | 2 | **00** sound |  |
| 1050 | 1 | **00** Path |  |
| 1051 | 7 | **00** Box; **18** speed of the push, 0 to 120 |  |
| 1052 | 1 | **00** Box; **18** object (class 671); **1C** s16[2] 1800, 1800. No code uses them; **20** s16[1] 1800. No code uses it; **22** s16[1] number of targets that Spyro has hit; **24** Path; **28** Path; **2C** s16[2] number of targets for each lane; **30** Path; **38** s16[1] number of the targets that are left; **4C** Path |  |
| 1053 | 1 | **00** object (class 664); **04** Box; **1C** Box; **34** Path; **38** object (class 671) |  |
| 1054 | 2 | **00** animation (1, 2); **04** Path |  |
| 1055 | 1 | **00** Box; **18** object (class 671) |  |
| 1056 | 8 | **04** −1. No code uses it; **0C** u16[1] place in its cycle, 0 to 240 |  |
| 1057 | 1 | **04** u8[8] eight bytes in the form of a texture. No code uses them |  |
| 1058 | 1 | **04** Path; **08** pointer to the objects that it makes: number of the animation, s32[3] place. The number −1 ends the list |  |
| 1059 | 2 | **00** Path; **0C** 1: mirrored |  |
| 1060 | 1 | **00** object (class 687); **08** object (class 685); **0C** object (class 684); **2C** pointer; **30** pointer; **34** pointer; **38** pointer; **3C** pointer; **40** pointer; **44** pointer; **48** pointer; **4C** pointer; **50** pointer; **54** pointer; **58** pointer; **80** Path |  |
| 1061 | 1 | **00** Box; **18** Path; **20** animation (1); **24** object (class 671) |  |
| 1062 | 1 | **00** Box |  |
| 1064 | 1 | No code uses the data |  |
| 1065 | 1 | **04** object (class 680) |  |
