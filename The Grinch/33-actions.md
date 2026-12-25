# Actions

This page gives the action numbers of op 53 and op 55. See [Commands](31-commands.md) for the operands.

- `a` and `b` are the two u16 operands of op 53.
- L[n] and G[n] are [variables](34-variables.md).
- No file uses these numbers of op 53: 01, 02, 00.

## Variables

| Number | Description |
|---|---|
| 0A | L[b] = a |
| 0C | L[b] = L[a] |
| 12 | L[b] = G[a] |
| 03 | L[b] = L[b] or a (bits) |
| 05 | L[b] = L[b] and a (bits) |
| 15 | L[b] = L[b] + a |
| 18 | L[b] = L[b] − a |
| 5B | L[b] = L[b] − L[a] |
| 60 | L[b] = L[b] − G[a] |
| 07 | L[b] = random number from 0 to a − 1 |
| 01 | L[b] = −L[b] |
| 0B | G[b] = a |
| 0D | G[b] = G[a] |
| 11 | G[b] = L[a] |
| 04 | G[b] = G[b] or a (bits) |
| 06 | G[b] = G[b] and a (bits) |
| 16 | G[b] = G[b] + a, signed |
| 19 | G[b] = G[b] − a, signed |
| 5D | G[b] = G[b] + L[a] |
| 02 | G[b] = −G[b] |
| 88 | G[b] = a total calculated from the saved data. Probably the progress of the player (guess). |
| 6A | Saved bit a = b. a = 0xFFFF: the saved bit of the object. |
| 6F | Clear the saved variables, but not the settings |

## Object

| Number | Description |
|---|---|
| 10 | Timer = 0 |
| 17 | Add b + 16 × a to the angle y of the object |
| 1A | Angle y of the player = 16 × a |
| 24 | Stop the animation |
| 25 | Continue the animation |
| 2C | Remove the children |
| 4C | L[b] = one bit for the direction from this object to object a. Bit number = angle / 0x200, relative to this object. |
| 4D | L[b] = one bit for the direction from object a to this object. Bit number = angle / 0x200, relative to object a. |
| 51 | L[b] = bits of a child that is a socket (guess) |
| 52 | Use collision box number a. Op 61 of the [object](23-objects.md) defines the boxes. |
| 58 | Speed factor = a |
| 7F | Depth bias of object b = a |
| 87 | Number of the saved bit of object b = a |

## Player and level

| Number | Description |
|---|---|
| 4F | Change to the other player. a ≠ 0: only if the other player has id a. |
| 68 | Store the player position. a = 0: both players, 1: active player, 2: other player. |
| 69 | Go back to the stored position. a as for 68. |
| 77 | Go to [level](10-disc.md#level-numbers) a |
| 62 | Go to the level whose number is in G[51] |
| 7A | Race clock, see below |

## Sound

| Number | Description |
|---|---|
| 14 | Play [sound](71-sound-script.md) a |
| 3F | Stop sound a of this object |
| 3E | a = 0: stop the streamed animation. a = 1: stop the music. Other: play streamed animation a. |
| 7E | Play [music track](10-disc.md#music) a. 0 or 1: stop the music. |

## Text and menu

| Number | Description |
|---|---|
| 1E | Show text a as a message |
| 20 | Show text L[b] as a message |
| 71 | Show text a in this frame only |
| 72 | Show text L[b] in this frame only |
| 1F | Remove message a. 0xFFFF: all messages. |
| 45 | Show the save slots. G[a] = selected slot (guess). |
| 49 | Go to the next save slot that is not empty. G[a] = selected slot (guess). |

## Camera, screen and effects

| Number | Description |
|---|---|
| 29 | Shake the camera. a = strength, b = frames. |
| 36 | Permit the look-around view of the player |
| 37 | Do not permit this view |
| 48 | Do not permit this view in this frame |
| 56 | Start this view |
| 57 | End this view |
| 40 | Do not permit the player to turn the camera with L2 and R2 |
| 7C | a ≠ 0: this object becomes the partner of the camera. a = 0: no partner. |
| 32 | Fade color. b = 0: red, 1: green, 2: blue. a = value. Black again after a fade. |
| 33 | a = 0: fade in. a = 1: fade out. |
| 34 | Flash |
| 6E | Snowfall, see below |
| 76 | [Particle emitter](45-particles.md) of this object. a = setting, b = value. |
| 65 | Sprite of the trail effect = sprite of template a (guess) |
| 70 | Draw the trail effect in this frame (guess) |
| 27 | Weak vibration of the controller. a = time. |
| 28 | Vibration of the controller. a = strength, b = time (guess). |

## No effect or unknown

| Number | Description |
|---|---|
| 2A | Nothing |
| 2B | Nothing |
| 00 | Nothing |
| 4B | Start text movement a in slot b. [Text](72-text.md#commands) command 0E uses the slot. |

The numbers 08, 09, 0E, 0F, 13, 1B, 1C, 1D, 21, 22, 23, 26, 2D, 2E, 2F, 30, 31, 35, 38, 39, 3A, 3B, 3C, 3D, 41, 42, 43, 44, 46, 47, 4A, 4E, 50, 53, 54, 55, 59, 5A, 5C, 5E, 5F, 61, 63, 64, 66, 67, 6B, 6C, 6D, 73, 74, 75, 78, 79, 7B, 7D, 80, 81, 82, 83, 84, 85, 86, 89, 8A are not documented. No file uses them.

## Values

### Race clock (action 7A)

The low byte of `a` is the clock number, 0 to 4. FF = all clocks.

| Bit of a | Meaning |
|---|---|
| 0100 | Start |
| 0200 | Stop |
| 0400 | Reset |
| 0800 | L[b] = tenths of a second |
| 1000 | L[b] = seconds |
| 2000 | L[b] = minutes |

### Snowfall (action 6E)

The game uses only the lowest bit that is set in `a`.

| Bit of a | Meaning | Bit of a | Meaning |
|---|---|---|---|
| 1 | Full | 20 | Amount = b |
| 2 | Off | 40 | Change slowly to amount b |
| 4 | Start | 80 | Wind x = b |
| 8 | Decrease to zero | 100 | Wind z = b |
| 10 | Maximum = b | 200 | Wind y = b |

## Object actions (op 55)

For numbers 1C to 1E, `object` is a surface id. 80000000 = all surfaces.

No file uses these numbers: 00, 02, 07, 0A, 0E, 0F, 10, 13, 17, 1A, 1E.

| Number | Description |
|---|---|
| 00 | Set the bits `value` in `status_0` |
| 01 | Set the bits `value` in `status_1` |
| 02 | Set the bits `value` in `status_2` |
| 03 | Clear the bits `value` in `status_0` |
| 04 | Clear the bits `value` in `status_1` |
| 05 | Clear the bits `value` in `status_2` |
| 06 | Set the bits `value` in `flags_0` |
| 07 | Set the bits `value` in `flags_1` |
| 08 | Set the bits `value` in `flags_2` |
| 09 | Clear the bits `value` in `flags_0` |
| 0A | Clear the bits `value` in `flags_1` |
| 0B | Clear the bits `value` in `flags_2` |
| 0C | [Hover](25-state-movement.md#hover) height = `value` |
| 0D | Angle y = `value` |
| 0E | Speed x = `value` |
| 0F | Speed y = `value` |
| 10 | Speed z = `value` |
| 11 | Shadow = `value` |
| 12 | Id = `value` |
| 13 | `surface_friction` = `value` |
| 14 | Set a value of the trail effect |
| 15 | `friction` = `value` |
| 17 | `range` = `value` |
| 18 | Set the bits `value` in `event_masks[2]` |
| 19 | Clear the bits `value` in `event_masks[2]` |
| 1A | Nothing |
| 1C | Set the flags `value` of [surfaces](60-collision.md#surface-flags) |
| 1D | Clear the flags `value` of surfaces |
| 1E | Friction of surfaces = `value` |

The numbers 16, 1B are not documented. No file uses them.

## Unknown

See [Appendix D](D-unknown.md#behavior).
