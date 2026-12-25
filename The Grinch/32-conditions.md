# Conditions

This page gives the condition numbers of op 52 and op 54. See [Commands](31-commands.md) for the operands.

- `a` and `b` are the two u16 operands of op 52.
- L[n] and G[n] are [variables](34-variables.md).
- Count is the number of uses in the files.

## Level variables

| Number | Description | Count |
|---|---|---|
| 01 | L[b] = a | 6792 |
| 1F | L[b] = a | 0 |
| 1A | L[b] ≠ a | 876 |
| 03 | L[b] > a | 166 |
| 05 | L[b] ≥ a | 106 |
| 07 | L[b] < a | 337 |
| 09 | L[b] ≤ a | 23 |
| 18 | L[b] has one or more of the bits a | 1256 |
| 43 | L[b] has all of the bits a | 2 |
| 2F | L[b] > a, signed | 51 |
| 30 | L[b] < a, signed | 34 |
| 0D | L[b] = L[a] | 0 |
| 27 | L[b] = L[a] | 48 |
| 29 | L[b] ≠ L[a] | 1 |
| 2B | L[b] > L[a] | 6 |
| 2D | L[b] < L[a] | 0 |
| 31 | L[b] > L[a], signed | 0 |
| 32 | L[b] < L[a], signed | 0 |

## Saved variables

| Number | Description | Count |
|---|---|---|
| 02 | G[b] = a | 2700 |
| 20 | G[b] = a | 0 |
| 1B | G[b] ≠ a | 411 |
| 04 | G[b] > a | 72 |
| 06 | G[b] ≥ a | 184 |
| 08 | G[b] < a | 192 |
| 0A | G[b] ≤ a | 11 |
| 19 | G[b] has one or more of the bits a | 2192 |
| 44 | G[b] has all of the bits a | 0 |
| 38 | G[b] > a, signed | 0 |
| 39 | G[b] < a, signed | 0 |
| 0E | G[b] = G[a] | 0 |
| 28 | G[b] = G[a] | 0 |
| 2A | G[b] ≠ G[a] | 17 |
| 2C | G[b] > G[a] | 0 |
| 2E | G[b] < G[a] | 0 |
| 3C | L[a] = G[b] | 54 |
| 3D | L[a] ≠ G[b] | 195 |
| 3E | L[a] > G[b] | 5 |
| 40 | L[a] > G[b] | 0 |
| 3F | L[a] < G[b] | 4 |
| 41 | L[a] < G[b], signed | 0 |
| 45 | Saved bit a = b. a = 0xFFFF: the saved bit of the object. | 770 |

## Timer

Each object has a timer that counts ticks. In this table, t = a + 256 × b.

| Number | Description | Count |
|---|---|---|
| 0F | Timer < t ticks | 113 |
| 10 | Timer > t ticks | 1066 |
| 11 | Timer = t ticks | 172 |
| 12 | Timer < t seconds | 2 |
| 13 | Timer > t seconds | 139 |
| 14 | The timer is at a full second, but not at second t | 25 |
| 15 | Timer < t minutes | 0 |
| 16 | Timer > t minutes | 0 |
| 17 | Timer = t minutes | 0 |

## Object

| Number | Description | Count |
|---|---|---|
| 24 | Health = a | 100 |
| 25 | Health > a | 0 |
| 26 | Health < a | 0 |
| 0B | The object has no child | 0 |
| 1C | The object has a child | 2 |
| 36 | The player has a child | 0 |
| 33 | The object is in world section a | 0 |
| 4E | Object b is in world section a | 4 |
| 0C | The player is in world section a | 0 |
| 1D | The player is not in world section a | 0 |
| 42 | Bits of the open sides while the object hangs or climbs (guess): one or more of the bits a | 310 |
| 47 | The step of the transition is b − 1 | 0 |
| 48 | The type of the last hit is a, and `status_2` has flag 4000 | 39 |
| 49 | The height above the ground is between a and b | 9 |
| 4B | The angle x is between a and b, signed | 2 |
| 46 | The camera is on side b of the object. Bits: 1 = angle 800 to FFF, 2 = 0 to 7FF, 4 = C01 to 1000, 8 = 1 to 400. | 3 |

## Sound and constants

| Number | Description | Count |
|---|---|---|
| 35 | b = 1: sound a plays. b = 0: it does not play. | 119 |
| 37 | The same, for a sound of this object | 124 |
| 00 | True | 0 |
| 4A | True | 108 |
| 4D | False | 0 |
| 4C | True if a is odd | 2 |

The numbers 1E, 21, 22, 23, 34, 3A, 3B are unknown. No file uses them.

## Object conditions (op 54)

| Number | Description | Count |
|---|---|---|
| 00 | A bit of `value` is set in `status_0` | 123 |
| 01 | A bit of `value` is set in `status_1` | 308 |
| 02 | A bit of `value` is set in `status_2` | 8 |
| 03 | A bit of `value` is set in `flags_0` | 14 |
| 04 | A bit of `value` is set in `flags_1` | 0 |
| 05 | A bit of `value` is set in `flags_2` | 0 |
| 06 | A bit of `value` is set in the flags of the [surface](60-collision.md#surface-flags) below the object | 168 |
| 07 | The id of the surface below the object is `value` | 110 |
| 08 | No bit of `value` is set in `flags_0` of the [state](24-states.md) | 0 |
| 09 | No bit of `value` is set in `flags_1` of the state | 0 |
| 0A | The object uses collision box number `value` | 42 |
| 0B | The object remembers object `value` | 0 |
| 0C | True | 0 |
| 0D | The number of the [camera path](35-camera.md#paths) is `object` | 10 |

## Unknown

See [Appendix D](D-unknown.md#behavior).
