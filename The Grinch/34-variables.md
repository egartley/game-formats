# Variables

[Behavior lists](30-behavior.md) use two sets of variables, saved bits, and object references.

## Sets

| Name | Size | Lifetime |
|---|---|---|
| L[n] | 512 bytes | The game clears them when it loads a level |
| G[n] | Bytes. For even n below 49: u16. | Saved data |
| Saved bit n | 1512 bits, in the bytes G[412] to G[600] | Saved data |

- Saved bit n is bit `n mod 8` of G[412 + n / 8].
- A u16 in G[n] uses the bytes n and n + 1. Bit operations and copies between variables use only one byte.

## Known variables

| Variable | Contents |
|---|---|
| L[55] | Bit 1: ignore the controller for the players |
| L[510], L[511] | Private bytes of each object. The game exchanges them while the lists of the object run. |
| G[51] | Level number for action 62 |
| G[59] | [Language setting](11-bzz.md#member-types) |
| G[61] | Button configuration, 0 to 3 |
| G[65] | Bit 1: vibration is on |
| G[79] | Entrance at which the player arrives in a level. Logic objects test it and move the player. |

## Object references

An object reference is a u32. The low 16 bits are the id. The flags change how the game finds the object.

| Id | Object |
|---|---|
| 0, 1, 0E, 0F | Player |
| 2, 8 | Player 1 |
| 3, 9 | Player 2 |
| 4 | Nearest player |
| 5 | Farthest player |
| 0A | Active player |
| 0B | Last object that touched this object |
| 0C | This object |
| 0D | Remembered object |
| Other | First object with this id |

| Flag | Meaning |
|---|---|
| 00008000 | The nearest object with the id |
| 20000000 | All objects with the id |
| 40000000 | A child with the id. Id 0 = any child. |
| 80000000 | The parent, if it has the id. Id 0 = the parent with any id. |
