# Text

A text block contains all messages and menus of an archive in one language. A text is a list of records.
A record can move the cursor, change the style or insert a number.

- **Location:** member 3. [Script](20-script.md) group 48, op 49 gives 7 pairs `u32 offset, u32 size`, in the order of the [language settings](11-bzz.md#member-types).
- **Languages:** 5. The sizes for settings 5 and 6 are 0.
- **Use:** [actions](33-actions.md#text-and-menu) 1E, 20, 71 and 72.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16[n] | offsets | Offset of each text. `n` is `offsets[0] / 2`. |
| | Record[] | | Records of the texts |

### Record

**The numbers in a record are big-endian.**

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | command | See [Commands](#commands) |
| 0x01 | u16 | size | Size of the full record in bytes |
| 0x03 | | operand | Size and type: see Commands |
| | u8[] | characters | Up to the end of the record. Can be empty. |

Command 18 is only one byte. It has no size.

## Values

### Commands

| Command | Operand | Description |
|---|---|---|
| 00 | | Start of the text |
| 01 | | New line: y = y + 13 |
| 02 | u16 | Give this id to the message object |
| 03 | s16 | x of the cursor |
| 04 | s16 | y of the cursor |
| 05 | s8 | Style. −1 hides the characters. 69 changes between style 0 and 2 (flash). |
| 06 | | Reset the flags of command 10. No file uses it. |
| 07 | s16 | x, align left |
| 08 | s16 | x, align center |
| 09 | s16 | x, align right |
| 0A | u8 | Value for the test |
| 0B | s8 | Style if the test is true, as command 05 |
| 0C | u16 | Test: `L[n]` = value of command 0A |
| 0D | u16 | Test: `G[n]` = value of command 0A |
| 0E | u8 | Move with text movement slot `n` (action 4B) |
| 0F | u8 | Move with a common position, at a distance of `n × 800` pixels. No file uses it. |
| 10 | u8 | Set flags of the message. No file uses it. |
| 11 | u16 | End of a page. Show the page for `n` ticks. |
| 12 | u16 | Insert the number in `G[n]` |
| 13 | u16 | Insert the number in `L[n]` |
| 14 | u8 | Insert the symbol of the button for function `n`. See [Buttons](#buttons). |
| 15 | s16[4] | Background box: margins on the left, top, right, bottom of the text |
| 16 | s16[4] | Background box: x, y, width, height. No file uses it. |
| 17 | | Nothing. No file uses it. |
| 18 | | End of the text |
| 19 | | Draw in a different layer. No file uses it. |
| 1A | u16 | Show the next characters only if saved bit `n` is set |
| 1B | u16 | Show the next characters only if saved bit `n` is clear |
| 1C | u8 | Divide the text automatically into lines. See [Automatic lines](#automatic-lines). |
| 1D | u8 | Minimum number of digits for commands 12 and 13 |

`L[n]` and `G[n]` are [variables](34-variables.md).

### Automatic lines

Command 1C puts the text at the bottom of the screen, on a background box. The lines go from x = −175 to 175.

| Operand `n` | Effect |
|---|---|
| 0 | One line on a page |
| 1 to 50 | `n` lines on a page. If there are more lines, the player can change the page. |
| More than 50 | One page with all lines, in a box of `n − 50` lines. The last line is always in the box. |

### Default values

| Property | Default |
|---|---|
| x | −200, align left |
| y | −60 |
| Style | 0 |
| Value for the test | 255 |

### Characters

Two tables of 256 bytes in the executable give the picture and the width of each character.
The picture is a number in a font [sprite](44-sprites.md), counted from 1 in the order of the file. A character without a picture has 0.

| Code | Character |
|---|---|
| 20 | Space, 6 pixels |
| 09 | Tab, 24 pixels |
| 5F | In automatic lines: a space of 6 pixels at which the line does not break. In other texts: nothing. |
| 0A, 0B | SELECT, START |
| 0C, 0D, 0E, 0F | Right, left, up, down |
| 10, 11, 12, 13 | R1, R2, L1, L2 (no picture for L2) |
| 82 to 89 | Bars of a volume control, from short to long |
| AA, AB | Box with a check mark, empty box |
| AC, AD, AE, AF | Cross, square, triangle, circle |
| B0, B1 | Arrow to the left, to the right |
| F0 | Sack |
| 23, 9C, D9 and others without a picture | Nothing |

An item has a picture in color and a pale picture. The pale picture shows that the player does not have the item.

| Item | Color | Pale | Saved bit |
|---|---|---|---|
| Who cloak | 8F | 99 | 40 |
| Paint bucket | 8E | 98 | 41 |
| Sculpting tools | 90 | 9A | 42 |
| Hammer | 8C | 96 | 43 |
| Glue bucket | B8 | A3 | 44 |
| Cable car access card | B2 | A2 | 45 |
| Scissors | BA | A5 | 46 |
| Scout costume (guess) | BD | A8 | 47 |
| Hook | BC | A7 | 48 |
| Rope | B9 | A4 | 49 |
| Drill | BB | A6 | 50 |
| Heart of stone | 92 | 9B | 54 to 57 |
| Sleigh parts | B4, 7B, 7D, B6, 7F | B5, 7C, 7E, B7, 80 | 58 to 62 |
| Gift. No text uses it. | 8D | 97 | |

### Fonts

| Template | Contents |
|---|---|
| 24 | Plain letters |
| 104 | Letters on paper, and the items |
| 33 | Color palettes. Style `n` uses the palette of picture `n`. |

[Action](33-actions.md#text-and-menu) 65 selects template 24 or 104. At the start of a level, the game uses 24.

The symbols keep their own palette.

### Buttons

Command 14 finds the button in the table of button configurations. From 0x14 up, it uses the function `n − 0x14` and configuration 0.

| Function | Button in configuration 0 |
|---|---|
| 0, 1, 2, 3 | Square, circle, triangle, cross |
| 4, 5, 6, 7 | L1, L2, R1, R2 |
| 8, 9 | SELECT, START |
| 0A, 0B, 0C, 0D | Right, left, up, down |

## Rules

- The position (0, 0) is the center of the screen.
- Letters are Latin-1. See Characters for the other codes.
- Codes 82 to 9F are icons only in styles 3 and 4. Some characters in other styles are Windows-1252 punctuation, and the game draws an incorrect symbol for them.
- The text numbers are the same in all languages. `LANGUAGE` has more texts in English than in the other languages.
- Text 142 in French in `WRSX01` has an incorrect record. Part of command 1C is missing.

## Example

Part of text 41 of `WVDT01` in English. This is one line of the options menu.

```
00  00 03             start
0B  00 04  03         style 3 if the test is true
0C  00 05  00 1A      test L[26]
01  00 03             new line
07  00 05  00 64      x = 100, align left
04  00 05  FF B0      y = -80
05  00 04  FF         hidden, if the test is false
0A  00 0A  00  73 74 65 72 65 6F     value 0, "stereo"
```

The word "stereo" is visible only if L[26] is 0.

## Unknown

See [Appendix D](D-unknown.md#text).
