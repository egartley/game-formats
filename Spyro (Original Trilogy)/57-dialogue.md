# Dialogue

The texts of the characters that Spyro can talk to in Spyro 2 and Spyro 3. They are at the start of the
[object data](55-objects.md#object-data) of the character. The fields of the class come behind the offsets, then the strings.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | speaker | Spyro 3: number for the [speech](71-music.md#speech-spyro-3-12-bytes) |
| 0x01 | u8 | gives | What the character gives. See Items and payments |
| 0x02 | u8 | current | Number of the next text. 0 in the file |
| 0x03 | u8 | last | Number of the last text. 0xFF: there are no texts (12 objects of Spyro 2). The name is then 0xFF |
| 0x05 | u8 | start | 1: Spyro starts the talk with a button. 2: it starts when he is close. 0xFF: no more talk |
| 0x06 | s8 | sign_height | Height of the sign that Spyro can talk, above the position of the object. Unit: 16 |
| 0x07 | u8 | hint | 0 in the file. 2: the game shows the sign that Spyro can talk |
| 0x08 | s32 | id | Spyro 2: number of the set of texts, 0 to 29, in the three home worlds (entries 16, 34, 58). Objects with the same number have the same texts. 255 in other levels and in Spyro 3, or 0. The game does not use it |
| 0x0C | u32 | name | Offset of the name, from the start of the scene |
| 0x10 | u32[last + 1] | texts | Offsets of the texts |

The name is a string. The byte 0xFF in place of a name: the object is a sign without a name. The byte 0xFF in place of a text: the text is empty.
 A text is `u8 size, commands, string`: `size` counts itself and the commands. All strings end with 0.

## Values

### Commands

The numbers of texts, prices and items in the arguments are 1 more than the value. 0xFF: none.

| Command | Bytes behind it, Spyro 2 | Spyro 3 | Description |
|---|---|---|---|
| 01 to 09 | 1 | 1 | When Spyro has just won an item in this level, the talk starts with this text. 01: the talisman (Spyro 2) or item 0 (Spyro 3). 02: item 0. 03: item 1, and so on. The argument is the class of the object that he gets: 113 the orb, 132 the egg, or the class of the talisman, which is different in each level |
| 23 | 2 | 2 | The next text: a random number from the first to the second argument |
| 24 | 1 | 1 | Condition: the text becomes the current text, once. 1 to 10: an item is won, with the same numbers as the commands 01 to 09. 11 and more: a [flag of the level](#flags-of-the-level-spyro-2) |
| 25 | 4 | 7 | Menu. See Menu |
| 26 | 0 | 0 | The character leaves after this text |
| 27 | 1 | 1 | Set a bit that the game saves for the level |
| 28 | 1 | | Number of the [speech](71-music.md#speech-spyro-2-8-bytes) |
| 29 | 1 | 1 | The next text follows at once |
| 2A | 0 | 0 | The character does not talk again |
| 2B | 0 | 0 | Set `start` to 2 |
| 2C | 1 | 1 | Place of the camera: 1 or 2 |
| 2D | 1 | 1 | Difficulty: the number of stars that the game shows, 1 to 5, + 1 |
| 3B | | 0 | The text ends without a button, when the character has finished the animation with which he starts to talk |

### Menu

| Spyro 2 | Spyro 3 | Description |
|---|---|---|
| 0, 1 | 0 to 4 | Text for each option. Bit 7 of the value − 1: the talk ends, and the code of the class goes on |
| 2 | 5 | Number of a price. The first option costs so many gems |
| 3 | 6 | The text if Spyro has too few gems |

The prices are in the executable: Spyro 2 at 0x80064670, Spyro 3 at 0x80066EAC. A record is `s16 gems, s16 paid`.

### Items and payments

| `gives` | Description |
|---|---|
| Bit 7 is 0 | Mask of the items (orbs or eggs) that the character gives. Bit 0: item 0, bit 1: item 1, and so on. Items of command 01 are not in the mask. It agrees with the commands 02 to 09 of the texts. The game does not use the mask, only the commands |
| Bit 7 is 1 | Moneybags. Bits 0 to 6: number of the price. If this price is paid when the level starts, the code of his class does not offer it again |

### Flags of the level (Spyro 2)

Condition n of command 24 is true if the byte at 0x8006ABED + n is not 0. Spyro 3 has the same bytes at 0x800719F9 + n, but no text uses them.

| Entry | Character | Condition | True when |
|---|---|---|---|
| 16 | Elora | 13 | Spyro has 3 or more orbs |
| 20 | Foreman Bud | 11, 12, 13 | The foreman of the first, second or third puzzle (behavior 3, 4, 5) sees that his puzzle is solved |
| 20 | Hulagirl Stella | 16 | The [power-up gate](58-behavior.md#power-up-gate-spyro-2) of her field 0x28 is in state 1: it is open |
| 24 | Amper | 11 | No object of group 1 (the thieves) is left, and item 1 is not won |
| 28 | Advisor Moppet | 11 | Spyro has paid for the lesson to climb (price 5) |
| 34 | Elora | 11 | Spyro has 6 or more orbs |
| 38 | Shaman Tik | 11 | The power-up gate of his field 0x34 is not in state 0: it is open |
| 42 | Sergeant Tub | 11 | One of the yellow birds is hit |
| 42 | Sergeant Tub | 12 | 3600 ticks after that. The flag of condition 11 is then 0 again |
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
- The same class can have dialogue in one object and none in another.
- Every record of the speech table of Spyro 3 has a text in an object, except two records in entry 134 (speaker 6). No object there has this number,
  so the game never plays them.
- The cutscenes in the entries 37, 40 and 67 of Spyro 3 have a copy of the scene of the levels 164, 110 and 152. In these copies all texts are empty,
  but `speaker`, `gives` and `last` are the same as in the level.

## Example

Entry 98 of Spyro 3, object 92, "Zoe": `speaker` = 10. Text 0 has no commands: "Hi Spyro. To look left or right, press the @4L2@0 or @4R2@0 buttons. ..."
