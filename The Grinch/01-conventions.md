# Conventions

## Numbers

| Notation | Meaning |
|---|---|
| u8, u16, u32 | Unsigned integer of 8, 16 or 32 bits |
| s8, s16, s32 | Signed integer, two's complement |
| u16[4] | Array of four u16 |
| 0x1C | Hexadecimal |
| word | 4 bytes |

- All values are little-endian, unless a page says otherwise.
- Offsets start at the beginning of the structure, unless a page says otherwise.
- Script groups, script ops, member types and flags are hexadecimal, with or without `0x`.

## Scales

| Quantity | Value | Meaning |
|---|---|---|
| Angle | 0x1000 | One full turn |
| Scale | 0x1000 | 1.0 |
| Normal | 0x4000 | 1.0 |
| Friction | 0x1000 | 1.0, the normal friction |
| Color on a texture | 0x80 | No change |
| Tick | 1 | 1/30 second |

## Axes

The axes are right-handed. **Y points down**, so the top of a box has the smallest y.

## Evidence

A statement without a tag is confirmed in the game code or by a check of all files. The tag **(guess)** marks a statement that is probable, but not confirmed.
[Appendix C](C-evidence.md) gives the code addresses and the data checks.

## Unknown fields

An unknown field has the name `unknown_<offset>`. [Appendix D](D-unknown.md) lists these fields.
