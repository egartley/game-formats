# Conditions

This page gives the condition numbers of op 52 and op 54. See [Commands](31-commands.md) for the operands.

- `a` and `b` are the two u16 operands of op 52.
- `L[n]` and `G[n]` are [variables](34-variables.md). In the comparisons with `a` in 02, 04, 06, 08, 0A, 1B, 38 and 39, `G[n]` can be a u16.
- No file uses these numbers of op 52: 00, 0B, 0C, 0D, 0E, 15, 16, 17, 1D, 1F, 20, 25, 26, 28, 2C, 2D, 2E, 31, 32, 33, 36, 38, 39, 40, 41, 44, 47, 4D.

## Level variables

| Number | Description |
|---|---|
| 01 | `L[b] = a` |
| 1F | `L[b] = a` |
| 1A | `L[b] ≠ a` |
| 03 | `L[b] > a` |
| 05 | `L[b] ≥ a` |
| 07 | `L[b] < a` |
| 09 | `L[b] ≤ a` |
| 18 | `L[b]` has one or more of the bits `a` |
| 43 | `L[b]` has all of the bits `a` |
| 2F | `L[b] > a`, signed |
| 30 | `L[b] < a`, signed |
| 0D | `L[b] = L[a]` |
| 27 | `L[b] = L[a]` |
| 29 | `L[b] ≠ L[a]` |
| 2B | `L[b] > L[a]` |
| 2D | `L[b] < L[a]` |
| 31 | `L[b] > L[a]`, signed |
| 32 | `L[b] < L[a]`, signed |

## Saved variables

| Number | Description |
|---|---|
| 02 | `G[b] = a` |
| 20 | `G[b] = a` |
| 1B | `G[b] ≠ a` |
| 04 | `G[b] > a` |
| 06 | `G[b] ≥ a` |
| 08 | `G[b] < a` |
| 0A | `G[b] ≤ a` |
| 19 | `G[b]` has one or more of the bits `a` |
| 44 | `G[b]` has all of the bits `a` |
| 38 | `G[b] > a`, signed |
| 39 | `G[b] < a`, signed |
| 0E | `G[b] = G[a]` |
| 28 | `G[b] = G[a]` |
| 2A | `G[b] ≠ G[a]` |
| 2C | `G[b] > G[a]` |
| 2E | `G[b] < G[a]` |
| 3C | `L[a] = G[b]` |
| 3D | `L[a] ≠ G[b]` |
| 3E | `L[a] > G[b]` |
| 40 | `L[a] > G[b]` |
| 3F | `L[a] < G[b]` |
| 41 | `L[a] < G[b]`, signed |
| 45 | Saved bit `a` is set if `b` is not 0, or clear if `b` is 0. If `a` is 0xFFFF, the game tests the saved bit of the object. |

## Timer

Each object has a timer that counts ticks. In this table, `t` is `a + 256 × b`.

| Number | Description |
|---|---|
| 0F | Timer < `t` ticks |
| 10 | Timer > `t` ticks |
| 11 | Timer = `t` ticks |
| 12 | Timer < `t` seconds |
| 13 | Timer > `t` seconds |
| 14 | Timer = `t` seconds. True in one tick only. |
| 15 | Timer < `t` minutes |
| 16 | Timer > `t` minutes |
| 17 | Timer = `t` minutes |

## Object

| Number | Description |
|---|---|
| 24 | Health = `a` |
| 25 | Health > `a` |
| 26 | Health < `a` |
| 0B | The object has no child |
| 1C | The object has a child |
| 36 | The active player has a child |
| 33 | The object is in world section `a` |
| 4E | Object `b` is in world section `a` |
| 0C | The active player is in world section `a` |
| 1D | The active player is not in world section `a` |
| 42 | The wall or ledge continues on one or more of the sides `a`: 1 = left, 2 = right, 4 = up, 8 = down. See [Climb](61-movement.md#climb). |
| 47 | The step of the transition is `b − 1` |
| 48 | The type of the last hit is `a`. The type stays after the hit. For a new hit, also test flag 4000 in `status_2`. |
| 49 | The height above the ground is from `a` to `b` |
| 4B | The angle x is from `a` to `b`, signed |
| 46 | The camera is on all of the sides `b` of the object. See [Camera side](#camera-side-condition-46). |

## Sound and constants

| Number | Description |
|---|---|
| 35 | If `b` is 1: sound `a` plays. If `b` is 0: it does not play. |
| 37 | The same, for a sound of this object |
| 00 | True |
| 4A | True |
| 4D | False |
| 4C | True if `a` is odd |

### Camera side (condition 46)

| Bit of `b` | Direction from the object to the camera |
|---|---|
| 1 | 800 to FFF |
| 2 | 0 to 7FF |
| 4 | C01 to FFF |
| 8 | 1 to 400 |

The direction is relative to the angle y of the object. The game calculates it correctly only if this angle is a multiple of 400.
If `a` is not 0, `b` is also an [object reference](34-variables.md#object-references), and that object must exist.

### Not used

No file uses these numbers.

| Number | Description |
|---|---|
| 21 | The angle y of the object / 16 is between `a` and `b` |
| 34 | The y of the active player / 256 is from `a` to `b` |
| 3A | One or more of the buttons `a` are pressed |
| 3B | [Text movement](72-text.md#commands) slot `b` has one or more of the bits `a`. If `b` is 0xFFFF: one of the slots. |
| 1E, 22, 23 | Not known |

## Object conditions (op 54)

No file uses these numbers: 04, 05, 08, 09, 0B, 0C.

| Number | Description |
|---|---|
| 00 | A bit of `value` is set in `status_0` |
| 01 | A bit of `value` is set in `status_1` |
| 02 | A bit of `value` is set in `status_2` |
| 03 | A bit of `value` is set in `flags_0` |
| 04 | A bit of `value` is set in `flags_1` |
| 05 | A bit of `value` is set in `flags_2` |
| 06 | A bit of `value` is set in the flags of the [surface](60-collision.md#surface-flags) below the object |
| 07 | The id of the surface below the object is `value` |
| 08 | A bit of `value` is set in `flags_0` of the [state](24-states.md) |
| 09 | A bit of `value` is set in `flags_1` of the state |
| 0A | The object uses collision box number `value` |
| 0B | The remembered object of the object has the same id as object `value` |
| 0C | True |
| 0D | The number of the [camera path](35-camera.md#paths) is `object` |

## Unknown

See [Appendix D](D-unknown.md#behavior).
