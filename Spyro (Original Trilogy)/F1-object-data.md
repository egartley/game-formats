# Appendix F1: Object data of Spyro 1

The fields of the [object data](55-objects.md#object-data) for each class. The names of the blocks and types are in
[Behavior of objects](58-behavior.md). The type comes from the code of the class, the values in parentheses from all files.

- Bold: the offset. "×" and "distance" are in position units. A box or an object that is named by a number is the field at this offset.
- "Not known" has the offsets of fields with values that the code of the class does not use directly. They can belong to a block in front of them.
- "No code uses the data": scenery without code.
- "Its code does not use the data": the class has code, but it never reads the block. Many of these objects share the block of another class,
  for example 206, 239 and 242 the block of class 229 or 230, and 487 the block of class 28.
- "No code uses it": the field has this value in the files, but no code of the level reads it.
- "The class has no code": the class does nothing itself. Other objects use its fields, or the values show the meaning.
- [Gems, containers and eggs](56-items.md) has the details of classes 13, 33, 83 to 87, 174, 194, 299, 323, 402 and 421.
- Classes without a value in their data are not in the table. All offsets are hexadecimal.
- The names of the classes are in [Appendix E](E-classes.md#spyro-1).

| Class | Objects | Fields | Not known |
|---|---|---|---|
| 1 | 29 | **00** level index of the portal |  |
| 5 | 44 | No code uses the data |  |
| 6 | 4 | No code uses the data |  |
| 9 | 23 | **00** −1. No code uses it; **0C** height of the vortex. 0: 8192. It catches Spyro below this height, and the game leaves the level when Spyro is above it |  |
| 10 | 19 | **00** Home; **0C** Path |  |
| 13 | 253 | **00** object (class 401, 312, 174); **04** Home; **18** from_owner; **24** no_ground |  |
| 18 | 5 | **00** number of its bit in object 04; **04** object (class 350) |  |
| 23 | 8 | **00** Home; **30** pointer; **34** behavior. 2: waits until object 40 is gone; **38** Path; **3C** radius of the circle that it walks around the first point of the path; **40** object (class 395) |  |
| 28 | 26 | **00** Path; **04** object (class 487, 137); **18** wait. Not 0: it waits until object 04 moves; **20** distance for the first attack. Below 32: × 1024 |  |
| 33 | 12 | **00** Path; **08** behavior; **14** speed on path 00. Set by the game; **2C** range (5 to 14); **34** see; **44** Box |  |
| 35 | 16 | **00** behavior. 1: attacks when Spyro is in box 30 or in the range. 2: goes for object 28; **1C** Path; **20** range (7 to 17); **28** object (class 466); **30** Box |  |
| 36 | 21 | **00** Home; **0C** Path; **10** closed. 1: the path is a circle. 0: it turns around at both ends |  |
| 42 | 5 | No code uses the data |  |
| 45 | 7 | **04** active. 1: it attacks. 0: it only stands; **24** Home |  |
| 46 | 11 | **04** active. 1: it attacks. 0: it only stands; **24** Home; **44** drop. Not 0: its content flies to Spyro |  |
| 48 | 1 | **04** Path; **10** object[2] (class 486), the lamps of its two places; **18** object[2] (class 170), the guards of its two places; **28** Path |  |
| 49 | 1 | **00** animation (2); **08** object (class 250) |  |
| 50 | 30 | **00** Home; **10** shared word: only one object with the same word attacks at a time; **24** object (class 122) |  |
| 52 | 25 | **0C** time between two shots |  |
| 53 | 16 | **0C** object (class 122) |  |
| 61 | 15 | **00** object (class 88) |  |
| 62 | 12 | **00** Home; **0C** timer; **1C** Path; **20** point of path 1C at which it is. −1: the game sets it at the start; **24** 0: it stays at its home and turns to Spyro. 1: it goes along path 1C |  |
| 64 | 18 | No code uses the data |  |
| 65 | 17 | **00** time to the change of the state; **04** time that the pole is off; **08** 100. No code uses it; **0C** 0 or 1. No code uses it; **10** shared counter of seconds; **14** start value of the counter; **1C** object (class 48) |  |
| 66 | 10 | **0C** object (class 66, 283); **10** object (class 285); **14** guarded. 1: nothing can hurt it until object 10 is gone; **18** point of the path of object 10 from which object 10 reaches it |  |
| 74 | 10 | No code uses the data |  |
| 78 | 16 | **00** bonus time; **04** kind of the target; **08** object (class 408) |  |
| 83 | 900 | **0C** bits 16 to 23: support; **10** bits 24 to 31: phase |  |
| 84 | 349 | **0C** bits 16 to 23: support; **10** bits 24 to 31: phase |  |
| 85 | 138 | **0C** bits 16 to 23: support; **10** bits 24 to 31: phase |  |
| 86 | 47 | **0C** bits 16 to 23: support; **10** bits 24 to 31: phase |  |
| 87 | 13 | **0C** bits 16 to 23: support; **10** bits 24 to 31: phase |  |
| 88 | 15 | **00** object (class 300); **04** object (class 88); **08** Path; **18** timer; **1C** place in the circle around object 00, 0 to 2 |  |
| 91 | 1 | **04** object (class 92) |  |
| 92 | 10 | **10** armor. 1: a charge has no effect; **18** Box; **30** Path; **34** flags. 1: it sleeps until its group wakes up. 2: it wakes up when Spyro is closer than 48. 4: it does not leave its place; **3C** attack distance. Negative while it waits; **40** object (class 91); **48** wake distance; **58** 127. No code uses it |  |
| 100 | 11 | **00** object (class 101); **04** object (-1); **08** 1: it wakes its group when it wakes up; **10** awake. 1: it is active from the start; **18** Home; **24** Path; **28** flags. 1: it waits until Spyro is in box 4C or 64. 2: the boxes select its half of the path; **44** attack distance; **48** wake distance; **4C** Box; **64** Box; **8C** shared word, cleared when the enemy is gone |  |
| 101 | 13 | **00** object (class 101, 100); **04** object (-1); **08** 1: it wakes its group when it wakes up; **0C** animation (0, 14); **10** awake. 1: it is active from the start; **18** 2: boxes 3C and 54 select its half of the path; **38** Path; **3C** Box; **54** Box; **7C** object[2], its guards, one after the other. −1: none; **84** number of guards; **88** shared word, cleared when the enemy is gone; **90** only this angle ± 27 is guarded. −1: all |  |
| 102 | 21 | **00** object (class 170, 102); **04** object (class 48); **10** awake. 1: it is active from the start; **14** 1: it goes to object 04, which throws it. The game sets it when the enemy before it, which has this object in field 00, is thrown; **18** Home; **24** Path; **28** flags. 1: it waits until Spyro is in box 4C or 64. 2: the boxes select its half of the path; **44** attack distance; **48** wake distance; **4C** Box; **64** Box; **7C** 1, 2: how it goes to the next point of the path when object 04 is off; **8C** shared word, cleared when the enemy is gone; **90** 0, 5 or 8, the same in the whole group. No code uses it |  |
| 105 | 1 | No code uses the data |  |
| 109 | 3 | **00** bits 0 and 1: side of the door where the fairy waits; **04** Path; **08** Path; **0C** Path; **10** Path; **14** Path; **18** Home; **24** object (class 109) |  |
| 110 | 79 | **00** object (class 250); **04** object (class 331, 332, 333) |  |
| 114 | 4 | **00** Path; **08** object (class 114) |  |
| 115 | 4 | **0C** timer; **10** object (-1) |  |
| 121 | 8 | **00** Home; **30** shared word: only one object with the same word attacks at a time |  |
| 122 | 9 | **00** 0: it switches by itself, with timer 04. 1: it does not switch by itself; **18** animation (0 to 8) |  |
| 126 | 15 | **04** behavior; **08** Path; **20** Home; **30** animation (0 to 9); **34** time that it waits; **44** object (class 126); **54** object (class 45, 126, 300) |  |
| 127 | 8 | No code uses the data |  |
| 128 | 12 | No code uses the data |  |
| 129 | 15 | Its code does not use the data |  |
| 130 | 8 | **10** armor. 1: a charge has no effect; **18** Box; **30** Path; **34** flags. 1: it sleeps until its group wakes up. 2: it wakes up when Spyro is closer than 48. 4: it does not leave its place; **3C** attack distance. Negative while it waits; **40** object (class 91); **44** value for object 40 when it uses it; **48** wake distance; **4C** timer; **50** time between two attacks; **54** object (class 130); **58** object (class 130); **60** object (class 92). −1: none. No code uses it; **64** keep. 0: the content stays in the object after the first hit |  |
| 134 | 12 | **0C** flags. 1: it waits until Spyro is in box 10. 2: it starts object 38 when it goes; **10** Box; **30** attack distance; **34** Path; **38** object (class 136, 142); **3C** 0 or 30. No code uses it; **40** object (class 136) |  |
| 136 | 12 | **10** 1: only 80000 opens the door |  |
| 137 | 9 | **00** behavior. 0: at home. 1, 3: follows path 18. 2: waits; **04** Home; **14** range (7 to 20); **18** Path; **1C** Path; **40** shared word: only one object with the same word attacks at a time; **48** object (class 28); **4C** class that it also runs into; **58** 1: if Spyro is near at the first step, it goes away and leaves its content; **5C** speed. 0: 350 |  |
| 138 | 6 | No code uses the data |  |
| 141 | 12 | No code uses the data |  |
| 142 | 4 | **00** Home; **28** Path; **30** 1: it is 500 lower and waits until object 34 is gone; **34** object (class 134); **38** angle at rest. −1: the angle of the object |  |
| 145 | 13 | **00** 1: it waits until Spyro is in a box; **18** time between two shots; **1C** Path; **20** 0, 7000, 12000 or 16000. No code uses it; **28** Box; **40** Box; **58** Box |  |
| 147 | 10 | **00** 1: it waits until Spyro is in a box; **04** Path; **1C** smallest angle. 255: none; **20** largest angle. 255: none; **28** turn speed of the gun and its first direction; **34** Box; **4C** Box; **64** Box |  |
| 148 | 4 | **00** 1: it waits until Spyro is in a box; **10** Box; **28** Path; **2C** Path; **34** timer; **3C** Path; **40** distance for a throw; **44** Box; **5C** Box |  |
| 149 | 1 | No code uses the data |  |
| 150 | 1 | **00** Path; **2C** 23. No code uses it; **30** 11. No code uses it; **38** 100. No code uses it; **54** 3. The game sets it to 0. No code uses it |  |
| 154 | 22 | **04** 0: it makes class 202. 1: class 207 |  |
| 157 | 2 | **00** animation that it starts after a hit |  |
| 159 | 2 | **00** Path; **04** number of the thief, 0 or 1; **20** point where it leaves the path when it runs up; **24** the same when it runs down; **28** Box; **40** Box; **60** object (class 181) |  |
| 160 | 39 | **00** Wander |  |
| 161 | 1 | **00** Path; **04** Path; **08** Path; **0C** object[2] (class 159), the two thieves. Its code does not use them; **24** s32[6] 70, 70, 60, 60, 80, 60. No code uses them; **3C** s32[5] 28 to 32. No code uses them; **60** timer; **70** Box; **88** Box; **A0** Box; **B8** −1. No code uses it; **BC** object (class 181); **C0** object (class 13); **C8** Path; **D4** object (class 13); **D8** object (class 13); **DC** object (class 13) |  |
| 162 | 8 | **00** Path; **04** Path; **08** Path; **0C** Path; **10** Path; **14** number of the present path, 0 to 3; **18** bonus time; **40** speed on the path |  |
| 163 | 8 | **00** bonus time; **04** kind of the target; **0C** Home |  |
| 165 | 10 | **00** Path; **04** behavior; **28** object (class 165) |  |
| 166 | 2 | **00** Path |  |
| 170 | 11 | **00** object (class 102, 170); **04** object (class 48); **10** awake. 1: it is active from the start; **14** 1: it goes to object 04, which throws it. The game sets it when the enemy before it, which has this object in field 00, is thrown; **38** Path; **3C** Box; **54** Box; **6C** 1, 2: how it goes to the next point of the path when object 04 is off; **74** attack distance: (value + 6) × 1024; **78** object (pole); **7C** object (guard); **80** object (guard); **84** number of guards; **88** shared word, cleared when the enemy is gone; **8C** 0, 5 or 8, the same in the whole group. No code uses it; **90** only this angle ± 27 is guarded. −1: all |  |
| 171 | 2 | **00** −1. No code uses it |  |
| 172 | 17 | No code uses the data |  |
| 174 | 13 | **00** object (class 173) |  |
| 177 | 2 | **00** Path; **04** 0: it flies along path 00 first. 1: it does not; **30** animation (0, 3); **34** Path; **38** Path; **3C** Path; **40** Path |  |
| 179 | 2 | **00** Path; **04** object (class 181); **08** 0: it chooses the direction on path 00 by the place of Spyro. 1: it runs away from him, faster when he is near; **10** speed upwards after a hit. The game sets it; **1C** counter of steps. Set by the game |  |
| 181 | 6 | **04** animation (0 to 4); **08** Box; **24** object (class 159, 179, 177); **28** object (class 185); **2C** number of the hint of this key that was shown. 0: none |  |
| 184 | 6 | **00** Path |  |
| 185 | 6 | The class has no code; **00** object (class 181) |  |
| 186 | 16 | **00** Home; **0C** Path; **14** 1: it stands and shoots. 0: it also walks; **30** range (0, 24, 30) |  |
| 187 | 1 | **00** object (class 416), the balloon |  |
| 188 | 1 | **00** object (class 416), the balloon |  |
| 189 | 1 | **00** object (class 416), the balloon |  |
| 190 | 1 | **00** object (class 416), the balloon |  |
| 191 | 1 | **00** object (class 416), the balloon |  |
| 192 | 1 | **00** object (class 416), the balloon |  |
| 193 | 9 | **00** Wander |  |
| 194 | 396 | **00** 0, 1 or 2. The code does not use it; **04** 1: the code puts it on the ground in each step |  |
| 199 | 14 | **00** object (class 207, 202) |  |
| 200 | 9 | **00** object (class 154) |  |
| 201 | 10 | **00** object (class 202, 207) |  |
| 202 | 13 | **00** timer; **0C** speed up or down; **10** object (class 201, 199) |  |
| 203 | 25 | **00** time between two shots; **04** 1: it shoots along the path. 0: at Spyro; **08** 1: it is active from the start; **0C** Path; **18** object (class 136); **20** start value of timer 14 when class 204 starts this soldier |  |
| 204 | 6 | **00** Path; **04** Path; **08** Path; **0C** Path; **10** Path; **14** Path; **18** Path; **1C** Path; **20** object[8] (class 203), the soldiers. −1: none; **40** Box[7], one for each soldier and place; **110** Box; **134** Box; **14C** Box |  |
| 205 | 22 | **00** object (a gem on the lamp). −1: none |  |
| 206 | 6 | Its code does not use the data |  |
| 207 | 11 | **00** timer; **0C** speed up or down; **10** object (class 199, 201) |  |
| 211 | 6 | **00** Path; **10** range (0, 15, 17); **14** speed when it runs from Spyro; **18** speed when it goes back; **24** first limit of the angle on the circle. 255: none; **28** second limit; **2C** timer |  |
| 212 | 3 | **00** Path; **14** speed when it runs from Spyro; **18** speed when it goes back; **24** first limit of the angle on the circle. 255: none; **28** second limit; **2C** timer |  |
| 213 | 16 | **00** Home |  |
| 214 | 4 | **00** Wander; **20** Path; **24** behavior, 0 to 11; **30** Home; **44** object (class 225); **48** object (class 214); **4C** timer; **64** 1: a special action, once; **68** Box |  |
| 216 | 12 | **00** Wander; **20** Path; **24** behavior, 0 to 11; **2C** timer; **30** Home; **44** object (class 146); **48** object (-1); **64** 1: a special action, once; **68** Box |  |
| 217 | 1 | **00** timer. It runs when Spyro has all 14000 gems of the game. Then the ending in entry 7 of the WAD starts |  |
| 218 | 7 | **08** object (class 85, 83, 84) |  |
| 225 | 4 | **00** object (class 214); **04** object (class 225), the next cannon. −1: none; **08** object (class 417). −1: none; **24** sound |  |
| 226 | 10 | **00** Path; **04** Path; **1C** behavior. 1: with path 04. 2: with path 00; **20** 0 or 500. No code uses it; **28** range (5, 6); **2C** point of the path where it attacks |  |
| 227 | 1 | **00** Home; **28** Path; **34** object (-1); **38** angle at rest. −1: the angle of the object |  |
| 229 | 7 | **18** object (class 226); **28** range (10, 14); **2C** pointer |  |
| 230 | 17 | **04** angle at rest. −1: the angle of the object; **08** Home; **14** range (14, 16, 18, 24); **2C** kind of the attack. −1: at random; **30** shared word: only one object with the same word attacks at a time |  |
| 231 | 4 | **14** Home |  |
| 236 | 14 | **00** Wander; **28** pointer; **2C** timer |  |
| 238 | 6 | **00** Wander; **28** pointer |  |
| 239 | 18 | Its code does not use the data |  |
| 240 | 3 | The class has no code; **00** object (a gem on the lamp). −1: none |  |
| 241 | 1 | **00** Home; **20** time of the superflame that it gives. 0: 900 ticks. 2: 780 ticks. 1, 3: 155,520,000 ticks, thus without an end. With 3 it sees Spyro from 3400, else from 2700; **28** Path; **34** object (-1); **38** angle at rest. −1: the angle of the object |  |
| 242 | 4 | Its code does not use the data |  |
| 243 | 21 | No code uses the data |  |
| 250 | 79 | **00** s32[3] position of the camera; **0C** s32[3] angles of the camera, 4096 is one turn; **18** number of the dragon in the level: subfile 4 + number is its cutscene; **1C** angle of the new start point of Spyro, if 20 is −1; **20** object (class 331, 332, 333); **24** −1: the scene of the dragon follows. Another value: the dragon only counts, without a scene; **28** direction from the dragon to the place of Spyro in the cutscene, 4096 is one turn; **2C** distance from the dragon to this place; **30** angle of the dragon in the cutscene, 4096 is one turn; **34** 1: the player cannot skip the cutscene; **38** number of the dragon in the whole game. Unique in the first five homeworlds. In the last one, some have the number of another dragon. The code does not use it; **3C** sample rate of the speech; **40** time from the start of the cutscene to the start of the speech |  |
| 253 | 10 | **00** Home; **0C** Path; **10** behavior, 0 to 5; **14** angle at rest. −1: the angle of the object; **20** object (class 271, 270); **2C** class 271 writes 10 or 14 here. No code reads it; **38** range (8, 12) |  |
| 270 | 15 | **00** Path; **04** animation (0 to 8); **08** object (class 328); **0C** object (class 326, 253); **10** behavior. 2: it works together with object 0C; **18** time between two attacks; **1C** time after an attack; **20** 1: its attack distance is 3072 smaller while Spyro charges; **28** range (-1, 4, 5, 8); **2C** range (0, 6, 10); **30** 1: the camera also turns to it while its ground animation is at rest; **34** range (0 to 8); **40** 1: the ground animation runs when it attacks; **44** 1: it moves with the ground; **4C** timer |  |
| 271 | 23 | **00** Path; **04** Home; **10** angle at rest. −1: the angle of the object; **14** behavior, 0 to 10; **24** object (class 271, 253); **28** object (class 253); **34** side of Spyro to which it runs. 0: straight to Spyro. 1: angle −64. 2: angle +64. With a second enemy, the game gives each one another side; **3C** shared word: only one object with the same word attacks at a time; **48** range (11, 12) |  |
| 283 | 17 | **00** Path; **04** 1: it goes to the start of its path when it wakes up; **0C** angle that it goes around Spyro; **10** timer; **14** first point of the path; **18** object (class 283) |  |
| 284 | 6 | **0C** object (class 66, 284); **10** value for object 0C: what the wizard does with it, 4 to 6; **14** Home |  |
| 285 | 10 | **08** object (class 66); **0C** Path; **10** flags. 1: it is ready to attack. 2: it goes along its path to the snowmen. 4: it has reached the end of the path. 8: no attack from its place; **14** angle at rest; **18** attack distance |  |
| 286 | 73 | **00** kind of the sound, 0 to 8; **04** value for `sound_range`; **08** Path; **0C** timer; **14** speed on the path. The source goes to random points; **24** time to the next move |  |
| 293 | 1 | **00** radius of the circle on that it runs; **04** Path; **08** Path; **18** object (class 100); **20** timer; **28** distance where it starts; **34** Box; **4C** Box |  |
| 294 | 1 | **00** radius of the circle on that it runs; **04** Path; **08** Path; **18** object (class 101); **24** part of the chase. 0: it starts groups 0 and 1. 1: it starts group 2; **28** distance where it starts; **34** Box; **4C** Box |  |
| 296 | 9 | **00** object (class 298); **04** angle of its movement up and down; **08** Home; **10** height; **14** 0: it moves |  |
| 298 | 9 | **00** object (class 296); **04** speed; **0C** angle of the speed |  |
| 299 | 40 | **00** bonus; **04** kind; **08** always 128. The code does not use it |  |
| 300 | 49 | **00** height; **04** radius; **08** flags. 1: other colors. 2: it is off, until Spyro comes near. 4: it goes off again when Spyro has left it. 8: it appears when object 10 is gone or used; **10** object (class 250, 83) |  |
| 301 | 4 | **00** object (class 303, 302) |  |
| 302 | 4 | **00** animation (0, 1, 2, 3); **04** 1: it moves with the ground; **08** Path; **0C** object (class 301). −1: none; **10** number of the triangle of the [collision](60-collision.md) under it. −1: not known yet. Set by the game |  |
| 303 | 3 | **00** Path; **10** number for the tornado that it makes |  |
| 305 | 5 | **00** Path; **04** Path; **08** Path; **0C** Path; **10** flags. 1, 2: which paths it uses. 4: at the end of path 04; **28** 192. No code uses it; **2C** speed; **30** attack distance; **34** −1. No code uses it |  |
| 308 | 24 | **00** Path; **04** bonus time; **08** kind of the target; **2C** speed on the path |  |
| 314 | 2 | **00** Path; **04** Path; **08** s32[2] numbers of the points of path 00 where it stops, one after the other; **20** object (class 314); **28** object (class 351) |  |
| 323 | 19 | **00** class of the animals; **08** interval |  |
| 326 | 4 | **08** object (class 270); **0C** Path; **10** 1: nothing hurts it; **18** attack distance; **30** time between two attacks |  |
| 328 | 23 | **00** number of the triangle of the [collision](60-collision.md) under it. −1: not known yet. Set by the game |  |
| 332 | 16 | Its code does not use the data |  |
| 335 | 17 | **00** Path; **08** Home; **20** 1900, 2200 or 3000. No code uses it; **24** object (class 349). −1: none. No code uses it; **28** −1. No code uses it; **30** hits that it takes before it goes; **34** angle at rest. −1: the angle of the object; **38** 0 or 1. The game sets it to 0. No code uses it; **3C** 0 or 1. No code uses it; **40** shared word: only one object with the same word attacks at a time; **44** 140, 158 or 257. No code uses it |  |
| 336 | 6 | Its code does not use the data |  |
| 339 | 2 | **08** Path; **0C** 3. No code uses it; **10** object (class 351); **14** object (class 351), the first of a list. It takes the content of all of them. The first word of each one is the next object. −1: end |  |
| 340 | 16 | **00** plane of the ring: s32[3] normal, 1024 = 1; **0C** distance of the plane. (normal × position) / 1024 + distance = 0; **14** bonus time |  |
| 342 | 14 | Its code does not use the data |  |
| 348 | 2 | The class has no code; **08** Path; **0C** 3. No code uses it |  |
| 351 | 13 | No code uses the data |  |
| 353 | 32 | **00** plane of the arch: s32[3] normal, 1024 = 1; **0C** distance of the plane; **14** bonus time; **18** kind of the target |  |
| 354 | 1 | No code uses the data |  |
| 355 | 1 | No code uses the data |  |
| 356 | 2 | No code uses the data |  |
| 358 | 5 | **00** time limit in frames; **74** classes[4] of the four icons at the edge of the screen; **84** u8[4][4] colors of the four icons. Byte 3 is always 10 |  |
| 370 | 9 | **18** range (0, 11); **28** object (class 370); **2C** object (class 372); **30** 1: it goes along path 34 first; **34** Path; **38** timer; **3C** Path; **40** Box; **58** Box |  |
| 371 | 1 | **14** −1. No code uses it; **20** Path; **24** Path; **2C** 6. No code uses it; **30** 10. No code uses it; **3C** object (class 351) |  |
| 372 | 7 | **18** object (class 370); **28** range (12 to 16); **2C** timer |  |
| 391 | 2 | **00** number of the triangle of the [collision](60-collision.md) under it. −1: not known yet. Set by the game |  |
| 395 | 2 | **00** Path; **08** u8[4] bytes 2 and 3: random turn after a hit. Set by the game; **0C** distance from the center of path 00 when it circles; **10** object (class 23); **14** Home |  |
| 397 | 16 | **00** kind of the target; **04** bonus time; **08** animation (0 to 7) |  |
| 398 | 30 | **00** Path; **10** 0 or 1. No code uses it; **14** angle of Spyro behind the portal; **18** number of a sky effect. −1: none |  |
| 402 | 9 | **00** object (class 401); **14** Path; **18** start |  |
| 403 | 16 | **00** 0: it jumps along the path. 1: it stays at its place; **04** Path; **18** timer |  |
| 407 | 8 | **00** Path; **04** speed on the path |  |
| 408 | 16 | **00** Path; **04** speed on the path |  |
| 412 | 8 | **00** Wander; **20** timer |  |
| 413 | 7 | **00** Wander; **28** timer |  |
| 416 | 6 | **00** height at rest. The code sets it at the start |  |
| 417 | 2 | **00** 1: it drops gems and pieces when it breaks. 0: it only goes away; **04** 0 or −1. No code uses it |  |
| 421 | 42 | **14** follow |  |
| 453 | 3 | **00** Home; **0C** Path; **20** object (-1); **24** object (-1); **28** −1. No code uses it; **2C** Box |  |
| 461 | 14 | **00** animation (0 to 8); **04** timer; **20** time between two shocks |  |
| 466 | 24 | **00** Home; **0C** Path; **1C** 1: it attacks; **20** object (class 466, 28); **24** object (class 35); **28** number of the lever that sets it free. −1: none; **2C** Box |  |
| 467 | 13 | **00** behavior; **04** Path; **08** range (0 to 14); **28** 1: it is active from the start |  |
| 475 | 4 | Its code does not use the data |  |
| 476 | 9 | **00** Path; **08** Home; **2C** shared word: only one object with the same word attacks at a time |  |
| 484 | 1 | No code uses the data |  |
| 485 | 5 | No code uses the data |  |
| 486 | 124 | No code uses the data |  |
| 487 | 2 | Its code does not use the data |  |
| 495 | 1 | **04** Home; **14** Path; **24** place between two points of path 14, set by the game; **30** Path; **34** Path; **38** Path; **3C** Path; **40** Path; **54** 120. No code uses it; **64** object (class 351); **74** Box |  |
| 497 | 4 | **00** number, 1 to 5. Animation 10 is this number + 2. No code uses it; **04** Home; **10** animation (3, 4, 5, 7); **14** timer; **18** time between two movements of the ground; **1C** object (class 495). No code uses it; **24** 2. No code uses it; **30** object (class 328), where its particles start |  |
| 501 | 5 | No code uses the data |  |
| 503 | 12 | No code uses the data |  |
| 504 | 5 | No code uses the data |  |
