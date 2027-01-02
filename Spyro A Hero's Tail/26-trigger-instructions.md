# Trigger instructions

The instructions of a [trigger script](25-trigger-scripts.md#instruction-8-bytes). Numbers of instructions are hexadecimal without `0x`.

- "Variable `a`" is the variable with the number in the byte `a`. "Result" is the variable with the number in the byte `c`.
- In instructions that do not read `a`, the byte has any value, mostly the number of an open `if` or 0xFF.
- "Point" is a point of the [path](21-map-objects.md#path-80-bytes) of the character.

## Program

| Op | Operand | Description |
|---|---|---|
| 02 | a, b, c, value | `if`: compares variable `b` with the variable in `value`. If the result is false, it jumps by `a`. |
| 03 | a, b, c, value | `if`: compares variable `b` with `value` |
| 04, 05 | a, b, c, value | `and`: a second condition after 02, 03, 07, 08 or 1A. Compares with a variable, or with `value`. |
| 06 | a | `else`: jumps by `a` if an earlier part of this `if` was true |
| 07, 08 | a, b, c, value | `else if`: compares with a variable, or with `value` |
| 09 | | End of an `if` |
| 0A | b, c, value | Start of a loop with a number of rounds: `value` if `c` is not 0, else variable `b` |
| 0C | value | End of this loop: goes to the instruction `value + 1` until all rounds are done |
| 0E | a, b, c, value | Variable `a` = `value` if `c` is not 0, else variable `b`, or its negative if `value` is not 0 |
| 14 | value | Goes to the instruction `value`, and leaves all open `if` and loops of the function |
| 15 | a, b, c, value | Variable `a` = variable in `value`, operator `c`, variable `b`. With 0x40 in `c`, `value` is a number. |
| 16 | a, b, c, value | Variable `a` = variable `b`, operator `c`, `value` |
| 17 | a, b, c, value | Result = one bit of variable `a`. The bit is `b` if `value` is 0, else variable `b`. |
| 18 | a, b, c, value | Sets a bit of variable `a` if `c` is not 0, else clears it. The bit is as in 17. |
| 19, 1A | a, b, c, value | `while`: compares with a variable, or with `value`. If the result is false, it jumps by `a + 1`. |
| 1B | value | Goes to the instruction `value` |
| 1E | a, value | Returns. The result is 0 if `a` is 0, `value` if it is 1, else the variable in `value`. |
| 20 | a, c | Calls function `a`, and waits for its end. The result goes to the variable `c`, or nowhere if it is 0xF. |
| 21 | a, c | Starts function `a` at the same time. Result: number of the running function, or 0xFF. `c` = 0xF as in 20. |
| 22 | a | Jumps by `a`, out of a `switch` |
| 24 | a, value | `case`: jumps by `a` if the variable of the `switch` is not `value` |
| 25 | b | `switch`: selects variable `b` |
| 27 | | End of a `switch` |
| 28 | a, b, c, value | Variable `a` = random number from 0 to `n − 1`. `n` is `value` if `c` is not 0, else variable `b`. |
| 2A | a, c, value | Waits a number of frames: `value` if `c` is not 0, else variable `a` |
| 2B | value | Waits `value` frames |
| 2C, 2D | | Reads or sets a counter |
| 30 | a | Pauses function `a`, or all other functions if `a` is 0xFE |
| 31 | a | Continues function `a`, or all functions if `a` is 0xFE or 0xFF |
| 32 | a | Starts function `a` from its beginning again |
| 33 | a | Stops function `a` |
| 34 | a, c | Result = 1 if function `a` is running |
| 3A, 3B | | Reads or writes a table between the instructions. The table starts with the op 38. |
| 3C | a | Starts (1) or ends (0) a part that runs in one frame |
| 11, 12, 1C, 26, 35, 36 | | No action |

In the files are only 03, 05, 06, 08, 09, 0E, 14 to 17, 1A, 1B, 1E, 20 to 22, 24, 25, 27, 28, 2A, 30 and 31.

### Comparisons

The lower 3 bits of `c`. With 8, the result is reversed.

| Value | Description |
|---|---|
| 1 | Equal |
| 2 | Greater |
| 3 | Greater or equal |
| 4 | Less |
| 5 | Less or equal |
| 6 | Not equal |

### Operators

| Value | Description |
|---|---|
| 1, 2, 3, 4 | Multiply, divide, add, subtract |
| 5, 6 | Shift left, shift right |
| 7, 8, 9 | And, or, exclusive or |
| A, B | Multiply or divide with the negative of the second operand |

## Objectives and progress

| Op | Operand | Description |
|---|---|---|
| 3D | c, value | Result = objective `value` (44xxxxxx), 1 if it is set |
| 3E | value | Sets the objective |
| 78 | value | Clears the objective |
| 5B, 5C | value | Shows or finishes the task `value`, 45xxxxxx (guess) |
| 5E | c, value | Result = 1 if `value` is the start point of the level |
| 60 | value | Sets the start point of the level, 4Axxxxxx |
| 79, 7A, 7B | value or c | Adds gems, removes gems, result = number of gems (guess: gems) |
| 7C, 7D, 7E | value, c | Adds, removes, counts dragon eggs. `value` is the kind, see Kinds of eggs. |
| 7F, 80, 81 | value or c | Adds light gems, removes them, result = their number (guess: light gems) |
| 82 | value | Lets a dragon egg appear at the player. `value` is the kind. |
| 83 | | Lets a light gem appear at the player |
| A5, A6, A7 | value or c | Adds, removes, reads a number between 0 and a maximum (guess: health) |

### Kinds of eggs

Numbers 1 to 8 are the same as the subtypes 4200004D to 42000054 of the type 41000036.

## Character

These work only for a character, except where noted.

| Op | Operand | Description |
|---|---|---|
| 40 | value | Plays the [mode](52-animation-modes.md) `value`. If it is less than 0xFF, it is a variable. |
| 41 | value | Sets the next mode, see 40 (guess) |
| 44 | c | Result = distance to the player × 100. Also for monitors. |
| 45 | | Turns to the player. A character waits for the end. Also for monitors. |
| 46, 47 | c | Result = angle between the direction of the character and the player, from the side of the character (46) or the player (47) (guess) |
| 48 | | Stops walking |
| 4D, 4E | a | Walks to a point: variable `a`, or number `a` |
| 4F, 50 | a, c | Result = distance to a point × 100: variable `a`, or number `a` |
| 51 | c | Result = number of points |
| 52, 53 | a | Turns to a point and waits: variable `a`, or number `a` |
| 61 | | Waits for the end of the mode |
| 62 | value | 1: talks or waves, 0: stands. Selects one of the modes 09000002, 0900002A and 09000029. |
| 65 | value | 1: looks at the player |
| 71 | value | Sets the speed of the mode |
| 76 | value | Bit 1: visible. With bit 2, it changes the second object of the character, not the character itself. |
| 4C | | Starts the event 7 as if the player talked to the character |
| 55 | value | 1: the player can talk to the character |
| 68 | | Ends the object after this, and waits. Also for monitors. |
| B3 | | As 68, but in a different way. Also for monitors. |
| 73, 74 | value | Shows or hides the part `value` of the model, an entity (guess) |
| 6A, 6B, 6C | | Monitor: starts, pauses and continues the script that is its model |

## Player and camera

The kinds of cameras are in [Cameras](62-cameras.md), and the states of the player in [Movement](61-movement.md#states-of-the-players).

| Op | Operand | Description |
|---|---|---|
| 4B | value | 1: takes the control from the player, 0: gives it back. Only for characters. |
| 5A | value | As 4B, for all objects |
| 66 | value | The camera shows the player and the object. The player is `value` from the object. 0: normal camera. |
| 67 | value | The player walks to a place in front of the object, at the distance `value` |
| 70 | value | The player walks to the trigger of the link `value` |
| 72 | value | The player follows the path `value` |
| 58 | | Normal camera |
| 59 | value | The camera stands at the first point of the path `value` and looks at the second |
| 77 | | Moves the player to the object |
| 97 | | Ends the action of the player, such as a glide (guess) |
| 92 | value | 1: the player is visible |
| 93 | value | 1: the companion of the player is visible |
| 95 | value | The companion flies from the first to the second point of the path `value`. 0: back to the player. |
| 96 | value | Command for the companion (guess) |
| AC | c | Result = character of the player, see Characters |
| B4 | c | Result = state of the player. Bits 2, 4 and 8: see [Appendix D](D-unknown.md#triggers). |
| 75 | value | Changes the character of the player |
| 8B, 8C | value | Loads or unloads a character |
| 8D | c, value | Result = 1 if the character is loaded |

### Characters

| Value | Number | Description |
|---|---|---|
| 56000001 | 0 | Spyro, also as Ember or Flame |
| 56000002 | 1 | Hunter |
| 56000003 | 2 | Ball gadget |
| 56000004 | 3 | Blinky |
| 56000010 | 4 | Sgt. Byrd |
| 56000011 | 5 | Sparx |
| 56000012 | 6 | Ember |
| 56000013 | 7 | Flame |

The instructions 75, 8B, 8C and 8D accept the hashcode or the number.

## Text, sound and screen

| Op | Operand | Description |
|---|---|---|
| 49 | value | Shows the text `value`, 28xxxxxx. A character waits. |
| 4A | value | Removes the text, if it is shown |
| 6F | value | Asks the question `value`, a text or a variable, and waits. The answer is in the variable 5. |
| 69 | value | Plays the sound `value` at the object |
| 85 | value | Sets the clock on the screen to `value` seconds |
| 86 | value | 1: the clock runs, 0: it stops |
| 87, 88 | value | Adds or removes seconds |
| 9F | value | Shows the counter on the screen. `value` is its kind, 0: no counter. |
| A0, A1 | value | Sets the counter, or its second number (guess: the target) |
| A2, A3, A4 | c | Counter + 1, counter − 1, result = counter |
| A8 | c | Result = 1 if the last screen ended in one way (guess: the player won or paid) |
| B0, B1 | value | Fades the picture in or out in `value` frames (guess: which is in and which is out) |

## Cutscenes, files and levels

| Op | Operand | Description |
|---|---|---|
| 6E | value | The next cutscenes are in the EDB `value` |
| 99, 9A | value | Loads or unloads the cutscene `value`, a [script](30-scripts.md) or a variable |
| 9B | c, value | Result = 1 if it is loaded |
| 56 | value | Plays the cutscene and waits. The rest of the game stops (guess). |
| A9 | value | Plays the cutscene and waits. The game continues (guess). Used for talks. |
| 6D | | Stops the cutscene that this object plays. For a monitor, it removes its model. |
| 8E, 8F | value | Loads or unloads the EDB `value` |
| 90 | c, value | Result = 1 if it is loaded |
| AD, AE | value | Opens or closes the level `value`, an EDB |
| AF | c, value | Result = 1 if the level is open |
| 94 | value | Changes to the level `value`, with a fade |
| 9C | | Leaves the level, with a fade |
| 98 | value | 1: keeps the level of the object in memory, 0: releases it (guess) |
| 9D | c | Result = 1 if the level of the object is active |
| 89, 8A | value | Shows or hides the [placement](21-map-objects.md#placement-60-bytes) with the hashcode `value` |

## Messages and time

| Op | Operand | Description |
|---|---|---|
| 63 | a, value | Sends the number `value` to the object of link `a − 1`, for `a` from 1 to 8 |
| 64 | value | Sends the number `value` to the objects that listen to this one |
| AA | | Starts a clock |
| AB | c | Result = frames since AA |
| 84 | value | Different actions, see Special actions |
| B2 | value | Character: sets a flag, see [Appendix D](D-unknown.md#triggers) |
| 42, 43, 54, 57, 5D, 91, 9E | | No action. 9E gives the result 0. |

### Special actions

| Value | Description |
|---|---|
| 0, 1 | Monitor: 1 removes it without the event 4 |
| 7 | The clock of AA stops in pauses (guess) |
| 0xA | Changes the counter on the screen: kind 3, 5 of 50 |
| 0xB, 0xC | Character: other modes for standing and talking, or the normal ones |
| 0x64, 0x65 | Takes the control from the player, or gives it back |
| 0x16000022 | Acts on the objects of all links that have one class (guess) |

## Unknown

See [Appendix D](D-unknown.md#triggers).
