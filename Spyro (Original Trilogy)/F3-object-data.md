# Appendix F3: Object data of Spyro 3

The fields of the [object data](55-objects.md#object-data) for each class. The names of the blocks and types are in
[Behavior of objects](58-behavior.md). The type comes from the code of the class, the values in parentheses from all files.

- Bold: the offset. "×" and "distance" are in position units. A box or an object that is named by a number is the field at this offset.
- "sound": the number of a sound that the object plays, −1 in the file. The game writes it.
- "Not known" has the offsets of fields with values that the code of the class does not use directly. They can belong to a block in front of them.
- "hit" and "wander" blocks with the usual values are named also when the class does not use them.
- "No code uses the data": the class has values, but no code reads them.
- "Its code does not use the data": the class has code, but it never reads the block. Many of these objects share the block of another class,
  for example 130 the block of class 72 or 126.
- "No code uses it": the field has this value in the files, but no code of the level reads it.
- "The class has no code": the class does nothing itself. Other objects use its fields, or the values show the meaning.
- Classes without a value in their data are not in the table. All offsets are hexadecimal.
- [Gems, containers and eggs](56-items.md) has more about the classes of these objects.
- The names of the classes are in [Appendix E](E-classes.md#spyro-3).

| Class | Objects | Fields | Not known |
|---|---|---|---|
| 1 | 2044 | **10** u8[1] phase of its rocking on the ground |  |
| 3 | 81 | No code uses the data |  |
| 4 | 11 | **00** Home; **10** s16[1] distance at which it notices Spyro; **12** s16[1] attack distance; **14** farthest distance from home; **18** Path; **1C** hit |  |
| 5 | 6 | **00** Home; **0C** s16[1] attack distance; **0E** s16[1] length of its reach. Added to the attack distance; **18** u16[1] timer; **1A** s16[1] state that it takes after the present animation. 0: none; **1C** object (class 11); **20** object (-1); **24** hit |  |
| 7 | 15 | **00** object (class 4); **04** Path; **14** sound; **18** Box; **30** object (class 7, 4); **34** 0 or 128. No code uses it; **38** object (class 13); **3C** object (class 4) |  |
| 9 | 12 | Its code does not use the data |  |
| 11 | 8 | **00** Dialogue; **1C** pointer; **20** pointer; **24** u8[1] kind, 0 to 3. 3: it is not there; **25** u8[1] value for the shared counter 5C; **26** s16[1] point of path 28. 0: not set; **28** pointer; **2C** Path; **38** object (class 5, 17, 553); **3C** object (class 553); **40** object (class 11); **44** object (-1); **48** animation before the talk. −1: none; **4C** pointer; **50** Path; **54** Path; **5C** pointer; **60** u8[1] state before the talk. 255: none; **62** u8[1] animation before the talk. 255: none; **64** object (class 27); **68** Path; **6C** −1. No code uses it; **70** animation (-1, 2, 5); **74** object (class 11); **78** object (class 11); **7C** Path; **80** Path; **88** object (class 635); **90** object (class 582) |  |
| 12 | 1 | **00** Dialogue; **24** Path |  |
| 13 | 5 | **00** object (class 7); **04** object (class 4) |  |
| 14 | 8 | **00** Home; **0C** object (-1); **24** sound |  |
| 15 | 3 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **34** angle at which it stands for the talk; **38** Home; **44** object (class 991). −1: none; **5C** sound |  |
| 17 | 8 | **00** Home; **10** s16[1] distance at which it notices Spyro; **12** s16[1] attack distance; **14** farthest distance from home; **18** Path; **1C** hit |  |
| 18 | 4 | **00** Home; **0C** timer; **10** s16[1] attack distance; **12** s16[1] farthest distance from home; **14** Path; **18** object (class 26); **20** hit |  |
| 19 | 5 | **04** s16[1] distance at which it notices Spyro; **06** s16[1] attack distance; **08** object (class 20, 26); **0C** hit |  |
| 20 | 3 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** object (class 26, 19); **3C** −1. No code uses it; **40** object (class 182) |  |
| 21 | 3 | **00** Home; **0C** timer; **10** s16[1] attack distance; **12** s16[1] farthest distance from home; **14** Path; **24** sound; **28** Box |  |
| 22 | 2 | **00** object (-1); **0C** bits: the parts that are left, 10 in all |  |
| 24 | 8 | **00** Home; **0C** s16[1] speed after a hit; **10** vertical speed after a hit; **14** distance at which it runs from Spyro |  |
| 25 | 1 | **00** Path |  |
| 26 | 8 | **00** Home; **0C** s16[1] distance at which it starts to follow Spyro; **0E** s16[1] attack distance; **10** s16[1] farthest distance from home; **12** u8[1] state that it takes after the present animation. 0: none; **14** pointer; **24** object (class 26, 20, 18); **2C** pointer to the places where it can go |  |
| 27 | 1 | No code uses the data |  |
| 30 | 1 | **00** timer; **0C** hits that it can take; **10** object (class 1022); **14** object (class 1020) with the memory for the wave of its explosion; **18** 1. The game copies it to field 10 of class 83, where no code uses it; **1C** Fence; **20** Fence; **28** object (class 132) |  |
| 31 | 4 | **14** timer; **18** s16[1] 0; **1A** s16[1] kind, 0 to 3; **1C** Path; **20** Path; **24** Box; **3C** object[2] (class 43) that it brings; **44** Box |  |
| 38 | 2 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** Path; **28** Path; **3C** Box; **54** pointer; **58** pointer; **5C** u8[8] [texture](40-textures.md) of a beam, 8 bytes; **68** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 39 | 1 | **00** Dialogue; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** Box; **54** object (class 114); **58** −1. No code uses it |  |
| 40 | 7 | **00** Path; **18** attack distance; **1C** hit; **34** flight; **60** timer; **64** pointer; **68** number of the enemy. The gems for it are given only once; **6C** gems that Spyro gets for it |  |
| 41 | 4 | **00** Dialogue; **1C** pointer; **20** pointer; **24** 0, 1: which of her two talks. Each has a flag in the saved game, and she is gone after it; **28** Path; **2C** Path; **40** Box; **58** object (class 950); **5C** pointer; **60** pointer; **64** u8[8] [texture](40-textures.md) of a beam, 8 bytes; **70** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 43 | 11 | **0C** Path; **10** hit; **34** s16[1] 2: it is hidden at the start. The game then sets 1, and it does nothing until this is 0 |  |
| 44 | 2 | **00** Dialogue; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** pointer; **3C** pointer; **44** what he does. 0: waits for Spyro. 1: waits until object 54 is gone. 2: goes along path 3C when Spyro comes near; **54** object[2] that must be gone, one after the other. −1: none; **60** Box; **78** Box; **90** s16[1] 1: he belongs to the task of object 94; **94** object (class 114); **98** object (class 398); **9C** pointer; **A0** object (class 182) |  |
| 45 | 14 | **04** u8[3] set by the game; **07** u8[1] not 0: it swims once to the end of path 1C when Spyro is 0x1000 to 0x1800 away; **08** object (class 360, 271); **0C** flight; **1C** Path; **20** sound |  |
| 46 | 11 | **00** Wander; **18** hit |  |
| 48 | 1 | **04** pointer; **24** factor for the roll in a turn, 64 = the angle of the turn; **28** largest roll, 4096 = full circle; **2C** Path; **30** pointer; **34** Box; **4C** Path; **58** sound; **5C** −1. No code uses it |  |
| 50 | 17 | No code uses the data |  |
| 54 | 2 | **04** object (-1); **08** −1. No code uses it; **28** sound; **30** Box; **48** Box; **100** pointer; **104** pointer; **108** pointer; **14C** 0x3C0000, in the dialogue at 148; **15C** sound; **160** −1. No code uses it |  |
| 57 | 6 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **34** angle at which it stands for the talk; **38** Home; **44** object (class 991). −1: none; **48** timer |  |
| 60 | 5 | **00** Wander; **1C** hit |  |
| 61 | 15 | **00** Dialogue; **24** pointer; **28** pointer; **2C** Path; **30** Path; **34** first behavior. −1: none; **38** object (class 64); **3C** object (class 25); **44** u8[1] point of the path of object 3C. The camera looks from 0x2000 above it. 255: none; **46** u8[1] point of the path of object 3C at which it acts. 255: none; **48** u8[1] number of the animation. 255: none; **4A** s16[1] speed up; **4C** pointer; **50** Box; **68** Path |  |
| 62 | 9 | **00** Path; **14** s16[2] class of the ice around it when it is frozen; a value that the game sets; **18** hit |  |
| 64 | 16 | **00** Path; **08** object (class 61); **0C** point of the path of object 10 at which it starts. −1: none; **10** object (class 25); **14** pointer |  |
| 67 | 2 | **00** Home; **0C** Box; **24** Path; **28** Path; **2C** object (class 1013); **30** object (class 1013); **38** pointer |  |
| 69 | 8 | **04** object (class 203, 136); **10** pointer |  |
| 70 | 1 | **00** Dialogue; **24** pointer; **2C** object (class 988); **30** Path; **3C** object (class 514). No code uses it |  |
| 72 | 55 | Its code does not use the data |  |
| 73 | 6 | **04** object (class 178); **14** angle at rest; **20** s16[2] class of the ice around it when it is frozen; a value that the game sets; **24** hit; **3C** Path |  |
| 74 | 5 | **00** u8[24] its movement: speed, time and fall. The game sets it |  |
| 75 | 2 | **00** 1. No code uses it; **04** margin of box 08; **08** Box; **20** Home; **44** place when the task is done. 1: the first point of path 48. 0: the second; **48** Path; **4C** sound |  |
| 76 | 29 | **00** Box; **18** chance of a particle in one step, of 1024 |  |
| 79 | 1 | **00** 1. No code uses it; **04** margin of box 08; **08** Box; **20** Home; **48** Path; **4C** sound |  |
| 85 | 10 | **00** Home; **1C** object (class 229); **20** Box |  |
| 87 | 2 | **18** Box |  |
| 88 | 2 | **00** 0: it is there until the task has flag 4. 1: from flag 4 until flag 8; **04** pointer; **08** object (class 132); **1C** hit |  |
| 89 | 4 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **38** 1. No code uses it; **48** angle at which it stands for the talk; **4C** Home; **58** object that ends the visit. −1: none; **5C** pointer |  |
| 93 | 1 | **10** pointer; **14** pointer; **20** s16[2] class of the ice around it when it is frozen; a value that the game sets; **24** pointer; **28** pointer; **30** 19. No code uses it; **34** Box; **4C** Box |  |
| 96 | 3 | Its code does not use the data |  |
| 99 | 5 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **34** angle at which it stands for the talk; **38** Home; **44** object (class 991). −1: none; **80** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 103 | 1 | **00** Dialogue; **58** pointer; **5C** pointer; **60** object (class 660); **64** object (class 461); **6C** counter; **70** counter; **74** number of the counter on the screen. −1: none yet. Set by the game; **78** number of the counter on the screen. −1: none yet. Set by the game; **8C** flight; **A0** counter; **B8** Path; **C8** s32[6] point of the path of each racer, the last one is Spyro; **E0** object[5] (class 552), the other racers; **F4** s32[6] rounds of each racer; **10C** pointer; **134** timer; **148** pointer; **14C** pointer; **150** pointer; **154** pointer; **158** pointer; **15C** pointer; **178** angle at which Spyro stands at the start; **17C** Home; **188** hit; **1A4** s32[6] −1, one for each racer. No code uses it; **1BC** sound; **1C8** sound; **1CC** sound |  |
| 104 | 4 | **04** s16[1] time until it makes the next object; **06** s16[1] timer; **10** counter |  |
| 105 | 5 | **0C** s16[1] number of the animation; **0E** s16[1] its place in the order, 1; **10** object (class 105); **14** object (class 105); **18** object (class 105); **1C** object (class 105); **20** object (class 20); **24** pointer |  |
| 106 | 3 | **0C** Path; **24** 1: it goes back to its path after a time; **30** attack distance; **48** object (class 43) |  |
| 109 | 2 | **00** Dialogue; **34** object (class 109); **38** u8[1] number of the brother, 0 or 1; **3C** Path; **44** pointer; **48** object (class 1020) with the memory for the wave of its explosion; **50** object to which it flies; **54** object to which it flies; **58** object (-1); **60** Home; **74** angle at which it stands for the talk; **78** object (class 974) |  |
| 110 | 33 | **00** Home; **10** s16[1] speed of the fall |  |
| 113 | 12 | **00** Wander; **18** hit |  |
| 114 | 2 | **38** Path; **3C** Path; **44** 0 or 1. No code uses it; **48** object (class 44, 39); **4C** Home; **5C** 0 or 4. No code uses it; **60** 92 or 127. No code uses it; **78** pointer; **7C** number of the counter on the screen. −1: none yet. Set by the game |  |
| 115 | 14 | No code uses the data |  |
| 117 | 1 | **00** Dialogue; **30** pointer; **34** pointer; **38** pointer; **3C** pointer; **40** pointer; **44** pointer; **48** pointer; **4C** pointer; **50** pointer; **54** pointer; **58** pointer; **5C** pointer; **60** object (class 251); **64** object (class 461); **6C** −1. No code uses it; **70** counter; **74** number of the counter on the screen. −1: none yet. Set by the game; **78** −1. No code uses it; **8C** flight; **A0** counter; **B8** Path; **C8** s32[7] point of the path of each racer, the last one is Spyro; **E4** object[6] (class 379), the other racers; **FC** s32[7] rounds of each racer; **118** pointer; **140** 0x3C0000, in the dialogue at 13C. The game sets the low half to 0; **184** angle at which Spyro stands at the start; **188** Home; **194** hit; **1B0** s32[7] −1, one for each racer. No code uses it; **1CC** gems that Spyro gets for the win |  |
| 118 | 4 | **08** time between two throws; **0C** Box; **24** object (class 118); **28** angle at rest. −1: the angle of the object; **2C** Path; **30** Path; **34** hit |  |
| 119 | 5 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **38** s16[2] class of the ice around it when it is frozen; a value that the game sets; **3C** Path; **40** object (class 67, 158, 93); **44** object (class 314); **48** object (class 314); **50** counter; **54** counter; **60** Box; **7C** object (class 182) |  |
| 122 | 19 | **00** Wander; **28** hit |  |
| 123 | 5 | **04** object (class 1001); **08** [ground animation](42-ground-animation.md); **0C** common sound. −1: none |  |
| 126 | 6 | **00** Dialogue; **44** Path; **4C** Wander; **64** timer; **68** what it does until timer 64 ends. 1: animation 5, 180 to 240 ticks. 0: animation 0, 120 to 180 ticks; **70** number of the round, 0 to 2; **74** s16[1] step of the task, 0 to 9; **78** s32[8] groups of the steps 2 to 9. The step ends when the group is gone; **9C** Box; **B4** Box; **CC** Box; **E4** Box; **104** object (class 110) to which it turns; **108** object (class 133) |  |
| 127 | 5 | Its code does not use the data |  |
| 128 | 14 | **00** object (class 48) |  |
| 129 | 8 | **00** pointer |  |
| 130 | 18 | Its code does not use the data |  |
| 132 | 76 | **00** s16[1] number of the egg in the level; **02** s16[1] timer; **04** s16[1] counter on the screen. −1: none; **06** s16[1] angle. −1: not set; **14** s16[1] sound |  |
| 133 | 8 | **00** Home; **20** pointer; **24** attack distance; **28** hit |  |
| 135 | 1 | **00** Dialogue; **44** u8[12] number of the talk for each step 60; **5C** Path; **64** mode of the talk; **6C** number of the present object of list 70. −1: none; **70** object[2] with which it works, one after the other |  |
| 136 | 6 | **00** 1: it throws only when Spyro is in box 14; **04** throws that are left. 0: it starts again with 3; **08** Home; **14** Box; **2C** Fence; **30** Path; **34** object (class 74); **44** hit |  |
| 137 | 2 | **00** animation (1, 2); **04** first frame of the part of the animation. −1: all; **08** last frame of the part of the animation. −1: all; **0C** Path; **14** object (class 282); **18** common sound. −1: none |  |
| 138 | 20 | **00** hit; **18** Path; **2C** 1: it is hidden until another object starts it, and hides again when it is defeated |  |
| 139 | 7 | **04** hit |  |
| 140 | 13 | **00** Path; **18** attack distance; **1C** hit; **34** flight; **54** 1: it shoots after time 58; **5C** 1: it changes its speed after time 60; **60** timer; **64** pointer; **6C** 150. No code uses it |  |
| 144 | 4 | **00** Dialogue; **3C** pointer; **40** Path |  |
| 148 | 13 | **00** hit; **18** Path; **1C** distance at which it stops; **20** attack distance |  |
| 152 | 2 | No code uses the data |  |
| 153 | 8 | **00** Box; **24** lowest height. The game adds the height of the ground; **28** range of its height; **30** Home; **3C** hit |  |
| 154 | 8 | **00** object[2] (class 138), the rhynocs that must be gone; **08** pointer; **10** pointer |  |
| 155 | 36 | **00** Wander; **28** behavior. 0: it walks around home. 2: it stands; **30** Path; **34** attack distance; **38** 1: it attacks only when Spyro is not higher than 200 above it; **42** u16[1] number of the step of four in which it looks for Spyro; **44** pointer; **48** 1: it does not attack Spyro; **50** object (class 103); **54** 1: it attacks only when Spyro is not lower than 300 below it |  |
| 157 | 13 | **00** timer |  |
| 158 | 1 | Its code does not use the data |  |
| 159 | 4 | No code uses the data |  |
| 160 | 4 | **00** object (class 159) |  |
| 161 | 12 | **00** hit |  |
| 167 | 6 | **00** Dialogue; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** object (class 55); **3C** pointer; **40** pointer; **44** pointer; **48** pointer; **4C** pointer; **50** pointer; **54** pointer; **58** pointer; **5C** pointer; **60** pointer; **64** pointer; **68** pointer; **70** Box; **88** object[12] that it watches in its steps. −1: none; **B8** Box; **D0** object[4] that it watches in its last steps. −1: none; **E0** u8[3] number of the talk after each of its three steps; **E3** u8[1] timer; **E4** pointer; **E8** pointer; **EC** sound |  |
| 168 | 11 | **00** Home; **0C** object (class 168); **24** sound |  |
| 174 | 12 | **00** s32[3] place of the target from the object; **0C** pointer to the target that gets its hits, set by the game |  |
| 175 | 20 | **00** object (class 341); **04** timer; **08** object (class 175, 185); **0C** s16[1] attack distance. 0: it does not attack; **0E** s16[1] distance at which it notices Spyro; **10** Path; **14** Path; **18** Path; **1C** Path |  |
| 177 | 2 | **00** object (class 132), the egg in the cage |  |
| 179 | 2 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** object (class 988); **2C** −1. No code uses it; **30** −1. No code uses it; **34** Path; **38** Path |  |
| 180 | 2 | **00** Dialogue; **24** pointer; **28** pointer; **2C** Path; **30** animation (0, 1) |  |
| 183 | 3 | **00** Box; **30** s16[2] class of the ice around it when it is frozen; a value that the game sets; **34** pointer; **38** s16[1] time between two attacks; **3A** s16[1] timer; **3C** hit |  |
| 184 | 14 | **00** pointer; **0C** pointer |  |
| 185 | 2 | **00** Dialogue; **4C** pointer; **50** pointer; **54** pointer; **58** pointer; **5C** pointer; **60** Path; **70** object (class 1020) with the memory for the wave of its explosion; **74** object (class 220); **78** object (class 175); **7C** object (class 175); **80** object (class 220); **84** object (class 175); **88** object (class 220); **8C** object (class 297); **90** object (class 220); **94** object (class 220); **98** Path; **9C** Path; **AC** object (class 956); **B0** object (class 956); **B4** object (class 341); **B8** object (class 341) |  |
| 188 | 8 | **00** hit; **18** distance of its wave. −1: none; **34** Path; **38** 1, 2: a special start animation; **3C** object (class 222); **40** s16[1] step of its animations when object 3C comes near; **42** s16[1] height of box 44; **44** Box; **68** 6000 or 8000. No code uses it; **6C** 5000 or 8000. No code uses it; **70** 9216. No code uses it; **74** object (class 132) |  |
| 189 | 20 | **00** hit; **20** pointer; **24** behavior. 1: it waits until object 28 is gone. 2: it sleeps first. 3: it stands on the ground; **28** object (class 189); **2C** Box; **44** time until it goes away after a hit. 0: the usual time |  |
| 190 | 4 | **00** Home; **0C** s16[1] distance at which it stops the attack; **0E** s16[1] attack distance; **14** Fence; **18** hit |  |
| 192 | 6 | No code uses the data |  |
| 196 | 5 | **00** Wander |  |
| 198 | 11 | **00** Dialogue; **24** pointer; **28** object (class 988, 1001, 951); **2C** number of the price of Moneybags. −1: none; **30** animation (-1 to 11) |  |
| 199 | 8 | **0C** pointer; **14** pointer; **18** pointer; **1C** angle on its circle. −1: not set; **20** object (class 199); **28** pointer; **2C** hit |  |
| 201 | 245 | **18** pointer |  |
| 202 | 41 | **18** pointer |  |
| 203 | 41 | **18** pointer |  |
| 204 | 5 | **00** object (class 542, 203); **04** Path; **1C** 1: it starts at once; **20** sound |  |
| 205 | 4 | **18** pointer; **1C** object (class 212); **20** counter; **2C** number of the hint text. −1: none |  |
| 206 | 2 | **00** Path |  |
| 207 | 12 | **18** sound; **1C** pointer |  |
| 209 | 92 | **00** 0, 2, 48 or 480. No code uses it |  |
| 212 | 4 | **08** object (class 205) |  |
| 213 | 1 | **00** angle that it gets when it breaks |  |
| 214 | 1 | **00** angle that it gets when it breaks |  |
| 217 | 3 | **00** Path; **0C** Home; **20** pointer; **24** number of the step of the game for which it waits; **28** Box; **30** s16[1] speed of its jumps; **40** object (class 402); **44** pointer; **48** timer |  |
| 218 | 6 | **00** object (class 638); **08** Path; **10** common sound, the note of the bell; **14** sound |  |
| 220 | 18 | **10** s16[1] distance between two parts of the stack; **12** s16[1] animation that it starts when the stack is gone. −1: none; **14** sound |  |
| 222 | 5 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **30** 1: it reacts when object 34 is gone; **34** object (class 188); **40** Box; **58** Path; **5C** counter; **60** object (class 1004); **68** Path; **88** object[3], removed together; **98** pointer; **A0** Path; **A8** pointer; **B0** s32[9] timers of its effects, one for each point of path A0; **DC** sound |  |
| 223 | 1 | Its code does not use the data |  |
| 224 | 14 | **00** Path; **08** flight; **18** pointer; **30** Super Bonus Round: number of the enemy. The gems for it are given only once; **34** Super Bonus Round: gems that Spyro gets for it. The code of Mushroom Speedway does not use it; **3C** object (class 377); **4C** sound |  |
| 225 | 6 | **00** bits. 1: it waits until Spyro is in the box or object 50 is gone. 4: other enemies do not wake it; **08** Home; **14** Path; **18** pointer; **20** Box; **38** Box; **50** object (class 225, 231); **58** Fence; **5C** Fence; **60** hit |  |
| 226 | 15 | **00** Wander; **28** behavior. 0: it walks around home. 2: it stands; **30** Path; **34** attack distance; **42** u16[1] number of the step of four in which it looks for Spyro; **44** pointer; **50** object (class 251) |  |
| 228 | 8 | **00** Wander; **18** hit |  |
| 229 | 9 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **28** Path; **34** object (class 182) |  |
| 230 | 2 | **00** hit; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** object (class 132); **38** number of the thief, 0 or 1; **3C** pointer; **44** pointer; **48** object (class 230) |  |
| 231 | 11 | **04** Path; **08** Box; **20** object (class 225); **24** hit |  |
| 233 | 1 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **2C** 4. No code uses it |  |
| 236 | 1 | **00** first number of the common sound. The layout of class 1016; no code uses it; **04** last number; **08** shortest time between two sounds; **0C** longest time between two sounds; **18** sound |  |
| 238 | 9 | **00** distance at which it notices Spyro; **04** attack distance; **08** 60. No code uses it; **0C** hit |  |
| 239 | 12 | **10** pointer; **14** pointer; **20** s16[2] class of the ice around it when it is frozen; a value that the game sets; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** object (class 93); **38** object (class 314); **3C** object (class 314); **44** pointer; **48** pointer; **50** object (class 119); **5C** Box; **74** Box |  |
| 240 | 1 | **00** −1. No code uses it; **10** Path; **18** object (class 440); **24** −1. No code uses it; **2C** Home |  |
| 241 | 9 | **00** Wander; **18** timer |  |
| 242 | 1 | **00** Dialogue; **48** object (class 243); **4C** object (class 232); **50** object (class 1022); **54** Path; **5C** counter on the screen. −1: none |  |
| 243 | 1 | **00** Path; **04** Path |  |
| 246 | 16 | **00** distance at which it notices Spyro; **04** distance at which it stops; **08** attack distance; **0C** time between two attacks; **10** hit; **28** Home; **34** Fence |  |
| 248 | 4 | **00** Home; **14** s16[1] angle from Spyro while Spyro turns it; **18** object (class 248); **1C** object (class 248) |  |
| 249 | 5 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **28** object (class 253, 238); **2C** object (class 253); **30** u8[1] state before the talk; **31** u8[1] animation before the talk; **32** u8[1] 1: Spyro has hit it; **33** u8[1] kind, 0 to 3; **38** object (class 347); **3C** object (class 347); **40** −1. No code uses it; **44** pointer |  |
| 251 | 1 | **04** object (class 461); **08** −1. No code uses it; **28** sound; **30** Box; **48** Box; **100** pointer; **104** pointer; **108** pointer; **14C** timer; **15C** sound; **160** counter |  |
| 252 | 8 | **04** object (class 249); **1C** pointer |  |
| 253 | 12 | **00** behavior, 0 to 6; **04** pointer; **08** Path; **0C** hit; **28** Box; **40** Box; **58** attack distance. −1: none; **5C** object (class 249, 238, 253); **60** sound |  |
| 254 | 1 | **04** timer; **08** timer; **0C** timer; **28** object (class 273); **30** sound; **34** pointer |  |
| 256 | 1 | **00** Dialogue |  |
| 257 | 7 | **04** hit; **1C** attack distance |  |
| 258 | 3 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **2C** −1 or 18. No code uses it; **34** Path; **38** object[72] of the game, 8 in each row. Their content drops at the end. −1: none |  |
| 259 | 5 | **00** hit; **18** Home; **24** Path; **28** number of the object. Its animation is this number + 13; **2C** object (class 333); **30** pointer |  |
| 262 | 7 | **00** hit; **18** distance at which it notices Spyro; **1C** attack distance; **20** s16[1] time between two attacks; **22** s16[1] timer; **24** Path; **28** behavior; **2C** −1. No code uses it; **30** object (class 262, 365); **34** Wander; **54** angle that it guards. Used with behavior 2 |  |
| 263 | 20 | **00** hit; **18** attack distance; **1C** near distance; **20** height of its flight above the ground; **28** s16[1] size, 256 = full size; **2A** s16[1] behavior. 1: it attacks at any distance. 2: it cannot be hurt; **2C** Home; **38** Fence; **44** pointer; **48** pointer |  |
| 264 | 48 | **00** Wander; **28** 1: it stands. 0: it walks around home; **2C** hit |  |
| 266 | 2 | **18** object (class 362); **20** object[4] (class 548), the plates of the task. −1: none; **30** Box; **48** object (class 266) |  |
| 268 | 1 | **1C** factor for the roll in a turn, set by the game; **20** largest roll, set by the game; **24** Path; **28** Path; **2C** Box; **44** Path |  |
| 269 | 8 | **00** Home; **14** Path; **24** object (-1) |  |
| 270 | 3 | **10** −1. No code uses it; **1C** sound; **24** distance of the camera. 0: 2900. 1: 2000 |  |
| 271 | 7 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **2C** object (class 271); **30** pointer; **34** Path |  |
| 272 | 48 | **00** Dialogue; **08** pointer to its light. Set by the game; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** u8[4] byte 2: 1: she waits here to talk to Spyro. The game sets 0 when they have talked. Byte 3: angle, set by the game; **30** angle of Spyro when he comes back here. 0: the angle of the object; **3C** object to which it turns. −1: Spyro; **40** Path |  |
| 273 | 1 | **00** Dialogue; **24** object (class 300); **28** object (class 3); **2C** Box |  |
| 277 | 1 | **00** Dialogue; **3C** pointer; **40** pointer; **44** object (class 531); **48** Path; **50** counter on the screen. −1: none; **54** Path |  |
| 279 | 1 | **10** Path; **14** flight; **24** Box; **3C** sound |  |
| 280 | 7 | **00** pointer |  |
| 282 | 1 | **00** Path; **04** sound |  |
| 286 | 3 | **00** time at which its cycle starts; **04** time that it is open; **08** time that it is closed. 0: always open |  |
| 287 | 24 | **00** time at which its cycle starts; **04** time that it is open; **08** time that it is closed. 0: always open |  |
| 289 | 5 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **2C** number, 1 to 4. No code uses it; **30** object (class 961) |  |
| 291 | 1 | **00** pointer; **04** object (class 248); **08** object (class 248) |  |
| 292 | 2 | **00** pointer |  |
| 295 | 16 | **00** Home; **0C** s16[1] distance at which it notices Spyro; **0E** s16[1] attack distance; **14** object (class 295); **18** Fence; **1C** hit |  |
| 297 | 16 | **00** u8[1] number of the path in object 04; **01** u8[1] speed of the fall; **02** s16[1] timer; **04** object (class 297); **08** object (class 185); **0C** Fence; **10** Fence; **14** Fence; **18** Fence; **1C** Fence; **20** pointer |  |
| 298 | 9 | **00** Home; **10** Path; **14** hit; **34** 0: it leaves a butterfly after a hit. 1: it leaves an extra life, and flees faster |  |
| 299 | 11 | **0C** object (class 1020) with the memory for the wave of its explosion |  |
| 300 | 1 | **18** object (class 254); **1C** 35. No code uses it; **20** sound |  |
| 301 | 12 | **00** hit; **18** Path; **20** attack distance; **24** near distance; **34** 1: it waits until Spyro is in box 38 or 50; **38** Box; **50** Box; **68** s16[1] 0; **6A** s16[1] speed up after a hit; **6C** 1: it stays at its place; **70** object (class 999); **74** timer; **78** sound of the fall |  |
| 302 | 6 | **00** Wander; **18** hit |  |
| 303 | 13 | **00** 1: it is one of the racers. 0: a target of the flight; **04** sound; **08** pointer; **0C** pointer; **10** pointer; **14** pointer; **38** turn speed; **3C** largest turn speed; **44** number of rounds that are done; **50** object (class 349); **54** pointer; **58** number of the racer, 0 to 4; **5C** pointer |  |
| 305 | 3 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **2C** object (class 542); **30** object (class 1023); **34** Path; **38** Path; **40** object (class 1023) |  |
| 313 | 1 | **00** Dialogue; **50** pointer; **54** object (class 461); **58** pointer; **5C** counter; **64** counter; **94** counter; **98** counter; **9C** object (class 461); **A0** object (class 54) |  |
| 316 | 9 | **00** hit; **18** attack distance; **1C** pointer; **24** pointer |  |
| 317 | 2 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** object (class 336); **2C** Path; **34** timer; **38** angle to which it turns the cannon; **3C** height to which it turns the cannon; **44** object (class 999) |  |
| 322 | 9 | **00** Box; **18** chance of a particle in one step, of 1024 |  |
| 325 | 5 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** object (class 272) |  |
| 329 | 16 | **00** sound |  |
| 330 | 8 | **00** pointer; **14** pointer; **18** sound |  |
| 331 | 8 | **04** hit |  |
| 333 | 1 | **00** Dialogue; **34** hit; **4C** Path; **50** Path; **54** object[5] that it starts, one after the other. −1: none; **68** Home; **7C** 128. No code uses it; **90** pointer; **94** pointer |  |
| 334 | 12 | **08** pointer; **10** sound; **14** 1: it starts object 30 when it is in box 18; **18** Box; **30** object (class 999) |  |
| 336 | 4 | **14** sound; **20** angle to which it turns. −1: none; **24** height to which it turns. −1: none; **30** u8[8] [texture](40-textures.md) of a beam, 8 bytes; **38** pointer |  |
| 338 | 50 | **04** 1: it is there only in the race; **08** u16[1] first point of the race between which it is hidden. 0: none; **0A** u16[1] last point of the race between which it is hidden; **0C** object, Hunter in the race. −1: none |  |
| 339 | 16 | **00** kind of the key. −1: not known yet; **04** 1: it makes no class 272; **08** counter |  |
| 341 | 6 | **04** object (class 220) |  |
| 346 | 1 | No code uses the data |  |
| 347 | 2 | Its code does not use the data |  |
| 348 | 11 | **00** Box; **18** chance of a particle in one step, of 1024 |  |
| 349 | 54 | **00** object (class 349); **04** 1: Spyro must fly through 4 of these rings |  |
| 350 | 12 | **00** object (class 185); **0C** hit |  |
| 351 | 1 | **00** Home; **0C** hit; **24** Path; **80** counter; **A0** sound; **A4** Path; **A8** u8[13][8] thirteen [textures](40-textures.md) of the beams of his attacks, 8 bytes each. The wave of an explosion (class 994) uses 0 to 4 and 5 to 9 in turn: two pictures of the same five beams |  |
| 353 | 15 | **00** Home; **14** Path; **18** Path; **1C** pointer; **24** pointer; **28** hit; **44** height around which it flies; **48** bits. 1: it attacks only after it is told |  |
| 354 | 24 | No code uses the data |  |
| 360 | 7 | **00** timer; **04** Path; **08** flight; **18** hit |  |
| 362 | 1 | **00** Path; **04** object (class 266); **08** object[4] (class 566) that it wakes, one after the other; **18** number of the present object of list 08; **24** object[4] (class 548), the plates of the task; **34** number of the present object of list 38; **38** object[4] that it opens, one after the other; **48** path[4] places of the camera, one for each object of list 38; **5C** Box; **7C** object (class 305); **80** Box |  |
| 363 | 4 | **00** pointer |  |
| 364 | 17 | **14** u16[1] first point of the race between which it is hidden. 0: none; **16** u16[1] last point of the race between which it is hidden |  |
| 365 | 7 | **00** hit; **18** attack distance; **1C** 4096. No code uses it; **20** Path; **24** Fence; **3C** object (class 365). −1: none. No code uses it; **44** object (class 269) |  |
| 366 | 21 | **00** u8[1] behavior, 0 to 3; **02** s16[1] ground animation. −1: none; **04** timer; **14** Box; **2C** object (class 366, 620, 410); **30** object (class 180, 410, 366); **34** pointer; **38** hit; **50** sound; **54** Path |  |
| 368 | 4 | **28** hits that Sparx can take. Set by the game; **30** s16[1] timer; **34** counter on the screen. −1: none; **3C** 1: it shoots at present; **40** counter; **48** sound |  |
| 374 | 133 | **00** hit; **18** u16[1] bits. 1: it wakes up at distance 1A. 2: it wakes up when Spyro is in box 20. 4: a hit wakes its group; **1A** s16[1] distance; **20** Box; **38** pointer; **3C** Home |  |
| 376 | 1 | **00** Dialogue; **24** pointer; **44** object (class 48). −1: he goes away at the start |  |
| 377 | 1 | **00** Dialogue; **24** Path; **28** Home; **3C** angle at which Spyro stands at the start; **44** number of the counter on the screen. −1: none yet. Set by the game; **4C** sound; **50** hit; **6C** pointer; **70** sound |  |
| 379 | 6 | **00** Wander; **18** hit; **30** flight; **44** pointer; **4C** pointer; **50** pointer; **54** pointer; **58** pointer; **5C** pointer; **60** pointer; **74** pointer; **7C** number of the enemy, 0 to 5. It gives its color and its speed; **A8** object (class 117); **AC** pointer; **B0** sound |  |
| 382 | 53 | **00** Home; **0C** what Sparx gets. 0: 2 hits, 6 at most. 1, 3, 5: 9 uses of a power. 2, 6: a power for 1500 steps. 4: 300 units of a power. It blinks if 6; **20** 1024. No code uses it; **24** 140. No code uses it; **28** Wander; **40** s16[1] distance at which it flies from Spyro; **42** s16[1] distance at which it comes back |  |
| 384 | 4 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **2C** Path; **30** Path; **34** object (class 384); **38** Box; **54** object (class 384); **58** object (class 389); **5C** object (class 384) to which the mushroom tops that he throws belong |  |
| 385 | 1 | **00** Dialogue |  |
| 387 | 1 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** object (class 366); **28** object (class 659); **2C** object (class 665); **30** Path |  |
| 388 | 5 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** Path; **28** object (class 366) |  |
| 390 | 6 | **04** time between two enemies. 0: 15; **08** group (0 to 6); **0C** hits that it can take; **10** object (class 567); **18** pointer |  |
| 391 | 7 | **00** Home; **0C** Wander; **24** timer |  |
| 395 | 1 | **00** Path; **28** Path |  |
| 398 | 1 | **00** object (class 132) |  |
| 401 | 1 | **00** Home; **0C** hit; **24** Path with one point, the center of the arena; **60** object (class 488); **6C** s16[1] tries without its first attack. Each one makes the attack more probable by 30 of 100; **70** s16[1] tries without its second attack. Each one makes it more probable by 30 of 100; **74** s32[3] distances of its shock waves. −1: none; **A8** counter; **B0** Path; **BC** sound |  |
| 402 | 1 | Its code does not use the data |  |
| 408 | 4 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** −1. No code uses it |  |
| 410 | 10 | **00** Home; **0C** Fence; **10** timer; **14** object (class 366); **18** hit |  |
| 415 | 1 | **14** Home; **38** Path; **58** counter; **60** pointer to six places: s32[3] for each one, relative to the object of class 697 that breaks. Its pieces (class 327) start there; **64** counter; **68** counter; **74** hit; **B8** pointer to the directions of 32 pieces (class 361) of an explosion: u8[2] for each one, the angle around z and the angle up or down |  |
| 416 | 2 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **34** Path; **38** Path; **3C** Path; **40** Box; **58** Box; **70** Box |  |
| 418 | 41 | **00** hit; **18** Home; **30** object (class 538); **34** object (class 708); **38** object (class 418); **3C** timer; **40** Path; **44** Box; **5C** timer |  |
| 419 | 1 | **00** Path; **04** object (class 443); **08** object (class 238) |  |
| 420 | 5 | **00** number of its place around the building, 0 to 23. No code uses it; **04** object (class 258); **08** timer; **0C** s16[2] side of the building on which Spyro is, set by the game; its own side, 0 to 8. It is hidden if Spyro is on a far side; **10** object[4] (class 420), blocks of the tank game; **20** object[10] (class 422). They must be gone first. −1: none; **48** object[3] (class 258). −1: none; **54** Path; **58** Path; **5C** Path; **60** Path; **64** pointer |  |
| 421 | 51 | **00** s16[2] number of its place around the building, 0 to 23; its floor, 0 to 2. The pieces into which it breaks copy both; **04** −1: it is not in the grid of the blocks. The game sets this when it breaks; **0C** u8[2] state of its fire; **0E** u8[1] side of the building on which it is, 1 to 8. It is hidden if Spyro is on a far side. 0: never hidden; **10** object (class 422, 420); **14** object (class 420) |  |
| 422 | 11 | **00** number of its place around the building, 0 to 23. No code uses it; **04** object (class 258). −1: none; **08** timer; **0C** u8[2] how far it can turn to one side now; the same when no block is beside it; **10** timer; **14** object (class 420); **18** pointer |  |
| 424 | 1 | **00** u8[24] its movement: speed, time and fall. The game sets it |  |
| 425 | 3 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** Path; **28** Path; **3C** Box; **54** pointer; **58** pointer; **5C** u8[8] [texture](40-textures.md) of a beam, 8 bytes; **68** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 428 | 10 | **18** pointer |  |
| 429 | 7 | **00** u8[1] 1: it notices Spyro from farther away; **01** u8[1] 1: it falls to the ground at the start. 2: it falls to the ground from above; **02** s16[1] speed of the fall; **10** timer; **14** object (class 420) |  |
| 431 | 5 | **00** Home; **14** pointer |  |
| 432 | 1 | **00** Dialogue; **24** pointer; **2C** object (class 988); **30** Path; **38** Path; **3C** object (class 514) |  |
| 433 | 9 | **00** hit; **18** object (class 538); **1C** s16[1] distance at which it notices Spyro; **1E** s16[1] attack distance |  |
| 434 | 1 | **00** Dialogue; **2C** object (class 988); **30** Path; **38** Path; **3C** object (class 514) |  |
| 435 | 1 | **00** Dialogue; **1C** pointer; **20** pointer; **24** pointer; **2C** object (class 988); **3C** object (class 514) |  |
| 436 | 1 | **00** Dialogue; **1C** pointer; **20** pointer; **24** pointer; **2C** object (class 988); **3C** object (class 514) |  |
| 438 | 10 | **00** hit; **18** object (class 538); **28** Path; **2C** s16[1] distance at which it notices Spyro; **2E** s16[1] attack distance; **30** object (class 438); **34** 0 or 2. No code uses it |  |
| 440 | 1 | **08** Path; **0C** object (class 1020) with the memory for the wave of its explosion; **3C** Path; **40** Path; **44** object (class 240); **54** object (class 132) |  |
| 443 | 1 | **00** Path; **04** object (class 419). No code uses it; **08** object (class 238). It goes away when this object is gone; **0C** Path |  |
| 446 | 2 | **00** Home; **14** hits that it can take; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **34** pointer; **44** pointer; **78** number of the attack. −1: none; **80** object (class 446) |  |
| 449 | 3 | **00** Dialogue; **18** pointer; **1C** pointer; **20** Box; **38** object (class 446); **3C** object (class 446); **40** object (class 132); **48** pointer; **60** counter on the screen. −1: none |  |
| 450 | 4 | **00** s16[2] number of its place around the building, 0 to 23; its floor, 0 to 2. The pieces into which it breaks copy both; **04** −1: it is not in the grid of the blocks. The game sets this when it breaks; **0C** u8[2] state of its fire; **0E** u8[1] side of the building on which it is, 1 to 8. It is hidden if Spyro is on a far side. 0: never hidden; **10** object (-1); **14** object (class 420) |  |
| 452 | 26 | **00** Home; **0C** object (-1); **24** sound |  |
| 453 | 4 | **00** object (class 588, 617, 622); **04** object (class 961) |  |
| 458 | 8 | **00** Home; **18** hit; **30** object (class 148, 161) |  |
| 460 | 12 | **00** time of the power; **08** kind of the power; **20** sound |  |
| 461 | 16 | **00** kind of the board. 1, 2: it has a whirl of class 462; **04** object (class 54, 660, 251); **08** −1. No code uses it; **28** sound; **30** Box; **48** Box |  |
| 466 | 3 | **04** object (-1); **1C** pointer |  |
| 468 | 1 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **28** Path; **30** object (class 182); **34** Path; **38** Path |  |
| 475 | 7 | **04** Path; **08** Path; **10** object (class 507); **14** Box; **2C** pointer |  |
| 477 | 12 | **04** object (class 977); **08** pointer |  |
| 478 | 7 | **04** object (class 977); **08** pointer |  |
| 487 | 4 | **00** Dialogue; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** pointer; **34** pointer; **38** pointer; **3C** pointer; **40** Path; **44** object (class 595, 220); **4C** s16[1] number of the enemies in the first round; **4E** s16[1] number of the enemies in the second round; **54** object (class 1022); **58** pointer; **5C** Box |  |
| 488 | 1 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** Path; **30** object (class 401) |  |
| 489 | 1 | **04** object (class 417) |  |
| 490 | 6 | **00** Home; **0C** Fence; **14** object (class 490); **18** pointer |  |
| 492 | 10 | **04** pointer; **08** object (class 977) |  |
| 493 | 53 | **04** object (class 977) |  |
| 494 | 17 | **04** object (class 977) |  |
| 495 | 17 | **00** Wander; **18** timer; **1C** hit |  |
| 496 | 21 | **00** 1: it does not use object 08; **04** 1: it comes out of the ground when it is told; **08** object (class 526); **0C** Path; **10** Box; **3C** pointer; **40** object (class 132) |  |
| 497 | 1 | **00** Home |  |
| 498 | 4 | **00** object (class 505, 527, 70) |  |
| 499 | 2 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **28** object (class 524); **2C** object (class 988); **30** Path |  |
| 502 | 2 | **00** sound |  |
| 505 | 2 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **2C** object (class 988); **30** Path; **3C** −1. No code uses it |  |
| 506 | 2 | **00** pointer; **04** object (class 132); **14** Path; **18** hit |  |
| 507 | 7 | **04** object (class 475); **0C** hit; **24** pointer |  |
| 509 | 4 | **10** pointer; **14** pointer; **20** pointer |  |
| 514 | 3 | **0C** pointer |  |
| 516 | 8 | **04** pointer |  |
| 517 | 5 | **00** −1. No code uses it; **04** Path; **18** hit; **30** number of the enemy. The gems for it are given only once. 4: it does not attack; **34** gems that Spyro gets for it |  |
| 518 | 13 | **00** object (class 653); **04** point of the race at which it appears. 0: always there; **08** point of the race at which it goes away. 0: never; **0C** Path |  |
| 519 | 1 | **00** Path; **04** object (class 132); **14** Path; **18** hit |  |
| 520 | 1 | No code uses the data |  |
| 521 | 4 | **00** Home; **0C** field 0C of the butterfly in object 2C. 0: 1 to 3 at random; **10** hits that it can take; **14** s16[1] distance at which it notices Spyro; **16** s16[1] attack distance; **18** s16[1] farthest distance from home; **1A** s16[1] state that it takes after the present animation. 0: none; **2C** object (class 382) |  |
| 523 | 14 | **08** pointer; **0C** pointer; **10** object (class 487); **1C** hit; **34** object (class 597) |  |
| 524 | 1 | Its code does not use the data |  |
| 525 | 6 | **00** 1: it searches the ground from higher up; **04** object (-1); **1C** pointer |  |
| 526 | 16 | **00** Home; **0C** depth of its movement; **18** 1: it goes down when Spyro stands on it; **1C** Path |  |
| 527 | 1 | **00** Dialogue; **24** pointer; **2C** object (class 988); **30** Path; **3C** object (class 514) |  |
| 528 | 25 | **04** timer |  |
| 529 | 1 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **30** sound |  |
| 531 | 1 | **00** Wander |  |
| 533 | 8 | **00** pointer that the game sets: with the substate 99 it takes the `hits` of this object. The block is that of class 1011; **04** s32[3] field of class 1011; **14** pointer |  |
| 536 | 1 | **00** Dialogue; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **30** radius of his circle around the first point of path 24. Around Spyro: half of it |  |
| 538 | 1 | **00** Dialogue; **28** object (class 976); **2C** object (class 438); **3C** Path; **40** Path; **44** Path; **48** Path; **4C** Path; **50** Path; **54** object (class 418); **58** object (class 433). No code uses it; **5C** object (class 418). No code uses it; **60** Box; **78** Box; **94** Path; **A8** Box; **C0** Path; **C4** object (class 418); **C8** object (class 433); **CC** object (class 418); **D0** object (class 418); **D4** object (class 654); **D8** object (class 646); **DC** object (class 182); **E0** object (class 643); **E4** object (class 1023); **E8** Path |  |
| 539 | 12 | **00** timer; **04** pointer; **08** sound |  |
| 540 | 6 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** pointer; **28** pointer; **2C** pointer; **30** object (class 754, 1023, 969); **34** pointer; **38** object (class 546, 549); **3C** object (class 549) |  |
| 542 | 4 | **00** object (class 542); **04** object (class 542); **08** object (class 542); **0C** object (class 542); **20** object (class 204); **24** object (class 204); **28** object (class 204) |  |
| 544 | 6 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** −1. No code uses it |  |
| 545 | 18 | **10** object (class 384); **14** timer |  |
| 546 | 6 | **0C** Fence; **10** hit; **28** object (class 546) |  |
| 548 | 4 | **00** animation (13, 15, 16, 17); **04** object (class 362); **0C** common sound |  |
| 549 | 6 | **04** pointer; **08** hit |  |
| 550 | 141 | **00** object (class 972). −1: none; **04** hit; **1C** u16[1] bits. 1: it wakes up at distance 1E. 2: it wakes up when Spyro is in box 20. 4: a hit wakes its group; **1E** s16[1] distance; **20** Box; **38** pointer; **3C** Home |  |
| 551 | 11 | **00** object (class 972). −1: none; **04** Home; **10** hits that it can take; **14** s16[1] distance at which it notices Spyro; **16** s16[1] attack distance; **18** s16[1] distance at which it stops; **1A** s16[1] 1: it stays on a circle around its first point; **1C** u8[2] first and last angle on the circle; **20** pointer; **30** −1. No code uses it |  |
| 552 | 5 | **00** Wander; **18** hit; **30** flight; **44** Path; **4C** pointer; **50** pointer; **54** pointer; **58** pointer; **5C** pointer; **60** pointer; **74** pointer; **7C** number of the enemy, 0 to 5. It gives its color and its speed; **A8** object (class 103); **AC** pointer; **B0** sound; **B4** sound |  |
| 553 | 5 | **00** s16[1] behavior, 0 to 2; **02** s16[1] point of path 04. Set by the game; **04** Path; **08** object (class 11); **0C** s16[1] state before the present one; **0E** s16[1] timer; **10** Box; **28** hit; **40** object (class 582) |  |
| 556 | 10 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** s32[1] field of another class. No code uses it; **28** pointer; **2C** s32[4] fields of another class. No code uses it |  |
| 557 | 11 | **00** object (class 972). −1: none; **08** u16[1] bits. 1: it wakes up at distance 0A. 2: it wakes up when Spyro is in box 0C. 4: a hit wakes its group; **0A** s16[1] distance; **0C** Box; **28** Home; **34** object[3] (class 655), the starfish that it makes jump |  |
| 560 | 1 | **00** Dialogue; **04** u8[1] number of the talk; **70** pointer; **74** pointer; **78** pointer; **7C** pointer; **80** pointer; **84** pointer; **88** object (class 54); **8C** pointer; **90** −1. No code uses it; **94** −1. No code uses it; **A0** object[6], the boards. One for each part of the lesson; **B8** Path; **BC** Path; **C0** Path; **C4** Path; **C8** Path; **CC** Path; **D0** Path; **D4** pointer; **D8** Path; **DC** Path; **E0** Path; **E4** Path; **E8** Box[6], where Spyro does the parts of the lesson; **178** Box[6], more boxes of the parts of the lesson |  |
| 561 | 1 | **10** pointer; **14** pointer |  |
| 562 | 8 | **00** Home; **0C** Wander; **24** timer |  |
| 563 | 34 | **08** 1. No code uses it |  |
| 565 | 24 | **00** Home; **14** object (class 969) |  |
| 566 | 4 | **00** hit; **18** distance at which it notices Spyro; **1C** attack distance; **20** s16[1] time between two attacks; **22** s16[1] timer; **28** behavior; **2C** object (class 362); **30** −1. No code uses it; **34** Wander; **54** 101, 185 or 235. No code uses it |  |
| 567 | 4 | **00** 1: it is hidden until Spyro is near; **04** distance to Spyro |  |
| 568 | 1 | **0C** pointer |  |
| 571 | 8 | **0C** Path; **18** −1. No code uses it |  |
| 573 | 1 | **00** Dialogue; **2C** object (class 575); **38** counter |  |
| 575 | 1 | **00** Path; **04** Path; **08** Path; **0C** object (class 573); **1C** Home; **30** angle at home |  |
| 576 | 48 | **00** timer; **04** hit; **1C** pointer; **20** Box; **38** pointer to an object that starts when Spyro comes near. 0 or −1 in the file; **3C** s16[2] 0 or −1; speed upwards, set by the game; **40** object (class 576) |  |
| 578 | 1 | **04** time between two enemies. 0: 15; **08** group (7); **0C** hits that it can take; **10** object (-1); **18** pointer |  |
| 581 | 3 | **0C** pointer; **10** sound |  |
| 582 | 1 | **04** Path; **08** Path; **0C** object (class 132); **1C** hit |  |
| 583 | 9 | **00** animation[3] that start when the gate opens for good. −1: none; **0C** seconds that the gate stays open; **10** Box; **28** Box; **44** object[3], the lights of these animations. −1: none |  |
| 584 | 1 | **00** −1. No code uses it; **04** Path; **08** pointer; **0C** Path; **10** object (class 132); **3C** Path |  |
| 588 | 3 | **04** Home; **18** hits that it can take; **1C** attack distance; **20** object (class 588); **24** object (class 588); **28** behavior. 0: it can be hurt itself. Not 0: only object 20 can be hurt; **2C** counter; **30** Path; **34** object (class 382) |  |
| 589 | 10 | **00** s16[2] highest and lowest height while it moves to the height of Spyro; **04** point of path 24 at which it starts; **0C** hit; **24** pointer; **28** Box |  |
| 594 | 2 | **00** Dialogue; **20** pointer; **24** pointer; **28** animation (-1, 0); **2C** pointer; **38** object (class 962); **3C** object (class 3) |  |
| 595 | 1 | **08** part of its movement after a hit. The game sets it; **18** Home; **2C** angle at home; **30** sound |  |
| 597 | 10 | **08** sound |  |
| 598 | 41 | **00** object (class 1020) with the memory for the wave of its explosion |  |
| 599 | 4 | **00** Home; **0C** Wander; **24** timer |  |
| 600 | 13 | **04** Home; **10** field 0C of the butterfly in object 30; **14** hits that it can take; **18** s16[1] distance at which it notices Spyro; **1A** s16[1] attack distance; **1C** distance at which it stops; **30** object (class 382) |  |
| 602 | 78 | **04** hit; **1C** u16[1] bits. 1: it wakes up at distance 1E. 2: it wakes up when Spyro is in box 20. 4: a hit wakes its group; **1E** s16[1] distance; **20** Box; **3C** Home |  |
| 605 | 23 | **00** timer; **08** hit; **20** object (class 1020) with the memory for the wave of the explosion of its shots; **24** pointer; **28** pointer; **2C** Box; **48** object (class 605, 576) |  |
| 609 | 16 | **00** hit; **18** object (class 609) |  |
| 610 | 13 | **00** 1: it is one of the racers. 0: a target of the flight; **04** pointer; **08** pointer; **0C** pointer; **10** pointer; **34** turn speed; **38** largest turn speed; **40** number of rounds that are done; **4C** object (class 349); **50** pointer; **54** number of the racer, 0 to 4; **58** pointer |  |
| 611 | 8 | **00** pointer; **04** pointer |  |
| 617 | 1 | **00** Home; **14** hits that it can take; **18** number of the next object of its group. Set by the game; **1C** group (12); **20** counter; **24** Box; **3C** Path; **40** pointer to places on the model: s32[3] for each one |  |
| 620 | 9 | **04** hit |  |
| 622 | 13 | **00** Home; **10** hits that it can take; **14** distance at which it notices Spyro; **18** group (-1, 20, 21); **1C** counter; **20** Path |  |
| 624 | 6 | **00** object (class 972). −1: none; **08** time between two enemies; **0C** group (3 to 13); **10** hits that it can take; **14** object (-1); **1C** pointer |  |
| 625 | 2 | **00** object (class 972). −1: none; **08** time between two enemies; **0C** group (8, 16); **10** hits that it can take; **14** object (-1); **1C** pointer |  |
| 626 | 2 | **00** object (class 972). −1: none; **08** time between two enemies; **0C** group (5, 9); **10** hits that it can take; **14** object (-1); **1C** pointer |  |
| 627 | 2 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** level number. It is there only after this level is done. −1: always; **28** object (class 516); **30** object (class 988); **34** Path; **38** Path |  |
| 628 | 1 | **00** object (class 627) |  |
| 634 | 6 | **00** hit; **28** Path; **2C** attack distance. 0: none; **30** object (class 999); **38** sound of the fall |  |
| 635 | 1 | The class has no code; **00** first number of the common sound. The layout of class 1016; no code uses it; **04** last number; **08** shortest time between two sounds; **0C** longest time between two sounds; **18** sound |  |
| 637 | 12 | **04** Path; **0C** s16[1] speed up; **10** pointer; **14** pointer; **18** object (class 987); **1C** object (class 132); **20** sound |  |
| 638 | 6 | **10** s32[2] −1008 to 658. No code uses it; **1C** field of another block. No code uses it; **20** s16[1] time between two moves; **22** s16[1] timer; **24** kind of the movement, 2 to 4; **30** angle of its circle; **34** Home; **44** radius of its circle; **48** speed on its circle; **58** object[2] (class 638), the next faces; **70** pointer |  |
| 642 | 2 | No code uses the data |  |
| 643 | 2 | **00** object (class 642); **04** object (class 686); **08** Path; **0C** Path; **1C** timer; **28** angle at rest |  |
| 644 | 11 | **04** 30. No code uses it; **08** group (1 to 11); **0C** hits that it can take; **10** object (class 567) |  |
| 645 | 30 | **00** object (class 48); **04** timer |  |
| 646 | 1 | **00** Path; **04** Path; **38** object (class 643); **40** sound; **44** pointer |  |
| 651 | 5 | **04** Path; **08** pointer; **10** sound |  |
| 652 | 10 | **00** number of its first animation; **04** number of its first surface; **08** Path; **0C** number of the present side; **10** Box; **28** Box; **40** Box; **58** time that its cannon works; **5C** time that its cannon rests; **64** pointer |  |
| 653 | 1 | **00** Dialogue; **24** pointer; **78** Home; **8C** angle at which Spyro stands at the start; **90** sound |  |
| 654 | 1 | No code uses the data |  |
| 655 | 33 | **00** object (class 972). −1: none; **10** Home |  |
| 656 | 89 | **00** hit; **18** Home; **24** s16[1] behavior. 0: usual. 1: it attacks only at distance 6E; **26** s16[1] number of the round in which it is there; **28** pointer; **2C** pointer; **30** Box; **48** Box; **60** object[2] (class 970), the boxes that open a door for it. −1: none; **68** pointer; **6C** s16[1] distance at which it notices Spyro; **6E** s16[1] attack distance; **80** object (class 708); **84** pointer; **88** pointer |  |
| 657 | 32 | **00** hit; **18** Home; **24** s16[1] 0; **26** s16[1] number of the wave in which it comes; **28** pointer; **2C** pointer; **30** Box; **48** Box; **60** object[2] (class 970), the boxes that open a door for it. −1: none; **68** pointer; **6C** s16[1] distance at which it notices Spyro; **6E** s16[1] attack distance; **80** object (class 708); **84** pointer; **88** pointer |  |
| 659 | 1 | Its code does not use the data |  |
| 660 | 1 | **04** object (class 461); **08** −1. No code uses it; **28** sound; **30** Box; **48** Box; **100** pointer; **104** pointer; **108** pointer; **14C** 0x3C0000, in the dialogue at 148; **15C** sound; **160** −1. No code uses it |  |
| 661 | 1 | **00** Dialogue; **1C** pointer; **20** pointer; **24** 1: it reacts to a hit; **28** level number. It is there only after this level is done; **2C** object (class 651) |  |
| 662 | 1 | **00** Dialogue; **1C** pointer; **20** pointer; **24** 1: it reacts to a hit; **28** level number. It is there only after this level is done; **2C** object (class 651) |  |
| 663 | 1 | **00** Dialogue; **1C** pointer; **20** pointer; **24** 1: it reacts to a hit; **28** level number. It is there only after this level is done; **2C** object (class 651) |  |
| 664 | 1 | **00** Dialogue; **1C** pointer; **20** pointer; **24** 1: it reacts to a hit; **28** level number. It is there only after this level is done; **2C** object (class 651) |  |
| 667 | 10 | **00** object (class 518); **08** time of its movement; **0C** object (class 653); **1C** Path; **20** point of the race at which it appears. 0: none; **24** point of the race at which it goes away; **28** sound |  |
| 669 | 1 | **00** Dialogue; **28** level number. It is there only after this level is done; **2C** object (class 651) |  |
| 670 | 5 | **00** Home; **14** object (class 969) |  |
| 673 | 9 | **00** object (class 518); **04** point of the race at which it appears |  |
| 674 | 1 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** 1: it reacts to a hit; **28** level number. It is there only after this level is done; **2C** object (class 516) |  |
| 675 | 1 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** 1: it reacts to a hit; **28** level number. It is there only after this level is done; **2C** object (class 516) |  |
| 676 | 1 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **24** 1: it reacts to a hit; **28** level number. It is there only after this level is done; **2C** object (class 516) |  |
| 677 | 1 | **00** Dialogue; **18** pointer; **1C** pointer; **20** pointer; **28** level number. It is there only after this level is done; **2C** object (class 516) |  |
| 679 | 8 | **00** pointer; **14** pointer; **18** sound; **1C** 1: its sound was played |  |
| 680 | 13 | **00** 1: it is one of the racers. 0: a target of the flight; **04** pointer; **08** pointer; **0C** pointer; **10** pointer; **34** turn speed; **38** largest turn speed; **40** number of rounds that are done; **4C** object (class 349); **50** pointer; **54** number of the racer, 0 to 4; **58** pointer |  |
| 683 | 5 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** object (-1) |  |
| 684 | 4 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** −1. No code uses it |  |
| 685 | 5 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **24** −1. No code uses it |  |
| 687 | 8 | **04** hit |  |
| 688 | 8 | **08** pointer |  |
| 699 | 1 | **00** Dialogue; **14** pointer; **18** pointer; **1C** pointer; **20** pointer; **24** −1. No code uses it; **2C** pointer; **54** sound |  |
| 701 | 1 | **00** Dialogue |  |
| 703 | 1 | **00** 1: it is there only in the race; **04** point of the race at which it acts. −1: none; **08** number of points around it. 0: none |  |
| 705 | 12 | **04** object (-1); **08** hits that it can take. −1: it cannot be hurt |  |
| 708 | 18 | **08** timer; **0C** number of the round in which it is there |  |
| 709 | 4 | **00** −1. No code uses it; **04** Home; **10** hits that it can take; **14** s16[1] distance at which it notices Spyro; **16** s16[1] attack distance; **18** distance at which it stops; **1C** u8[2] first and last angle on the circle; **20** Path; **30** −1. No code uses it; **38** object (-1) |  |
| 710 | 7 | **00** Path; **04** pointer; **08** speed. Distance in each step: value × 10 + 185; **10** object (class 339); **14** vertical speed after a hit. −1492: it bursts when Spyro touches it; **20** object (class 975) |  |
| 714 | 1 | **04** pointer; **24** factor for the roll in a turn, 64 = the angle of the turn; **28** largest roll, 4096 = full circle; **2C** Path; **30** pointer; **34** sound; **38** sound |  |
| 717 | 1 | **00** object (class 722); **04** object (class 721); **08** Path; **0C** Path; **10** Path; **14** Path; **18** Path |  |
| 718 | 13 | **00** 1: it is one of the racers. 0: a target of the flight; **04** sound; **08** pointer; **0C** pointer; **10** pointer; **14** pointer; **38** turn speed; **3C** largest turn speed; **44** number of rounds that are done; **50** object (class 349); **54** pointer; **58** number of the racer, 0 to 4; **5C** pointer; **60** hit; **7C** height of its movement up and down; **80** Home |  |
| 719 | 16 | **00** Wander; **18** timer; **2C** Path; **3C** hit |  |
| 720 | 104 | **04** hit; **1C** u16[1] bits. 1: it wakes up at distance 1E. 2: it wakes up when Spyro is in box 24. 4: a hit wakes its group; **1E** s16[1] distance; **20** farthest distance at which it follows Spyro; **24** Box; **40** Home; **4C** object (class 975, 963) |  |
| 721 | 1 | No code uses the data |  |
| 722 | 1 | Its code does not use the data |  |
| 724 | 12 | **00** Home; **0C** color of the butterfly that it makes. −1: none; **14** hits that it can take; **18** group (0 to 10); **1C** pointer; **20** object (class 975, 963); **24** object (class 382) |  |
| 725 | 8 | **00** u8[24] its movement: speed, time and fall. The game sets it |  |
| 726 | 8 | **00** pointer; **14** pointer; **18** sound |  |
| 728 | 4 | **00** object (class 313, 560, 103); **04** animation of object 00 in which the board is visible; **08** a second animation of object 00 in which the board is visible |  |
| 729 | 7 | **00** Path; **04** hit; **1C** flight; **3C** 1: it waits until Spyro is in box 40 or 58; **40** Box; **58** Box |  |
| 732 | 7 | **00** Path; **14** flight; **24** hit; **3C** 1: it waits until Spyro is in box 40 or 58; **40** Box; **58** Box |  |
| 739 | 12 | **00** pointer |  |
| 743 | 8 | **00** pointer |  |
| 745 | 1 | **00** Dialogue; **14** pointer; **18** Path; **1C** Path; **20** Path; **24** Path; **28** pointer; **2C** object[5] (class 747) that it uses in part 0 of the fight; **40** object[3] (class 746) that it uses in part 1; **4C** object[3] (class 757) that it uses in part 2; **70** Path |  |
| 746 | 3 | **00** object (class 745); **14** pointer; **24** counter; **2C** sound |  |
| 747 | 5 | **00** object (class 745); **14** pointer; **34** counter |  |
| 753 | 1 | **00** Home; **0C** hit; **38** counter; **40** pointer to the word with the UFO (class 757) that Spyro rides. 0: none; **4C** object (class 1020) with the memory for the wave of its explosion; **C8** object (class 1023); **CC** Path |  |
| 754 | 6 | **00** timer; **04** s16[1] height. Set by the game; **06** s16[1] angle of its movement up and down |  |
| 756 | 3 | **00** Dialogue; **1C** pointer; **20** pointer; **24** pointer; **2C** object (class 756); **30** pointer; **34** object (class 132) |  |
| 757 | 3 | **00** object (class 745); **14** pointer; **24** −1, also set by the game. No code uses it; **2C** object (class 1020) with the memory for the wave of its explosion |  |
| 758 | 20 | **00** s16[1] state at the start; **02** s16[1] common sound. −1: none; **04** Box; **1C** Home; **28** Box |  |
| 761 | 8 | **00** Path; **04** flight; **14** pointer |  |
| 762 | 8 | **00** object (class 761); **08** hit; **20** speed of its shot |  |
| 767 | 2 | **00** 1. No code uses it; **04** margin of box 08; **08** Box; **20** Home; **48** Path; **4C** sound |  |
| 941 | 7 | No code uses the data |  |
| 942 | 1 | **00** Box |  |
| 944 | 3 | **00** Box; **18** Box; **30** object (class 528) |  |
| 945 | 4 | **00** number of the surface; **04** animation (15, 16, 17, 18); **08** bits of the hits that break it; **0C** s16[1] class of the parts. −1: none; **0E** s16[1] number of the parts; **10** 1. No code uses it; **14** pointer; **20** common sound. −1: none |  |
| 947 | 3 | **00** Box |  |
| 948 | 4 | **00** gems that open it; **04** animation (0, 1, 2, 3); **08** animation (-1); **0C** common sound. −1: none |  |
| 949 | 2 | **00** Box |  |
| 950 | 2 | **00** eggs that open it; **04** animation (6); **08** animation (7); **0C** common sound. −1: none |  |
| 951 | 1 | **00** animation (1); **04** common sound. −1: none |  |
| 952 | 30 | **00** −1. No code uses it; **04** animation (3 to 17) |  |
| 953 | 1 | **00** Path; **04** object (class 714); **08** object (class 12) |  |
| 955 | 5 | **00** sound |  |
| 956 | 4 | **00** s16[1] ground animation; **02** s16[1] not 0: it starts. Set by the counter |  |
| 957 | 1 | **00** object (class 961) |  |
| 958 | 2 | **00** object (class 988) |  |
| 959 | 1 | Its code does not use the data |  |
| 960 | 3 | **00** 0: Sparx must fly in two directions at once. 1: Sparx must shoot; **04** group (9, 10, 11); **08** 1: the hint is still needed |  |
| 961 | 5 | No code uses the data |  |
| 962 | 1 | **00** Path |  |
| 963 | 1 | **00** timer; **04** Path; **08** Path; **0C** object[12] (class 705), the parts of the bugbot's body |  |
| 965 | 2 | **00** animation (5, 6); **04** class of the pieces. −1: none; **08** number of the pieces. 0: none; **0C** pointer; **10** Box; **28** object (class 468) |  |
| 966 | 1 | **00** Box |  |
| 968 | 8 | **08** sound; **0C** animation (1 to 8) |  |
| 969 | 1 | **04** number of turns; **18** Box; **30** object (class 540) |  |
| 970 | 6 | **00** Box; **20** animation (3 to 8) |  |
| 971 | 11 | **00** distance to Spyro |  |
| 972 | 15 | **00** animation (0 to 12); **04** Box; **1C** Box; **34** object (class 622) |  |
| 974 | 1 | **04** object, the first brother; **08** object, the second brother |  |
| 975 | 16 | **10** s16[1] distance between two parts of the stack; **12** s16[1] animation that it starts when the stack is gone. −1: none; **18** size of the parts. −1: a stack of plants; **1C** Box; **34** object (class 339); **3C** object (class 617, 963) |  |
| 976 | 1 | **1C** object (class 538) |  |
| 977 | 5 | **04** number of enemies for this task; **0C** object (class 220); **10** object (class 220); **14** Box; **2C** number, 1 to 5. No code uses it |  |
| 978 | 2 | **00** Path; **1C** kind of the ground on which the slide starts |  |
| 979 | 2 | **00** [ground animation](42-ground-animation.md) |  |
| 981 | 14 | **00** animation (0 to 13); **04** object (class 339); **08** Box; **24** group (-1 to 12); **28** object (class 588) |  |
| 982 | 2 | **00** Box; **18** object (class 982), the place to which the camera flies |  |
| 983 | 1 | **00** Box; **18** object (class 132), the egg that it waits for |  |
| 984 | 1 | **00** Box; **18** added to the height of the water of the level |  |
| 985 | 1 | **04** number of objects of class 367 that it still makes in this round; **08** Box; **20** Path; **24** Path; **5C** object (class 388) |  |
| 986 | 8 | **00** Box; **18** object (class 366, 257, 410); **1C** height of box 00; **20** state of object 18 that ends it. −1: none |  |
| 987 | 2 | **00** object[6] (class 637) that it wakes; **04** object[5] that it wakes up. −1: none; **20** Box; **38** Box |  |
| 988 | 32 | **00** level number; **04** 1: it is visible from both sides; **08** eggs that open it. 0: none; **0C** number of the price of Moneybags. −1: none; **10** animation (-1 to 8) |  |
| 991 | 6 | **00** Box |  |
| 993 | 11 | **00** number of the level; **04** [ground animation](42-ground-animation.md) that starts when Spyro has the first egg of this level |  |
| 995 | 6 | **00** Box; **18** lowest height of Spyro; **1C** highest height of Spyro; **20** Home; **2C** pointer; **30** object[2] (class 13, 4). When one is gone, it goes away too. −1: none; **38** distance to Spyro. −1: none |  |
| 996 | 3 | **04** pointer |  |
| 997 | 14 | **00** Box |  |
| 999 | 28 | **00** number of the [surface](60-collision.md) that breaks; **04** [ground animation](42-ground-animation.md) that shows the broken part; **08** `hits` that break it. −1: all; **0C** s16[2] class of the pieces; their number; **10** kind. 0: fragments. 1: objects at the points 14. 2: objects along path 1C; **14** pointer; **18** 1: it breaks when Spyro, in state 15, falls on a surface of type 10. 0, 2: it breaks from `hits`; **1C** pointer; **20** common sound. −1: none; **24** 1: it is already broken when Spyro has the first egg of the level |  |
| 1001 | 3 | **00** time that it stays on; **08** animation (0, 1, 2); **0C** animation (-1, 3); **10** common sound. −1: none |  |
| 1002 | 32 | **00** class of the container (or of the object) that it makes again; **08** time until it comes back |  |
| 1003 | 6 | Its code does not use the data |  |
| 1004 | 3 | **00** 0: it always rains. 1: only when its substate is not 0 |  |
| 1006 | 4 | **00** number of the surface; **04** animation (6, 7, 8, 9); **08** width of the wall; **0C** height of the wall |  |
| 1008 | 2 | The class has no code; **0C** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 1009 | 10 | **00** s32[3] push in the direction of the object |  |
| 1010 | 26 | **00** Box; **18** chance of a particle in one step, of 1024 |  |
| 1011 | 575 | **00** object (class 202, 203, 207); **04** Home; **14** pointer |  |
| 1012 | 2 | Its code does not use the data |  |
| 1013 | 4 | **00** Box; **18** Path; **1C** Path; **20** object (class 160); **2C** object (class 1008); **3C** height from the first point at which the beam aims up to the feet of Spyro; **40** Box; **58** Box; **70** sound |  |
| 1014 | 7 | **00** pointer; **0C** speed of the throw; **10** class of the object that it throws |  |
| 1016 | 89 | **00** common sound; **04** last common sound. It takes one at random between 00 and 04. −1: only 00; **08** shortest time between two sounds; **0C** longest time between two sounds; **10** Path; **18** sound |  |
| 1018 | 3 | **00** Box |  |
| 1020 | 26 | The class has no code; **0C** u8[8] [texture](40-textures.md) of a beam, 8 bytes |  |
| 1021 | 1 | **00** bits. 1: on. 2: no soft zone in front of the limit. 4: the height counts too, and he is turned. 8: box, not sphere; **04** radius of the sphere around the object; **08** s32[3] center of the box; **14** half length of the box; **18** half width of the box; **1C** angle of the box |  |
| 1022 | 258 | **00** Box; **18** Box; **30** object (class 1022); **34** number of the sublevel to which it leads; **38** height of box 00; **3C** height of box 18; **40** number of its own sublevel; **44** state of Spyro after the change. 0: 3 (falls). 1: 7; **48** number of a flag in the saved game. −1: none |  |
| 1023 | 37 | **00** height; **04** radius; **08** bits 0 to 6: kind. 0: on. 1: on while Spyro is near. 2: off. 3: on when Spyro is farther than the radius + 0x800. 4: on when Spyro has the first egg of the level. 5: on when object 14 is gone. No code uses bit 7; **10** sound; **14** object (class 999) |  |
