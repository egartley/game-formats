# Level script

The level script is member 1 of an archive. It is a sequence of byte codes. The loader reads it once, from start to end.

| Subpage | Subject |
|---|---|
| [Scene](21-scene.md) | Scene settings and world sections |
| [Resources](22-resources.md) | Models, animations and sprites that objects use |
| [Objects](23-objects.md) | Objects, templates, zones |
| [States](24-states.md) | States and transitions of objects |

## Layout

| Byte | Meaning |
|---|---|
| 2C | Start of a group. The next byte is the group number, then the ops follow. |
| 2D | End of the group |
| 4A | Load the speech member of the current language |
| 2B | Load member 4 |
| 2E | End of the script |

- An op is one byte, then an operand of fixed size.
- Operands are not aligned.
- A group can contain the same op many times. The order of the ops is important.

## Values

### Groups

| Group | Contents | Page |
|---|---|---|
| 00 | Sound | [Sound script](71-sound-script.md) |
| 05 | Nothing. Its function is empty. | |
| 07 | Placed object | [Objects](23-objects.md) |
| 08 | Template | [Objects](23-objects.md) |
| 09 | Zone | [Objects](23-objects.md#zones) |
| 0A | Logic object | [Objects](23-objects.md) |
| 20 | World section | [Scene](21-scene.md#world-section-group-20) |
| 22 | Resource | [Resources](22-resources.md) |
| 28 | Textures | [Scene](21-scene.md#data-references) |
| 35 | Collision | [Collision](60-collision.md) |
| 3A | Scene settings | [Scene](21-scene.md#scene-settings-group-3a) |
| 46 | Recorded input | [Recorded input](73-input.md) |
| 48 | Text | [Text](72-text.md) |
| 63 | Sky | [Objects](23-objects.md) |

### Operand sizes

The size of an operand depends on the group and the op. The object groups are 07, 08, 09, 0A and 63.
An op that is not in this table has no operand and no effect. In the files, this is only op 62, in the groups 20 and 63.

| Group | Op | Size in bytes |
|---|---|---|
| 00 | 01 | 8 |
| 00 | 02 | 8 |
| 00 | 04 | 12 |
| 00 | 43 | 12 |
| 00 | 4B | 56 |
| 00 | 4C | 56 |
| 05 | 06 | 3 |
| Object groups | 0B | 4 |
| Object groups | 0C | 4 |
| Object groups | 0F | 2 |
| Object groups | 10 | 12 |
| Object groups | 11 | 6 |
| Object groups | 12 | 12 |
| Object groups | 13 | 1 |
| Object groups | 15 | 1 |
| Object groups | 16 | 28 |
| Object groups | 19 | 4 |
| Object groups | 1A | 4 |
| Object groups | 1B | 6 |
| Object groups | 1C | 8 |
| Object groups | 1D | 4 |
| Object groups | 1E | 2 |
| Object groups | 1F | 1 |
| Object groups | 27 | 4 |
| Object groups | 2F | 48 |
| Object groups | 31 | 12 |
| Object groups | 37 | 10 |
| Object groups | 38 | 2 |
| Object groups | 39 | 12 |
| Object groups | 40 | 20 |
| Object groups | 41 | 6 |
| Object groups | 45 | 2 |
| Object groups | 61 | 14 |
| Object groups | 65 | 2 |
| 20 | 10 | 12 |
| 20 | 11 | 6 |
| 20 | 12 | 12 |
| 20 | 21 | 4 |
| 20 | 24 | 8 |
| 20 | 38 | 2 |
| 20 | 42 | 1 |
| 22 | 0D | 12 |
| 22 | 24 | 8 |
| 22 | 25 | 8 |
| 22 | 26 | 4 |
| 22 | 27 | 4 |
| 22 | 3E | 12 |
| 22 | 3F | 8 |
| 28 | 29 | 8 |
| 35 | 36 | 8 |
| 3A | 2A | 8 |
| 3A | 3C | 14 |
| 3A | 3D | 36 |
| 3A | 66 | 3 |
| 46 | 47 | 8 |
| 48 | 49 | 56 |
| Object groups and 22 | 4D | 2 |
| Object groups and 22 | 4E | 4 |
| Object groups and 22 | 4F | 8 |
| Object groups and 22 | 50 | 8 |
| Object groups and 22 | 51 | 8 |
| Object groups and 22 | 52 | 8 |
| Object groups and 22 | 53 | 6 |
| Object groups and 22 | 54 | 12 |
| Object groups and 22 | 55 | 12 |
| Object groups and 22 | 56 | 16 |
| Object groups and 22 | 57 | 20 |
| Object groups and 22 | 58 | 8 |
| Object groups and 22 | 59 | 4 |
| Object groups and 22 | 5A | 8 |
| Object groups and 22 | 5B | 8 |
| Object groups and 22 | 5C | 2 |
| Object groups and 22 | 5D | 8 |
| Object groups and 22 | 5E | 12 |
| Object groups and 22 | 5F | 16 |
| Object groups and 22 | 60 | 8 |

[Commands](31-commands.md) describes the ops 4D to 60.

## Rules

- Member 3 is available from the start of the script. `4A` and `2B` make the next members available.
- `2B` is before all resources. `4A`, if it exists, is before `2B`, and a sound group follows it.
- An offset in the script is relative to the start of its member, after decompression.

| Data | Member |
|---|---|
| Textures, text, effect samples | 3 |
| Speech | Speech member |
| All other data | 4 |

## Example

Start of the level script of `WVDT01`:

```
00  2C 3A                                      group 3A, scene settings
02  3C 40 1F 00 7D 00 14 00 10 10 00 00 18 F8 09   op 3C
11  66 84 84 84                                op 66
15  2A 00 00 00 00 00 00 00 80                 op 2A
1E  3D 77 01 3F 02 ...                         op 3D
43  2D                                         end of the group
44  2C 00                                      group 00, sound
```
