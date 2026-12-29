# Actions

This page gives the action numbers of op 53 and op 55. See [Commands](31-commands.md) for the operands.

- `a` and `b` are the two u16 operands of op 53.
- `L[n]` and `G[n]` are [variables](34-variables.md). In 02, 0B, 16, 19 and 5D, `G[b]` can be a u16. A byte keeps only the low 8 bits.
- No file uses these numbers of op 53: 00, 01, 02.

## Variables

| Number | Description |
|---|---|
| 0A | `L[b] = a` |
| 0C | `L[b] = L[a]` |
| 12 | `L[b] = G[a]` |
| 03 | `L[b] = L[b] or a` (bits) |
| 05 | `L[b] = L[b] and a` (bits) |
| 15 | `L[b] = L[b] + a` |
| 18 | `L[b] = L[b] − a` |
| 5B | `L[b] = L[b] − L[a]` |
| 60 | `L[b] = L[b] − G[a]` |
| 07 | `L[b]` = random number from 0 to `a − 1` |
| 01 | `L[b] = −L[b]` |
| 0B | `G[b] = a` |
| 0D | `G[b] = G[a]` |
| 11 | `G[b] = L[a]` |
| 04 | `G[b] = G[b] or a` (bits) |
| 06 | `G[b] = G[b] and a` (bits) |
| 16 | `G[b] = G[b] + a` |
| 19 | `G[b] = G[b] − a` |
| 5D | `G[b] = G[b] + L[a]` |
| 02 | `G[b] = −G[b]` |
| 88 | `G[b]` = a total from the saved data, 0 to 100: the progress of the player. See [Progress](#progress-action-88). |
| 6A | Set saved bit `a`, or clear it if `b` is 0. If `a` is 0xFFFF, the game changes the saved bit of the object. |
| 6F | Clear the saved variables, but not the settings |

## Object

| Number | Description |
|---|---|
| 10 | Timer = 0 |
| 17 | Add `b + 16 × a` to the angle y of the object |
| 1A | Angle y of the active player = `16 × a` |
| 24 | Stop the animation |
| 25 | Continue the animation |
| 2C | Remove the children |
| 4C | `L[b]` = one bit for the direction from this object to object `a`. Bit number = angle / 0x200, relative to this object. |
| 4D | `L[b]` = one bit for the direction from object `a` to this object. Bit number = angle / 0x200, relative to object `a`. |
| 51 | `L[b]` = directions in which this object can push its child. See [Push directions](#push-directions-action-51). |
| 52 | Use collision box number `a`. Op 61 of the [object](23-objects.md) defines the boxes. If `b` has bit 2, the size changes at once. If not, it changes by 20 in each tick. |
| 58 | Speed factor = `a`, signed, for all objects. See [Values from variables](25-state-movement.md#values-from-variables). |
| 7F | Depth bias of object `b` = `a` |
| 87 | Number of the saved bit of object `b` = `a` |

## Player and level

| Number | Description |
|---|---|
| 4F | Change to the other player. If `a` is not 0, only if the other player has id `a`. No effect while a player has no health. |
| 68 | Store the position of players. Values of `a`: 0 = both players, 1 = active player, 2 = other player. |
| 69 | Go back to the stored position. `a` as for 68. |
| 77 | Go to [level](10-disc.md#level-numbers) `a` |
| 62 | Go to the level whose number is in G[51] |
| 7A | Race clock, see below |

## Sound

| Number | Description |
|---|---|
| 14 | Play [sound](71-sound-script.md) `a` |
| 3F | Stop sound `a` of this object |
| 3E | Play streamed animation `a`. If `a` is 0, stop it. If `a` is 1, stop the music. |
| 7E | Play [music track](10-disc.md#music) `a`. If `a` is 0 or 1, stop the music. |

## Text and menu

| Number | Description |
|---|---|
| 1E | Show text `a` as a message. If `b` is more than 0, the game removes it after a time that it calculates from the text. |
| 20 | Show text `L[b]` as a message |
| 71 | Show text `a` in this frame only |
| 72 | Show text `L[b]` in this frame only |
| 65 | Use the [font](72-text.md#fonts) of template `a` |
| 70 | Draw the text of actions 71 and 72 on a model in the scene in this frame, not on the screen |
| 1F | Remove message `a`. If `a` is 0xFFFF, remove all messages. |
| 45 | Show the save slots. `G[a]` is the selected slot, 1 to 6. |
| 49 | If the selected slot `G[a]` is empty, go to the next slot that is not empty, in the direction of the pressed button |

## Camera, screen and effects

| Number | Description |
|---|---|
| 29 | Shake the camera with strength `a` for `b` frames |
| 36 | Permit the look-around view of the player |
| 37 | Do not permit this view |
| 48 | Do not permit this view in this frame |
| 56 | Start this view |
| 57 | End this view |
| 40 | Do not permit the player to turn the camera with L2 and R2 |
| 41 | Permit it again. No file uses it. |
| 7C | This object becomes the partner of the camera. If `a` is 0, the camera has no partner. |
| 32 | Set one component of the fade color to `a`. Values of `b`: 0 = red, 1 = green, 2 = blue. The color is black again after a fade. |
| 33 | Fade. Values of `a`: 0 = in, 1 = out. |
| 34 | Flash |
| 6E | Snowfall, see below |
| 76 | [Particle emitter](45-particles.md) of this object: set setting `a` to value `b` |
| 27 | Weak vibration of the controller for `a` ticks. The game does not read `b`. |
| 28 | Vibration of the controller for `a` ticks with strength `b` |

## Other

| Number | Description |
|---|---|
| 2A | Nothing |
| 2B | Nothing |
| 00 | Nothing |
| 4B | Start text movement `a` in slot `b`. [Text](72-text.md#commands) command 0E uses the slot. |

The numbers 08, 09, 0E, 0F, 13, 1B, 1C, 1D, 21, 22, 23, 26, 2D, 2E, 2F, 30, 31, 35, 38, 39, 3A, 3B, 3C, 3D, 42, 43, 44, 46, 47, 4A, 4E, 50, 53, 54, 55, 59, 5A, 5C, 5E, 5F, 61, 63, 64, 66, 67, 6B, 6C, 6D, 73, 74, 75, 78, 79, 7B, 7D, 80, 81, 82, 83, 84, 85, 86, 89, 8A are not documented. No file uses them.

## Values

### Race clock (action 7A)

The low byte of `a` is the clock number, 0 to 4. FF = all clocks.

| Bit of `a` | Meaning |
|---|---|
| 0100 | Start |
| 0200 | Stop |
| 0400 | Reset |
| 0800 | `L[b]` = tenths of a second |
| 1000 | `L[b]` = seconds |
| 2000 | `L[b]` = minutes |

### Snowfall (action 6E)

The game uses only the lowest bit that is set in `a`.

| Bit of `a` | Meaning | Bit of `a` | Meaning |
|---|---|---|---|
| 1 | Full | 20 | Amount = `b` |
| 2 | Off | 40 | Change slowly to amount `b` |
| 4 | Start | 80 | Wind x = `b` |
| 8 | Decrease to zero | 100 | Wind z = `b` |
| 10 | Maximum = `b` | 200 | Wind y = `b` |

### Push directions (action 51)

Op 1D of an object that can be [pushed](25-state-movement.md#contact-with-other-objects) gives its directions:

| Bit of op 1D | Meaning |
|---|---|
| 10 | It moves along the x axis |
| 20 | It moves along the z axis |
| 1, 2 | To the left, to the right |
| 4, 8 | Away from the player, to the player |

The bits 1 to 8 are relative to the object that pushes. The action copies these bits to `L[b]`, but only for the axes that bits 10 and 20
permit. The other bits of `L[b]` become 0.

### Progress (action 88)

The game adds these values. The maximum is 100.

| Part | Value |
|---|---|
| G[152] to G[155], the [missions](34-variables.md#missions) of each area | 2 × each |
| G[103], bits 2 and 8 | 1 for each bit |
| G[103], bit 80 | 4 |
| G[2], the number of gifts | `G[2] / 100` |
| Saved bits 58 to 62, the [sleigh parts](72-text.md#characters) | 4 for each bit |

## Object actions (op 55)

For numbers 1C to 1E, `object` is a surface id, or 80000000 for all surfaces.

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
| 14 | Set the progress on the [path](25-state-movement.md#path) to `value`. The files use 0x10: with state flag 80000, the object looks for the nearest path point again. |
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
