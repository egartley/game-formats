# Screens

Two files contain the screens of the interface: where each picture, text and box is, and how it moves. The format is GUIB. Pictures and texts are in EDB files.

| File | Screens |
|---|---|
| `panel.bin` | Display during the game, status screens, shop, minigames, credits |
| `titles.bin` | Galleries and minigames of the title screen |

- **Pictures:** textures and scripts of `panel.edb`, also for the screens in `titles.bin`.
- **Texts:** [texts](72-text.md) of `text.edb`, drawn with [font](73-fonts.md) 07000001.

## Layout

A file is a header and a list of screens without space between them. There are no offsets: to find a screen, read all screens before it.

### Header (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | char[4] | magic | `GUIB` |
| 0x04 | u16 | version | 17. Not used. |
| 0x06 | u16 | count | Number of screens |
| 0x08 | u32 | size_without_tracks | Size of the header, the screens and the items, without the tracks: `12 + 8 × screens + 56 × items`. Not used. |
| 0x0C | Screen[count] | | |

### Screen

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | 61xxxxxx. See [Hashcodes of screens](#hashcodes-of-screens). |
| 0x04 | u32 | count | Number of items |
| 0x08 | Item[count] | | Sorted by `layer` |

### Item

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | layer | The items of a screen are sorted by it |
| 0x01 | s8 | parent | Index of the item that this item is attached to, or −1. The parent can be later in the list. |
| 0x02 | u16 | options | Settings for the class. See [Options](#options). |
| 0x04 | u16 | style | See [Style](#style) |
| 0x06 | u16 | text_style | See [Text style](#text-style) |
| 0x08 | u32 | visual | Hashcode of a texture (06) or script (04), or 0xFFFFFFFF |
| 0x0C | u32 | file | File of `visual`: 01000028, `panel.edb`. 0xFFFFFFFF without a `visual`. |
| 0x10 | u32 | text | Hashcode of a text, or 0xFFFFFFFF. 28000000 means that the code sets the text, such as a number. Not used if the item has a `visual`. |
| 0x14 | u32 | name | 61xxxxxx. The code finds the item with it, for example to change the text. 0xFFFFFFFF: no name. |
| 0x18 | u32 | class | 60xxxxxx. See [Classes](#classes). 0xFFFFFFFF: default class. |
| 0x1C | u32 | value_1 | What the item shows. See [Shown values](#shown-values). |
| 0x20 | u32 | value_2 | A number that belongs to `value_1`, or 0xFFFFFFFF |
| 0x24 | f32 | u0 | Left side in the texture |
| 0x28 | f32 | u1 | Right side. 4.0 repeats the texture four times. If `u1` is smaller than `u0`, the picture is mirrored. |
| 0x2C | f32 | v0 | Top side |
| 0x30 | f32 | v1 | Bottom side |
| 0x34 | u32 | count | Number of tracks |
| 0x38 | Track[count] | | |

### Track

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | name | 61xxxxxx, or 0xFFFFFFFF. See [Tracks](#tracks). |
| 0x04 | u8 | count | Number of keys |
| 0x05 | u8 | rate | Frames in a second: 60 or 30 |
| 0x06 | u16 | length | The track ends when the time is larger than this frame |
| 0x08 | Key[count] | | Sorted by `frame` |

### Key (24 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32 | x | Left side |
| 0x04 | f32 | y | Top side |
| 0x08 | f32 | width | |
| 0x0C | f32 | height | |
| 0x10 | u8[4] | color | Red, green, blue, alpha. 128 is 1.0. |
| 0x14 | u16 | frame | |
| 0x16 | u16 | sides | Lines of a box: 1 left, 2 right, 4 top, 8 bottom. 0 means all four. Only for items with style 4. |

## Values

### Style

| Flag | Description |
|---|---|
| 1 | The size is relative to the screen, also if the item has a parent |
| 2 | The item is in a second group of the screen. Only the status screens have this group. |
| 4 | Box: the game draws a green frame with a black edge, 4 pixels wide, on top of the picture |

### Text style

| Flag | Description |
|---|---|
| 1 | Left |
| 2 | Center |
| 4 | Right |
| 10 | Black shadow, 2 pixels to the right and below |

Each item has one of the first three flags. The text is always in the middle of the height.

### Tracks

Different screens use these names in their own way. This is the use in most of them.

| Hashcode | Description |
|---|---|
| FFFFFFFF | The item does not move, or the item moves only with its parent |
| 61000027 | Shop: shakes the picture |
| 61000028 | The item appears |
| 61000029 | The item disappears. On the status screens: change to the map. |
| 6100002A | Waits. The game repeats it. |
| 6100002B, 2E, 30, 44 | Status screens: change to another screen. 2B to 24, 2E to 23, 30 to 2F, 44 to 43 (the last two digits of the hashcode of the new screen). |
| 6100002C | Shop: change to another thing |
| 6100002D | The status screens open. Shop: change to another thing in the other direction. |
| 61000048, 61000049 | An arrow or button disappears or appears |

### Classes

| Hashcode | Class | Shows |
|---|---|---|
| FFFFFFFF, 60000009 | `GUI_ScreenItem` | The picture, or the text |
| 60000004 | `GUI_PanelItem` | A value of the game during play |
| 60000005 | `GUI_ShopList` | Things in the shop |
| 60000006 | `GUI_ScreenItem` | Map of a level |
| 60000007 | `GUI_StatusItem` | A value of the game on a status screen |
| 60000008 | `GUI_ScreenItem` | [Tasks](71-value-sheets.md#tasks-14000011) |
| 6000000A | `MiniGame_Tasks` | Goals of a minigame |
| 6000000C | `GUI_ShopAttendent` | Moneybags |
| 6000000D | `GUI_ScreenItem` | Titles of the [help texts](71-value-sheets.md#help-texts-14000027) |
| 6000000F | `GUI_EggSelector` | Selected group of dragon eggs |
| 60000010 | `GUI_CreditsItem` | [Credits](71-value-sheets.md#credits-1400002d) |
| 60000011, 60000012 | `GUI_ModelList`, `GUI_ArtList` | Number in the [galleries](71-value-sheets.md#galleries-1400002e-1400002f) |
| 60000013 | `GUI_ModelViewer` | Model of the gallery |
| 60000014 | `GUI_MGList` | List of the minigames |

The names come from the executable. Classes with the name `GUI_ScreenItem` have their own code, but no own name.

### Shown values

`value_1` of the classes 60000004 and 60000007.

| Hashcode | Description |
|---|---|
| 61000015 | Gems |
| 61000016 | Dragon eggs |
| 61000017 | Dark gems |
| 61000018 | Light gems |
| 61000019 | Ammunition. Which one depends on the character and on the selected breath. |
| 6100001B | A vertical bar. See [Options](#options). |
| 6100001C | Time of a minigame, as minutes and seconds |
| 6100001D | Display: things that the player must still get or destroy. Status screen: progress in the game, in percent. |
| 6100001E | Display: pictures of the completed groups of 6100001D |
| 61000022 | A horizontal bar, with a picture of its owner at the right side |
| 6100004D | The Butterfly Jar. It is dark if the player does not have it. |
| 6100004E | Lock-pick number `value_2`. It is dark if the player has fewer lock-picks, and hidden if the limit is lower. |
| 6100005C | A sign that appears for 9 seconds when the player gets a new task |
| 61000054 | All abilities and ammunition, as models. See Power-ups. |

On the status screens, `value_2` of 61000016 is 1 and has no known reader.

### Options

For the class 60000004:

| Flag | Description |
|---|---|
| 1, 2, 4 | Side from which the item comes: left, right, bottom. Without these flags: top. Used only if the item has no track 61000028. |
| 10 | Bar for the special powers that the player has for a limited time. The game changes the picture and the color of the bar for each power. |
| 20 | Hidden while a message or a dialog is on the screen |
| 80 | The first of the two kinds of ammunition of Sparx and Sgt. Byrd. Without it: the second kind. |
| 100 | 6100001D is a pair of bars, not a row of pictures |
| 200 | Bar for Blinky: a value from 0 to 900 that becomes lower with the time (guess: fuel of the jetpack). Without 10 and 200, the bar shows a value from 0 to 10, for Sgt. Byrd and Sparx (guess: energy for fast flight). |
| 400 | Always visible |
| 8, 40 | No code that reads them was found |

A text with flag 1 that has a panel item as parent shows its number in the form for the left side.

For the class 60000007, flag 1 shows the total of the game and not that of the level. Flag 2 draws a model for each kind of dragon egg.

### Hashcodes of screens

| Hashcode | Class | Description |
|---|---|---|
| 61000004 | `GUI_Panel` | Display for Spyro, and for a character without an entry in the table |
| 61000005 | `PanelShop` | Shop |
| 61000010 | `GUI_Status` | Map |
| 61000014 | `GUI_Panel` | Display for Hunter |
| 6100001A | `GUI_Panel` | Display for Sgt. Byrd |
| 6100001F | `Panel_MiniGame` | Goals and result of a minigame |
| 61000020 | `GUI_Panel` | Display for Spyro in the shooting games |
| 61000021 | `GUI_Panel` | Display for Sparx |
| 61000023 | `GUI_Status` | Collected eggs and gems |
| 61000024 | `GUI_Status` | Task list |
| 6100002F | `GUI_Status` | Help |
| 61000041 | `GUI_Panel` | Display for Blinky |
| 61000043 | `GUI_Status` | Power-ups |
| 61000045 | `GUI_Credits` | Credits |
| 6100004A | `GUI_Panel` | Display for the ball gadget |
| 6100004B | `GUI_ModelView` | `titles.bin`: gallery of characters |
| 6100004C | `GUI_ArtView` | `titles.bin`: gallery of pictures |
| 6100005F | `GUI_MiniGames` | `titles.bin`: minigames |

The table for the displays is in the executable at 0x43E978. An entry has 12 bytes: number of the character, number of its form, hashcode of the screen. The entry with the character 0 is the end.

### Power-ups

The table at 0x43F190 in the executable has the models of 61000054, until 0xFFFFFFFF. An entry has 32 bytes.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | entity | In `panel.edb` |
| 0x04 | u32 | text | Name |
| 0x08 | s16, s16, u32 | number | Function for the number that the player has: offset for the object, a value that is not 0 if there is a function, and the address |
| 0x10 | s16, s16, u32 | limit | The same for the largest number |
| 0x18 | u32 | ability | The model is dark if the player does not have these bits. 0: no bit. |
| 0x1C | u32 | flags | 2: the model is dark if the number is 0. 1: see [Appendix D](D-unknown.md#screens). |

| Entity | Name | Ability |
|---|---|---|
| 02000077, 0200023F | Fire bombs, magazine | |
| 020000A7, 0200023E | Ball lightning, magazine | 40 |
| 02000114, 02000241 | Aqua bombs, magazine | 80 |
| 020000A1, 02000240 | Ice missiles, magazine | 20 |
| 0200023B | Horn Dive | 20000 |
| 0200023A | Double value of gems | 200 |
| 0200014B | Extra health unit | 4 |
| 0200014C, 02000242 | Lock-picks, keychain | |
| 020001B1 | Butterfly Jar | 40000 |

## Rules

### Position and size

- A screen has 1280 × 960 units. The picture of the console has 512 × 448 pixels, so a pixel is 2.5 × 2.143 units.
- For an item with a parent, 1280 × 960 units are the size of the parent, and the position counts from its upper left corner:
  `x = parent x + key x × parent width / 1280`, and `width = key width × parent width / 1280`. y and height use 960.
- Texts are not scaled. A text that is wider than its item gets more lines, and lines that do not fit in the height are not drawn. See [Lines](73-fonts.md#lines).

### Movement

- When a screen opens, each item has the values of its first track at frame 0. Then the code starts a track by name.
- Starting a track also starts the track with the same name in all items that are attached to the item.
- Between two keys, the position, size and color change linearly. `sides` is that of the next key.
- Before the first key, the item keeps its old values. After the last key, it keeps the values of that key.
- An item without the track that starts does not change.
- A track that repeats starts again at frame 0 or at its first key. The code selects which.

### Drawing

- The game creates and draws the items in the order of the file, so a later item is on top.
- The color multiplies the texture or the font. A button picture in a text keeps its own colors.

## Example

`titles.bin`, the first screen and its first item.

```
0000  47 55 49 42   magic                GUIB
0004  11 00 03 00   version 17, 3 screens
0008  2C 05 00 00   size_without_tracks  12 + 8 × 3 + 56 × 23 = 1324
000C  4B 00 00 61   hashcode             gallery of characters
0010  07 00 00 00   count                7 items
0014  00 FF 00 00   layer 0, parent −1, options 0
0018  00 00 02 00   style 0, text_style 2: center
001C  FF FF FF FF   visual               none
0020  FF FF FF FF   file
0024  39 00 00 28   text                 "~E Exit"
0028  FF FF FF FF   name
002C  FF FF FF FF   class                default
0030  FF FF FF FF   value_1
0034  FF FF FF FF   value_2
0038  00 00 00 00   u0 0.0
003C  00 00 80 3F   u1 1.0
0040  00 00 00 00   v0 0.0
0044  00 00 80 3F   v1 1.0
0048  01 00 00 00   count                1 track
004C  FF FF FF FF   name
0050  01 3C 1E 00   1 key, rate 60, length 30
0054  00 A0 07 44   x 542.5: pixel 217
0058  B6 6D 58 44   y 865.71: pixel 404
005C  00 00 43 43   width 195.0: 78 pixels
0060  DB B6 4D 42   height 51.43: 24 pixels
0064  80 64 32 7F   color: red 1.0, green 0.78, blue 0.39, alpha 1.0
0068  00 00 00 00   frame 0, sides 0
```

## Unknown

See [Appendix D](D-unknown.md#screens).
