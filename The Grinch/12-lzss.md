# LZSS

Each member of a [BZZ archive](11-bzz.md) is one LZSS stream. The method and the count are the only header.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | method | 0x0B in all files |
| 0x01 | u24, big-endian | count | Number of tokens, minus 1 |
| 0x04 | | | Groups of tokens |

### Method

| Bits | Meaning | Value for 0x0B |
|---|---|---|
| 0 to 2 | 7 − number of length bits | 3, that is 4 length bits |
| 3 to 4 | Shift of the long lengths | 1 |

### Group

| Part | Contents |
|---|---|
| u8 | Flags for 8 tokens. Bit 0 is for the first token. |
| | 8 tokens |

### Token

| Flag | Size | Meaning |
|---|---|---|
| 1 | 1 byte | Literal: copy this byte to the output |
| 0 | u16, big-endian | Match: copy bytes from the output |

For method 0x0B, a match has these fields:

| Bits | Contents |
|---|---|
| 0 to 3 | Length code |
| 4 to 15 | Distance back from the end of the output |

## Values

Lengths for method 0x0B:

| Code | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Length | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 |

### Lengths for all methods

With `n` length bits and shift `s`:

| Step | Rule |
|---|---|
| Limit | t = (2^n − 1) / 2, rounded down. With 5 or more length bits: t = 0x13. |
| Code ≤ t | Length = code + 3 |
| Code > t | Length = ((code − t) << s) + t + 3 |

All files use method 0x0B.

## Rules

- The copy goes byte by byte. A match can use bytes that it writes itself: distance 1 repeats the last byte.
- In some streams, the last token is missing. Stop at the end of the input.

## Example

Member 1 of `LEVEL/WV/WVDT01.BZZ`:

```
0B                          method
00 77 C2                    30659 tokens
FF                          8 literals
2C 3A 3C 40 1F 00 7D 00
FF                          8 literals
14 00 10 10 00 00 18 F8
7F                          7 literals, 1 match
09 66 84 84 84 2A 00
00 13                       distance 1, code 3 = 6 bytes: 00 00 00 00 00 00
```

Output: `2C 3A 3C 40 1F 00 7D 00 14 00 10 10 00 00 18 F8 09 66 84 84 84 2A 00 00 00 00 00 00 00`
