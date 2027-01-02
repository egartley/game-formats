# Conventions

These rules apply to all pages.

## Numbers

- Numbers with `0x` are hexadecimal. Other numbers are decimal, except flags in flag tables, which are hexadecimal without `0x`.
- All values are little-endian.
- `u8`, `u16` and `u32` are unsigned integers. `s8`, `s16` and `s32` are signed integers.
- `Type[n]` is an array with `n` elements.

## Offsets

- An offset in a structure table counts from the start of the structure.
- A **relative offset** is a value that counts from the position of the field that contains it:
  `target = position of the field + value`.
- An address, such as 0x003433D8, is a position in the memory of the console.

## Axes

- The axes are left-handed: x points to the right, y points up, and z points away from the viewer.
- For a program with right-handed axes, change the sign of z, and reverse the order of the corners of each triangle.

## Magic values

A magic value is shown as the characters in file order. `MOEG` in a file is the u32 0x47454F4D, which is "GEOM" from the highest byte to the lowest.

## Tags

- A statement without a tag is confirmed by the code of the game or by a check of all files.
- **(guess)** marks a statement that is probable but not confirmed.
- A field with the name `unknown_<offset>` has no known purpose. [Appendix D](D-unknown.md) has the open questions.
- "Not used" means that the game does not read the value. "0 in all files" describes only the data.
