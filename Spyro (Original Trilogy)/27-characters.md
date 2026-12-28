# Characters

The characters are the baby dragons that come out of the eggs in S3. A level has at most 6. The names are in the
[level data](21-level-data.md#characters-s3), the rest is in subfiles 12 to 17 of the [level](20-level.md).

## Layout

### Subfile

Subfile `12 + i` belongs to the character `i`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x0000 | u16[96][64] | image | Textures, 4 bits for each texel, and their palettes. The game copies it to the VRAM at x = 896, y = 256. |
| 0x3000 | AnimatedModel | model | [Animated model](51-animated-models.md) with 2 animations, class 500 |

## Rules

- `i` is the number of the egg in the level. It is the first field of the [moby data](55-mobys.md#moby-data) of the egg.
- The game loads the subfile when Spyro opens the egg: first `image`, then `model` at the same place in memory.
- All textures of the model are inside `image`.

## Example

Subfile 12 of entry 98: record 0 has the name "Coltrane" and `kind` 0. The subfile has 0x9800 bytes.
