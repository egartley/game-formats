# Triggers

A trigger is a record in a [map](20-maps.md) that creates an object of the game, such as a chest, a character or an enemy, or starts an action,
such as loading the next level. Triggers can have a small program.

| Subpage | Subject |
|---|---|
| [Trigger types](23-trigger-types.md) | List of all types with their names |
| [Trigger values](24-trigger-values.md) | The values of the most used types |
| [Trigger scripts](25-trigger-scripts.md) | The compiled programs: functions, variables, events |
| [Trigger instructions](26-trigger-instructions.md) | The instructions of the programs |

All offsets are relative.

## Layout

### TriggerHeader (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | count | Number of triggers |
| 0x04 | s32 | triggers | Relative offset of the TriggerEntry array |
| 0x08 | s32 | scripts | Relative offset of the [script index](25-trigger-scripts.md#scriptentry-8-bytes). It is the same position as `types` if there are no scripts. |
| 0x0C | s32 | types | Relative offset of the TriggerType array. It ends at `shapes`. |
| 0x10 | s32 | shapes | Relative offset of the TriggerShape array |

| Structure | Offset | Type | Name | Description |
|---|---|---|---|---|
| TriggerEntry | 0x00 | s32 | trigger | Relative offset of a Trigger |
| TriggerEntry | 0x04 | s32 | unknown_04 | −1 in all files |
| TriggerType | 0x00 | u32 | type | `0x41000000 + number` |
| TriggerType | 0x04 | u32 | subtype | `0x42000000 + number` |
| TriggerType | 0x08 | u32[2] | zero | 0 |

### Trigger (48 + 4 × n bytes)

`n` is the number of bits in `values_mask`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | type | Index of the TriggerType |
| 0x02 | u16 | unknown_02 | |
| 0x04 | u32 | flags | The meaning depends on the type |
| 0x08 | u32 | values_mask | One bit for each value. See Values. |
| 0x0C | f32[3] | position | |
| 0x18 | f32[3] | rotation | Angles around x, y and z, in radians |
| 0x24 | f32[3] | scale | Scale of the object. Some types do not use it. |
| 0x30 | u32[n] | values | In the order of the bits, from the lowest |

### TriggerShape (48 bytes)

A volume around the trigger. An object can test if the player is in it.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | 0xFFFFFFFF (guess: a hashcode) |
| 0x04 | u16 | unknown_04 | 0 |
| 0x06 | u8 | form | 0 is a box, 1 is a sphere. See [Forms](42-entities.md#forms). |
| 0x07 | u8 | unknown_07 | 0 |
| 0x08 | f32[3] | size | Box: half of the length of each side. Sphere: the radius, 0.0, 0.0. |
| 0x14 | f32[3] | position | Center, added to the position of the trigger. 0.0 in all files. |
| 0x20 | f32[4] | rotation | Quaternion. 0.0, 0.0, 0.0, 1.0 in all files. |

## Values

### Values of a trigger

Parameters without a bit in `values_mask` are 0, and links without a bit are −1.

| Bits | Name | Description |
|---|---|---|
| 0 to 8 | Parameters | The meaning depends on the type. See [Trigger values](24-trigger-values.md). |
| 9 | Parameter 9 | Mostly 0. One type reads it. |
| 10 | Options | See Options |
| 11 | Distance | f32. See Distance. |
| 12 | Handler | Index of an entry in a table of the level, see option 4 (guess) |
| 13 | Parameter 13 | `0x78000000 + number`. The number is mostly 0. |
| 14, 15 | Parameters | Not in any file |
| 16 to 23 | Links | Index of another trigger of the map. The code calls them link 0 to link 7. |
| 24 | Record | Hashcode of an entity, an animation or a script. See Model of an object. |
| 25 | File | Hashcode of the EDB with the record. Without this bit, the record is in the EDB of the map. |
| 26 | Script | Index in the [script index](25-trigger-scripts.md#scriptentry-8-bytes) |
| 27 | Shape | Index of a TriggerShape |
| 28 | Color | R, G, B, alpha (guess: for the editor) |

### Options

Flags in the value 10.

| Flag | Description |
|---|---|
| 1 | The distance does not create or remove the object. Only other objects create it, for example with a link. |
| 2 | The value 11 is the distance |
| 4 | A different handler creates the object, see the value 12. Only few triggers have it. |
| 8 | The game does not wait for the file of the value 25. No trigger has it. |
| 10 | The distance ignores the height |
| 20 | The trigger creates and removes also the objects of its links |
| 40 | The trigger does not test the distance |
| 80 | The trigger does not test the zone |
| 100 | See [Appendix D](D-unknown.md#triggers) |
| 200 | Another object makes this object appear: it is hidden or very small at first (guess) |
| 400 | The object is not created if the player is nearer than 12.0 |

## Rules

### Types

The game searches its table of types for an entry with the same `type` and `subtype`:

1. A `subtype` of 0xFFFFFFFF counts as 0x42000001.
2. If there is no entry, and `subtype` is 0x42000001, the first entry with the same `type` is used.
3. If there is still no entry, the first entry of the table is used. It creates an object without an action.

### Distance

An object does not exist all the time. In each frame, the game tests the distance between the trigger and the player:

- The object is created when the distance is less than `limit − 1.0`, and removed when it is more than `limit + 1.0`.
  If the object exists, its own position is used, not that of the trigger.
- `limit` is the value 11 if option 2 is set, or a setting of the level.
- The zone of the trigger must also be visible, except with option 80.
- If the object is in another EDB, the game first loads this file.

### Model of an object

Most objects show the record of the value 24, but each type also has a record of its own. The trigger can replace it only in these cases:

- The value 24 is an animation (type 3) or a script (type 4).
- The value 24 is an entity (type 2), and the record of the type is also an entity.

`scale` of the trigger becomes the scale of the object.

### Saved state

Each type has a number of bits that the game keeps when the object is removed, for example "the chest is open". The bits of all triggers of a map are
in one row, in the order of the triggers. A trigger with `n` bits needs `n + 1` bits, and a trigger without bits needs none.
The first of the `n + 1` bits is 1 when the game has stored the state. Before that, the object starts in its normal state.
The Blinky minigames have a row with a fixed size, which is enough for both of their maps: `mr1_blk` 300, `mr2_blk` 500, `mr3_blk` 350 and `mr4_blk` 850 bits.
[Trigger types](23-trigger-types.md) has the number for each type.

## Example

`r1linkab.edb`, trigger 9 of the only map. It loads the next level. Offsets are from the start of the map.

```
08A8  03 00 04 00                            type 3, unknown_02 = 4
08AC  00 00 00 00                            flags        0
08B0  1F 22 00 00                            values_mask  bits 0 to 4, 9 and 13
08B4  2B 4F 98 42 4D A8 67 BE 52 56 8E 43    position     76.15, −0.23, 284.67
08C0  00 00 00 00 AD 2C 0E 3E 00 00 00 80    rotation     0.0, 0.14, −0.0
08CC  FF FF 7F 3F 00 00 80 3F FF FF 7F 3F    scale        1.0, 1.0, 1.0
08D8  00 00 A0 41                            value 0      width 20.0
08DC  00 00 A0 41                            value 1      height 20.0
08E0  37 00 00 01                            value 2      file 0x01000037
08E4  11 00 00 4A                            value 3      start point 0x4A000011
08E8  00 00 00 05                            value 4      0x05000000, no map
08EC  00 00 00 00                            value 9      0
08F0  00 00 00 78                            value 13     0x78000000
```

Entry 3 of the types has the type 0x4100005A and the subtype 0x4200001A. This type loads a level.

## Unknown

See [Appendix D](D-unknown.md#triggers).
