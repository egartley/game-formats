# Value sheets

These are the rows of each [spreadsheet](70-spreadsheets.md) of kind 2. The size of a row is not in the file.
A spreadsheet is identified by its hashcode. "Id" is a number of the type 20xxxxxx that connects a row with an object.

| Hashcode | Files | Tables and row sizes | Contents |
|---|---|---|---|
| 14000001 | `test_sj` | 36, 48 | Not used |
| 14000005 | `gameinfo` | 64 | Not used |
| 14000006, 14000024 | Enemies, `realm1b` | 68, 24, 20 | [Enemies](#enemies-14000006-14000024) |
| 14000007 | `mrealm1a` | 48 | Not used |
| 1400000A | `realm1a` | 36, 48, 16 | [Table of numbers](#1400000a) |
| 14000011 | `gameinfo` | 28 in each table | [Tasks](#tasks-14000011) |
| 14000014 | `ballgdgt`, `realm4c`, `testball` | 96 | [Ball gadget](#ball-gadget-14000014) |
| 14000016, 1400001C | `gamestat` | 24, 28 in each table | [Developers](#developers-14000016-1400001c). Not used. |
| 14000019, 1400001B, 14000022, 14000029 | `realm1b`, `realm2a`, `realm3a`, `realm4d`, `test_bch`, `test_ka` | 44 | [Generators](#generators) |
| 1400001E, 14000021 | `test_bch`, `realm1b` | 12 | [Sequencers](#sequencers) |
| 14000020 | `gameinfo` | 32 | [Shop](#shop-14000020) |
| 14000023 | `mr1_spy` to `mr4_blk` | 36, 8, 8 | [Minigames](#minigames-14000023) |
| 14000025 | `jupiter` | 32 (guess) | [Jupiter](#jupiter-14000025) |
| 14000027 | `gameinfo` | 16, 8 | [Help texts](#help-texts-14000027) |
| 14000028 | `gameinfo` | 8, 6 | [Totals and limits](#totals-and-limits-14000028) |
| 1400002A | `realm4d` | 24 | No code that reads it was found |
| 1400002B | `realm3z` | 80, 12 (guess) | [Bosses](#bosses-1400002b-1400002c) |
| 1400002C | `gnasty` | 128, 16 (guess) | [Bosses](#bosses-1400002b-1400002c) |
| 1400002D | `credits` | 20 in each table | [Credits](#credits-1400002d) |
| 1400002E | `titles` | 16 | [Gallery of characters](#galleries-1400002e-1400002f) |
| 1400002F | `titles` | 12 | [Gallery of pictures](#galleries-1400002e-1400002f) |

## Shop, 14000020

One row for each thing in the shop.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | entity | Hashcode of the model |
| 0x04 | u32 | file | File of the model |
| 0x08 | u32 | name | [Text](72-text.md) |
| 0x0C | u32 | description | Text |
| 0x10 | u16 | price | In gems |
| 0x12 | u16 | other_price | The game uses this price in a second mode of the shop, which a trigger selects. It is much higher, for example 30000 instead of 1500 for the Butterfly Jar. |
| 0x14 | s16 | stock | How many the player can buy, or −1 for no limit |
| 0x16 | u16 | amount | For a magazine or the keychain: the limit increases by this number |
| 0x18 | u32 | needs | Bits 0 to 28 are abilities that the player must have. Bit 30 means "only in the second mode", bit 31 "only in the normal mode", and bit 29 "only while the player does not have `gives`". |
| 0x1C | u32 | gives | Abilities that the player gets |

Bits of abilities in these fields: 20 ice, 40 electricity, 80 water, 4000 the lock-picks (guess from the names of the rows).

## Tasks, 14000011

The list of tasks in the status screen. Each table is for one or more levels. A row with `task` = 0xFFFFFFFF starts a new level, and the rows after it are its tasks.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | task | 45xxxxxx, or 0xFFFFFFFF |
| 0x04 | u32 | text | Long text. In the row of a level: the file of the level. |
| 0x08 | u32 | title | Short text. In the row of a level: a second hashcode, or 0xFFFFFFFF. |
| 0x0C | u8 | on_enter | With bit 0, the task starts when the player is in this level |
| 0x0D | u8 | start_kind | See the next table |
| 0x0E | u16 | zero | 0 |
| 0x10 | u32 | start_value | The task appears in the list when this is reached |
| 0x14 | u32 | end_kind | The game reads only the lowest byte |
| 0x18 | u32 | end_value | The task is done when this is reached |

| Kind | The value is |
|---|---|
| 0 | No condition |
| 1 | A number that the level counts |
| 2 | Dark gems |
| 4 | Light gems |
| 8 | An [objective](24-trigger-values.md#hashcodes-in-values) |
| 10 | Gems |
| 20 | The value 1 means that the player has the lock-pick |

## Help texts, 14000027

Table 0 has the texts that the player can read again. Table 1 has the characters that have such texts.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | objective | The text is in the list when this objective is done |
| 0x04 | u32 | text | |
| 0x08 | u32 | title | |
| 0x0C | u8 | characters | 1 Spyro, 2 Hunter, 4 Sgt. Byrd, 8 Blink, 10 Sparx, 20 Spyro shooter, 40 ball gadget |
| 0x0D | u8[3] | | 0 |

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | name | Text |
| 0x04 | u8 | character | One of the bits above |
| 0x05 | u8[3] | | 0 |

## Totals and limits, 14000028

Table 0 has the number of things in each level. In all levels together, there are 40 dark gems, 100 light gems and 80 dragon eggs.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | file | File of the level |
| 0x04 | u8 | dark_gems | |
| 0x05 | u8 | light_gems | |
| 0x06 | u8 | eggs | |
| 0x07 | u8 | zero | 0 |

Table 1 has the start values of the player.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | kind | See the next table |
| 0x02 | u8 | start | |
| 0x03 | u8 | limit | |
| 0x04 | u8 | highest | The limit with all magazines |
| 0x05 | u8 | zero | 0 |

| Kind | For | Values |
|---|---|---|
| 1 | Fire bombs | 0, 10, 50 |
| 2 | Ice missiles | 0, 4, 20 |
| 4 | Water bombs | 0, 20, 100 |
| 8 | Ball lightning | 0, 2, 10 |
| 10 | Health: both values are 20 | 20, 20 |
| 20 | Lock-picks | 0, 1, 3 |
| 40 | A time in seconds: `start` | 120 |

## Minigames, 14000023

Table 0 has one row for each time that the player can play the minigame: easy, hard, and again for the best time.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | intro | Text with the task |
| 0x04 | u32 | win | Text |
| 0x08 | u32 | lose | Text |
| 0x0C | u32 | map | Hashcode of the map, or 0xFFFFFFFF for no change |
| 0x10 | u32 | needs | The row is valid when this objective is done. With 0xFFFFFFFF, it is always valid. The last valid row counts. |
| 0x14 | u32 | gives | Objective for winning, or 0xFFFFFFFF |
| 0x18 | u32 | flags | See the next table |
| 0x1C | u32 | time | Used with flag 1. In seconds (guess). |
| 0x20 | u32 | goal | Used with flags 2 and 4. A number of things to do (guess). |

| Flag | Description |
|---|---|
| 1 | The game uses `time` |
| 2, 4 | The game uses `goal` |
| 8, 10, 20 | Use table 1, 2 or 3. If the table does not exist, the last one. |
| 40, 80, 100, 200, 400 | The game stores the number 2, 4, 6, 8 or −1. Its meaning is open. |

Only `mr1_spy` and `mr3_spy` have tables 1 and 2. Their rows are pairs: u32 id of a generator or an object, and f32 delay in seconds (guess).

## Enemies, 14000006, 14000024

Most enemies have their own copy of this spreadsheet in their file. An enemy finds its row with its id. A value of 0 means that the enemy keeps the value of its class.
Distances are in units of the map, and ignore the height.

Each `_center` moves the center of the circle along the z axis of the enemy, by −1 × the value.

### Table 0

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | |
| 0x04 | f32 | notice | The enemy notices the player inside this distance |
| 0x08 | f32 | notice_center | |
| 0x0C | f32 | follow | The enemy follows the player while it is inside this distance |
| 0x10 | f32 | follow_center | |
| 0x14 | f32 | attack | Distance for an attack |
| 0x18 | f32 | attack_2 | Distance for a second kind of attack |
| 0x1C | f32 | attack_center | |
| 0x20 | f32 | far_attack | Largest distance for an attack from far away |
| 0x24 | f32 | far_attack_near | Smallest distance for it |
| 0x28 | f32 | far_attack_center | Here the value is not multiplied by −1 |
| 0x2C | f32 | home | The enemy stays inside this distance from its start position |
| 0x30 | f32 | home_center | |
| 0x34 | u16 | attacks | Attacks that work against the enemy (guess) |
| 0x36 | u16 | state | Bits 0 to 2 are the health. With bit 1000, the enemy has armor or a shield. The other bits are open. |
| 0x38 | u8 | | The game reads it as the health, but then uses `state` |
| 0x39 | u8 | unknown_39 | 20 in most rows. The default is 25. The game gives it to the attack. |
| 0x3A | u16 | | 0 or 1 |
| 0x3C | f32 | wait | Time between two attacks, in seconds |
| 0x40 | u32 | armor | Id of the row in table 1, or 0xFFFFFFFF. Exactly the enemies with bit 1000 have it, except one. |

### Table 1, values after the armor is lost

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | |
| 0x04 | u32 | skin | Hashcode 0Dxxxxxx of the [skin](50-skins.md) without the armor, or 0xFFFFFFFF |
| 0x08 | u32 | unknown_08 | 0 or 1. Not used. |
| 0x0C | u16 | attacks | Like table 0 |
| 0x0E | u16 | state | Like table 0 |
| 0x10 | u8[4] | | Like 0x38 in table 0 |
| 0x14 | f32 | wait | Like table 0 |

### Table 2, only for some classes

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | |
| 0x04 | f32 | range | A distance from the player |
| 0x08 | f32 | unknown_08 | 4.0 or 3.5 |
| 0x0C | f32 | unknown_0C | 10.0 or 8.0 |
| 0x10 | u32 | next | Id of another row in this table, or 0xFFFFFFFF |

## Generators

A generator is a hut or a similar object that creates enemies. Value 0 of its [trigger](24-trigger-values.md) is the hashcode of the spreadsheet, and value 1 is the id of the row.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | |
| 0x04 | u32 | type | [Type](23-trigger-types.md) of the object that it creates, 41xxxxxx |
| 0x08 | u32 | subtype | 42xxxxxx |
| 0x0C | u16 | restart | While the generator pauses, it continues when fewer than this number exist |
| 0x0E | u16 | limit | The generator creates an object only when fewer than this number exist |
| 0x10 | f32 | time | Time between two objects, in seconds |
| 0x14 | u32[2] | values | Values 0 and 1 of the new object. 0 means no change. |
| 0x1C | u32 | | Value 2 (guess). Not used. |
| 0x20 | u32[3] | | Values 3, 4 and 5 of the new object |

The numbers of the values are a guess from their order in memory. For most enemies, 0x20 is a [path](21-map-objects.md), 0Bxxxxxx.

## Sequencers

The trigger type [Sequencer](23-trigger-types.md) goes through the rows in an endless loop. Value 6 of its trigger is the hashcode of the spreadsheet.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | Which link of the trigger gets the event: the link to the object with this id |
| 0x04 | f32 | time | Waits this time before the event, in seconds |
| 0x08 | u32 | event | 16xxxxxx. 1 or 2 in the test file. |

## Ball gadget, 14000014

One row for each ball, with the texture as its first value. The game copies the rows.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | texture | 06xxxxxx |
| 0x04 | f32 | unknown_04 | The game changes it to 1.5 |
| 0x08 | f32[18] | | Settings of the movement (guess) |
| 0x50 | f32 | unknown_50 | The game multiplies it by a constant |
| 0x54 | u32[3] | sounds | 1Axxxxxx |

## Credits, 1400002D

Table 0 has the lines from top to bottom. The other tables are parts that a line of table 0 inserts.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32[3] | texts | Columns. 0xFFFFFFFF means empty. With one text, it is in the middle. With two, each has half of the width, with three, each has a third. |
| 0x0C | u32 | style | See the next table |
| 0x10 | u8 | number | Height of an empty line in pixels, or number of the table to insert |
| 0x12 | u16 | language | 0 means all languages. Otherwise only for one language. |

| Style | Description |
|---|---|
| 1 | Empty line |
| 2 | [Font](73-fonts.md) 07000003 with the scale 1.0 |
| 4 | Font 07000003 with the scale 0.8. Without 2 and 4, it is font 07000001 with the scale 1.0. |
| 8 | Inserts table `number` |
| 10, 20, 40, 80 | Colors: 326480, C84040, 4040C8, 40C840, as alpha, blue, green and red without the alpha. Otherwise FFFFFF. |
| 400 | The line is not visible |

The values of `language` are 1 for language 0 (English), 2 for language 2 (French), 4 for 3, 8 for 4, 10 for 5, and 20 for 10.

## Galleries, 1400002E, 1400002F

Extras in the main menu.

| 1400002E | 1400002F | Type | Name | Description |
|---|---|---|---|---|
| 0x00 | 0x00 | u32 | file | |
| 0x04 | | u32 | skin | 0xFFFFFFFF in all rows. The name is a guess. |
| 0x08 | 0x04 | u32 | item | An animation 03xxxxxx, or a texture 06xxxxxx |
| 0x0C | 0x08 | u32 | flags | With bit 0, the row is only visible when a condition of the game is true |

## Bosses, 1400002B, 1400002C

The game copies the rows of table 0 to the boss object, and each row is for one part of the fight (guess). No code that reads table 1 was found.
In 1400002C, a row has 27 f32, then u32, u32, f32, u32, u32. The other columns are open.

## Jupiter, 14000025

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | id | |
| 0x04 | f32[4] | | Settings of the enemy. 0 means no change. |
| 0x14 | u16 | flags | |
| 0x16 | u16 | | 256 |
| 0x18 | u32 | | 20. The code reads an f32 here, so it expects an older or newer form of the row. |
| 0x1C | f32 | | 6.0 |

## 1400000A

The game uses only table 2 of `realm1a`. A row has 16 bytes: u32 number, and three f32. Which object uses it is open. Tables 0 and 1 refer to animations of the types 54xxxxxx and 53xxxxxx.

## Developers, 14000016, 1400001C

- 14000016 is a screen with statistics. A row has the kind of the element, a text, and four numbers for the position and the size (guess).
- 1400001C lists start points for tests, with a name such as "2 - Seen Elder, Visit Hunter", levels, scripts, abilities and objectives.
- One text in 1400001C, 2800018D, does not exist.

The code of this version does not use these spreadsheets, and not the spreadsheets of kind 1 in the same file.

## Unknown

See [Appendix D](D-unknown.md#spreadsheets-texts-and-fonts).
