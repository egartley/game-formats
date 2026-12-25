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

"Groups" is the number of groups in all 41 archives. "Archives" is the number of archives that have the group.

| Group | Contents | Groups | Archives | Page |
|---|---|---|---|---|
| 00 | Sound | 51 | 31 | [Sound script](71-sound-script.md) |
| 05 | Nothing. Its function is empty. | 4 | 4 | |
| 07 | Placed object | 1976 | 38 | [Objects](23-objects.md) |
| 08 | Template | 2104 | 34 | [Objects](23-objects.md) |
| 09 | Zone | 381 | 20 | [Objects](23-objects.md#zones) |
| 0A | Logic object | 1093 | 28 | [Objects](23-objects.md) |
| 20 | World section | 79 | 38 | [Scene](21-scene.md#world-section-group-20) |
| 22 | Resource | 8947 | 41 | [Resources](22-resources.md) |
| 28 | Textures | 41 | 41 | [Scene](21-scene.md#data-references) |
| 35 | Collision | 38 | 38 | [Collision](60-collision.md) |
| 3A | Scene settings | 82 | 41 | [Scene](21-scene.md#scene-settings-group-3a) |
| 46 | Recorded input | 4 | 4 | [Recorded input](73-input.md) |
| 48 | Text | 31 | 31 | [Text](72-text.md) |
| 63 | Sky | 21 | 21 | [Objects](23-objects.md) |

### Operand sizes

Sizes are in bytes.

| Group | Op: size |
|---|---|
| 00 | 01: 8, 02: 8, 04: 12, 43: 12, 4B: 56, 4C: 56 |
| 05 | 06: 3 |
| 07, 08, 09, 0A, 63 | 0B: 4, 0C: 4, 0F: 2, 10: 12, 11: 6, 12: 12, 13: 1, 15: 1, 16: 28, 19: 4, 1A: 4, 1B: 6, 1C: 8, 1D: 4, 1E: 2, 1F: 1, 27: 4, 2F: 48, 31: 12, 37: 10, 38: 2, 39: 12, 40: 20, 41: 6, 45: 2, 61: 14, 65: 2, and the behavior ops |
| 20 | 10: 12, 11: 6, 12: 12, 21: 4, 24: 8, 38: 2, 42: 1 |
| 22 | 0D: 12, 24: 8, 25: 8, 26: 4, 27: 4, 3E: 12, 3F: 8, and the behavior ops |
| 28 | 29: 8 |
| 35 | 36: 8 |
| 3A | 2A: 8, 3C: 14, 3D: 36, 66: 3 |
| 46 | 47: 8 |
| 48 | 49: 56 |
| [Behavior ops](31-commands.md) | 4D: 2, 4E: 4, 4F: 8, 50: 8, 51: 8, 52: 8, 53: 6, 54: 12, 55: 12, 56: 16, 57: 20, 58: 8, 59: 4, 5A: 8, 5B: 8, 5C: 2, 5D: 8, 5E: 12, 5F: 16, 60: 8 |

An op that is not in this table has no operand and no effect. Op 62 is the only example in the files (groups 20 and 63).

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
