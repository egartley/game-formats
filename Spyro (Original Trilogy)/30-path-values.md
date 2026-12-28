# Values of path points

Each point of a [path](58-behavior.md#path) has the field `value`. The functions that move a moby along a path do not read it. The code of some classes does.
0 is the usual value: nothing special happens at the point. The speeds are position units for each step.

## Values

### Spyro 1

| Class | `value` | Description |
|---|---|---|
| 23 (bull), 33 (egg thief) | Not 0 | Speed. With 0 the moby has its usual speed |
| 159, 161, 293, 294 (thieves, Gnasty Gnorc) | Bits 2 to 11 | Speed, if bits 0 to 1 are read as 0. With 0 the moby has its usual speed |
| | Bits 0 to 1 | If they are not 0, the moby jumps here. The number selects the height |

### Spyro 2

| Class | `value` | Description |
|---|---|---|
| 26 (kangaroo) | Bit 0, bit 1 | It jumps from here to the next point. Bit 0 is for the way forward, bit 1 for the way back |
| | Bit 2 | It does not stop here. At other points it stops when Spyro is farther than 0x2800 |
| | Bit 3, bit 4 | It first plays animation 4, then it jumps to the next point. Bit 3 is for the way forward, bit 4 for the way back |
| 374 (sailing boat) | All | Speed |
| 97 (Icebuilder) | Not 0 | He waits here |
| 377 (bird) | Not 0 | It throws its moby here |
| 441 (hunter) | 1 | He goes to one of his mobys |
| 137 (hunter with a bow) | Not 0 | Number of the next moby + 1 |
| 178 (hippo child) | Bits 0 to 2 | 1 if he jumps here. 2 and 4 start two other states |
| | Bit 4 | He stops here, and a new try starts here |
| | Bits 8 to 17 | Speed of the jump. With 0 the speed is 0xA0 |
| 196 (calf) | All | Two points with the same number belong together |
| 264 (thief with a turban) | Bit 9 | He jumps to the next point on the way forward |
| | Bit 8 | He jumps to the next point on the way back |
| | Bit 10, bit 11 | The next point (bit 10) or the last point (bit 11) has the number in bits 0 to 7 |
| 361 (creature in a tub) | Not 0 | Number of the moby at this point, from 1 |
| 371 (trolley) | | See [Switch of the trolley](#switch-of-the-trolley-s2) |
| 422 (Bombo) | 0 | Near Spyro he does not go lower than 0x400 above him |
| | Not 0 | He uses the height of the point |
| 393 (Shorty) | Bit 17 | He jumps to this point |
| | Bit 18 | He stops here |
| | Bit 19 | He stops here for a step of his task. Bits 0 to 7 have the number of the step |
| | Bit 20 | The same as bit 19, and it is the end of the way |
| 444 (hunter) | 0x1000 | This part of the way ends here |
| 494 | Bit 0 is 1 | The moby goes to the point with this number next |
| | Bit 0 is 0 | The moby jumps if the value is not 0. If it is more than 10, it is the speed of the jump |
| 487 (Agent Zero) | Bits 0 to 2 | 0 if bits 8 and up have a new speed, 1 if he jumps. With 2, 3 and 5 he stops, in three different ways |
| | Bits 8 to 17 | Speed of the jump. With 0 the speed is 0x8C |
| 578 (gemcutter) | Bits 0 to 2 | 1 if he stops and talks, 2 if he jumps, 3 if he waits until Spyro is near. 4 starts another state |
| | Bits 8 to 17 | Speed of the jump. With 0 the speed is 0xA0 |
| 460 to 467 | Last point | See [Power-up gate](31-gates.md#power-up-gate-s2) |
| 594 (flying saucer) | Bit 17 | It goes on along another path. Bits 8 to 15 have the number of the path, bits 0 to 7 the number of the point |
| | Bit 16 | The same as bit 17, but only by chance |
| | Bit 18 | While its `substate` is 1, it does not go on to this point. It goes on 2 seconds after `substate` changes |

### Spyro 3

| Class | `value` | Description |
|---|---|---|
| 11, 44 (path 0x9C), 70, 222, 249, 305, 317, 432, 527 | Bit 0 | The character jumps to the next point. The path is the way on which the character leaves |
| 38, 41, 425 (Bianca) | Not 0 | She makes a sound here |
| 43 (blue Rhynoc), 88, 253, 582 | 1 | The moby jumps to the next point |
| 44 (Crazy Ed, path 0x3C) | Bit 0 | He jumps here |
| | Bits 1 to 2 | 1 or 2 if he stops here, 3 if the way ends here |
| 103, 379, 552, 560 (racers) | | See [Way of a racer](#way-of-a-racer-s3) |
| 117 (hunter) | Not 0 | The camera path never starts at this point |
| 126 (Billy) | Bit 0 | He jumps here |
| | Bits 1 to 9 | He stops here for a step of his task. The number of the bit is the number of the step |
| | 0x1000 | The way ends here |
| 135 (Bartholomew) | 1 | He jumps to this point |
| | 2 to 5 | He stops here for a step of his task |
| 140 (submarine) | Not 0 | It does not shoot here |
| | Bit 1 | It goes back to state 0 |
| 167 (hummingbird) | Not 0 | This part of the way ends here |
| 217 (Sun with glasses) | Bit 0 | It stops here |
| 61, 374, 576, 605 | Not 0 | The next state starts here |
| 230 (thief in a whirlwind) | 1 | It jumps here |
| | Bits 8 to 9 | If they are not 0, it goes on along the path with this number, from 1. Bits 0 to 7 have the number of the point. At a point before the last one this occurs only by chance |
| | 0x1000 | It waits here for Spyro |
| 243 (Zoe) | Not 0 | The camera is free again |
| 282 (snowball) | 1 | It rolls with a sound, and the camera shakes |
| 362 (wolf) | Bit 0 | He jumps here |
| | Bit 1 | He changes his behavior. This occurs once |
| | Bits 4 to 19 | Speed of the jump. With 0 he has the usual speed |
| 416 (hunter) | Bit 0 | He jumps here |
| 487 (dog) | Not 0 | The way ends here, and he stops |
| 517 (thief in a whirlwind) | Not 0 | New speed. With 0 the speed does not change |
| 538 | Not 0 | The next step starts here |
| 610 (butterfly) | Not 0 | By chance it changes to the other path (0x08 or 0x0C), at the nearest point |
| 637 (yellow Rhynoc) | 1, 2 | He plays animation 0 (`value` 1) or animation 2 (`value` 2) |
| | 3 | He stops |
| 962 (ride in Dino Mines) | Bits 0 to 7 | 1 and 2 select how it waits |
| | Bits 8 to 15 | Number of the group of enemies |
| 978 (slide) | 1 | Twice the usual speed |

### Switch of the trolley, S2

At a point where `value` is not 0 the trolley can change to another rail. Class 268, the switch, sets bit 8 when it is on.

| Bit | Description |
|---|---|
| 0 to 6 | Number of the rail |
| 7 | 0 if the player must hold the button right, 1 if the player must hold the button left |
| 8 | The trolley always changes. The player does not have to hold a button |
| 9 | The trolley leans when it changes |
| 10 | The trolley does not change. State 0x60 starts |

### Way of a racer, S3

The classes 103, 379, 552 and 560 follow one main path. Other paths leave it and come back. `value` has four parts:

| Bits | Description |
|---|---|
| 0 to 7 | Point of the new path |
| 8 to 15 | Number of the new path. If bits 0 to 15 are 0, the racer stays on its path. In class 560 it also stays if only bits 8 to 15 are 0 |
| 16 to 20 | Number of the trick that starts here, or 0 if there is none. Class 379 uses bits 16 to 21 |
| 24 to 31 | Speed, or 0 if it does not change. Class 379 adds twice the number to its speed |

The classes 103 and 552 leave the path by chance. At the last point they always do. The number of the path selects a field of the moby data:

| Class | Offset of the field for path `n` |
|---|---|
| 379, 552 | `0x4C + 4 × n` |
| 560 | `0x384 + 4 × n` |
| 103 | `0x148 + 4 × n` |

In class 560 the paths at 0xBC to 0xCC have only the number of the trick.

### Values that have no effect

In these classes `value` is not always 0, but no code reads it. Each moby has its own copy of a path, with all the values, also if its class does not use them.

| Class | Why the value is there |
|---|---|
| **S1** | |
| 184, 186, 286 | Copy of a path of class 33 |
| 100, 101 | Copy of a path of class 293 or 294 |
| 162 | The data shows no purpose. The value is 2 or 3 at a few points |
| **S2** | |
| 32 | Copy of a path of class 374 |
| 80 | Copy of a path of class 97 |
| 119, 165 | Copy of a path of class 444 |
| 182 | Copy of a path of class 178 |
| 192 | Copy of a path of class 196 |
| 268, 370 | Rails of the trolley. Class 371 reads the values |
| 392 | Copy of a path of class 393 |
| 511 | Copy of a path of a [power-up gate](31-gates.md#power-up-gate-s2) |
| 1046 | Copy of a path of class 594 |
| 33, 35, 53, 94, 102, 138, 181, 187, 336, 496, 603 | The data shows no purpose |
| **S3** | |
| 9 | Copy of a path of class 11 |
| 130 | Copy of a path of class 126 |
| 316 | Copy of a path of class 230 |
| 518, 667 | Point of the race where the moby goes away. The code uses the same number in the moby data (0x08, 0x24) |
| 584 (thief in a whirlwind), 3, 223 | Number of a point on the other path (0x04, 0x0C). The code of class 584 uses only path 0x04 |
| 136, 154, 189, 402, 468, 505, 999 | The data shows no purpose |
