# Dialogue

The dialogue has the texts of the characters that Spyro can talk to in S2 and S3. The texts are at the start of the
[moby data](55-mobys.md#moby-data) of the character. The fields of the class come behind the offsets, then the strings.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | speaker | S3: number for the [speech](71-music.md#speech-s3-12-bytes) |
| 0x01 | u8 | gives | What the character gives. See Items and payments |
| 0x02 | u8 | current | Number of the next text. It is 0 in the file, except in one moby of S3 (Nancy in entry 118) where it is 8 |
| 0x03 | u8 | last | Number of the last text. In some mobys of S2 it is 0xFF: they have no texts, and the name is the byte 0xFF |
| 0x05 | u8 | start | How a talk starts. See [Start of a talk](#start-of-a-talk) |
| 0x06 | s8 | sign_height | `sign_height` × 16 is the height of the talk sign above the position of the moby, in position units. The sign shows that Spyro can talk |
| 0x07 | u8 | hint | 0 in the file. 2 while the game shows the talk sign, else 0 |
| 0x08 | s32 | id | S2: number of the set of texts, 0 to 29, in the three homeworlds (entries 16, 34, 58). Mobys with the same number have the same texts. 255 in other levels and in S3, or 0. The game does not use it |
| 0x0C | u32 | name | Offset of the name, from the start of the scene |
| 0x10 | u32[last + 1] | texts | Offset of each text, from the start of the scene |

The name is a string. The byte 0xFF in place of a name: the moby is a sign without a name. The byte 0xFF in place of a text: the text is empty.
A text is `u8 size, commands, string`: `size` counts itself and the commands. All strings end with 0.

## Values

### Start of a talk

| `start` | Description |
|---|---|
| 0 | The player presses the button while Spyro is close |
| 1 | The talk starts by itself when Spyro is close. This is the value of almost all mobys in the file |
| 2 | The same as 1, but two flags of the game that stop other talks have no effect. In S3 the distance is also larger |
| 0xFF | The moby does not talk any more |

Close means a distance below 2560 position units, or below 2996 for `start` 2 in S3.
When a talk starts, the game sets `start` to 0. So the first talk starts by itself, and the player starts the next ones. Spyro must also be at the height of the
moby and look at it, and the moby must be visible.

### Commands

The numbers of texts, prices and items in the arguments are 1 more than the value. The argument 0xFF means that there is no text or price.

| Command | Bytes behind it, S2 | S3 | Description |
|---|---|---|---|
| 01 to 09 | 1 | 1 | When Spyro has just won an item in this level, the talk starts with this text. Command 01 is for the talisman (S2) or item 0 (S3), command 02 for item 0, command 03 for item 1, and so on. The argument is the class of the moby that he gets: 113 the orb, 132 the egg, or the class of the talisman, which is different in each level |
| 23 | 2 | 2 | The next text: a random number from the first to the second argument, but not the text before it |
| 24 | 1 | 1 | Condition: when it is true, the text becomes the current text. This occurs once. The conditions 1 to 10 are true if an item is won, with the same numbers as the commands 01 to 09. The conditions 11 to 20 are [flags of the level](#flags-of-the-level-s2) |
| 25 | 4 | 7 | See [Menu](#menu) |
| 26 | 0 | 0 | The character leaves after this text |
| 27 | 1 | 1 | Set a bit in a byte that the game saves for the level. The number of the bit is the argument − 1 |
| 28 | 1 | | Number of the [speech](71-music.md#speech-s2-8-bytes) |
| 29 | 1 | 1 | The next text follows at once |
| 2A | 0 | 0 | The character does not talk again |
| 2B | 0 | 0 | Set `start` to 2 when this text becomes the next text: it then starts by itself |
| 2C | 1 | 1 | Place of the camera: 1 or 2 |
| 2D | 1 | 1 | Difficulty: the number of stars that the game shows, 1 to 5, + 1 |
| 3B | | 0 | The text ends without a button, when the character has finished the animation with which he starts to talk |

### Menu

| S2 | S3 | Description |
|---|---|---|
| 0, 1 | 0 to 4 | Number of the text for each option. If bit 7 of the value − 1 is 1, the talk ends and the code of the class goes on |
| 2 | 5 | Number of a price. The first option costs so many gems |
| 3 | 6 | The text if Spyro has too few gems |

The prices are in the executable: S2 at 0x80064670, S3 at 0x80066EAC. A record is `s16 gems, s16 paid`. The game sets `paid` to 1 when Spyro has paid.

### Items and payments

| `gives` | Description |
|---|---|
| Bit 7 is 0 | Mask of the items (orbs or eggs) that the character gives. Bit 0: item 0, bit 1: item 1, and so on. Items of command 01 are not in the mask. It agrees with the commands 02 to 09 of the texts. The game does not use the mask, only the commands |
| Bit 7 is 1 | Moneybags. Bits 0 to 6: number of the price. If this price is paid when the level starts, the code of his class does not offer it again |

### Flags of the level (S2)

Condition `n` of command 24 is true if the byte at `0x8006ABED + n` is not 0. S3 has the same bytes at `0x800719F9 + n`, but no text uses them.

| Entry | Character | Condition | True when |
|---|---|---|---|
| 16 | Elora | 13 | Spyro has 3 or more orbs |
| 20 | Foreman Bud | 11, 12, 13 | The foreman of the first, second or third puzzle (behavior 3, 4, 5) sees that his puzzle is solved |
| 20 | Hulagirl Stella | 16 | The [power-up gate](31-gates.md#power-up-gate-s2) of her field 0x28 is in state 1: it is open |
| 24 | Amper | 11 | No moby of group 1 (the thieves) is left, and item 1 is not won |
| 28 | Advisor Moppet | 11 | Spyro has paid for the lesson to climb (price 5) |
| 34 | Elora | 11 | Spyro has 6 or more orbs |
| 38 | Shaman Tik | 11 | The power-up gate of his field 0x34 is not in state 0: it is open |
| 42 | Sergeant Tub | 11 | One of the yellow birds is hit |
| 42 | Sergeant Tub | 12 | Spyro talks to him more than 3600 steps (2 minutes) after that. The flag of condition 11 is then 0 again |
| 46 | Handel | 11, 12 | One flag is done, two flags are done (`substate` 11), and item 1 is not won |
| 52 | Satyr | 13, 14 | 5 satyrs are free, 6 satyrs are free |

### Signs in a text

| Sign | Description |
|---|---|
| `@` and a digit | Color of the text behind it. `@0` is normal |
| `&` | New line at the end of the text: first the question, then the options |
| `&[` | New line with a task |
| `\` | New line |
| `^` | A digit of a number: the price |
| `{`, `}`, `<`, `>` | Buttons, as in the [controls](22-scene.md#controls) |

## Rules

- A line is at most 434 pixels long. The game makes the other new lines.
- The same class can have dialogue in one moby and none in another.
- Every record of the speech table of S3 has a text in a moby, except two records in entry 134 (speaker 6). No moby there has this number,
  so the game never plays them.
- The cutscenes in the entries 37, 40 and 67 of S3 have a copy of the scene of the levels 164, 110 and 152. In these copies all texts are empty,
  but `speaker`, `gives` and `last` are the same as in the level.

## Example

Entry 98 of S3, moby 92, "Zoe": `speaker` = 10. Text 0 has no commands: "Hi Spyro. To look left or right, press the @4L2@0 or @4R2@0 buttons. ..."
