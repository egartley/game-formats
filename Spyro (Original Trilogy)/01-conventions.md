# Conventions

These rules are true for all pages.

- **Games:** A statement without a game name is true for all three games.
- **Numbers:** Hexadecimal numbers have the prefix `0x`. All other numbers are decimal.
- **Byte order:** Little-endian. The header of a [picture](13-picture.md) is the only known exception.
- **Integer types:** `u8`, `u16`, `u32` are unsigned. `s8`, `s16`, `s32` are signed.
- **Offsets:** From the start of the structure or file that the page describes, unless the page states a different base.
- **Bits:** Bit 0 is the least significant bit.
- **Unknown fields:** `unknown_14` is the unknown field at offset 0x14. [Appendix D](D-unknown.md) lists them.
- **(guess):** The statement is probable, but not confirmed. All other statements are confirmed by the game code or by a check of all files.
- **Entry numbers:** WAD entries are numbered from 1.
- **Axes:** x and y are horizontal, z is up. The axes are right-handed.
- **Ground units:** One ground unit = 16 position units of the camera and the objects.
- **Flags:** Numbers in the column `Flag` are hexadecimal without `0x`.
- **Colors:** A 16-bit color has red in bits 0 to 4, green in bits 5 to 9, blue in bits 10 to 14.

## Executable

The three executables have the standard `PS-X EXE` header of 0x800 bytes and the load address 0x80010000.
File offset = address − 0x80010000 + 0x800.
