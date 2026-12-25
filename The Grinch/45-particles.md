# Particles

Particles have no data of their own. [Behavior lists](30-behavior.md) set an emitter, then emit particles from it.

| Step | Command |
|---|---|
| Select an emitter for the object | [Action 76](33-actions.md), setting 7 |
| Change the emitter | Action 76, other settings |
| Emit | [Op 56](31-commands.md#with-flag-80000000), flags 80200000 |

There are 10 emitters. All objects share them.

## Values

### Operands of action 76

| Operand | Meaning |
|---|---|
| a, bits 0 to 7 | Setting |
| a, bits 8 to 11 | Parts of the setting that change |
| b | New value |

### Parts

| Bit of a | Vector (x, y, z) | Color | Value over time |
|---|---|---|---|
| 0100 | x | Red | Start |
| 0200 | y | Green | Middle |
| 0400 | z | Blue | End |
| 0800 | | | Time of the middle |

### Settings

| Setting | Parts | Description | Default |
|---|---|---|---|
| 01 | Color | Color at the start of a line | |
| 02 | Color | Color at the end of a line | |
| 03 | | Life of a particle in frames | 40 |
| 04 | | Particles in one emission | 10 |
| 05 | | Speed | 600 |
| 06 | | Angle of the cone of directions. 4096 = full turn. | 500 |
| 07 | | Use emitter b | |
| 08 | | Frames in which the particles start | 10 |
| 09 | | Position: 0 = reference node of the object, other = object | |
| 0A | | Emitter flags | 40 |
| 0B | | Id of the object whose sprite is used | |
| 0C | | Drag for each frame, in 1/4096 | 100 |
| 0D | Time | Angle | 0 |
| 0E | Time | Size | 100 |
| 0F | Time | Brightness | 0x830 |
| 10 | Vector | Acceleration | 0 |
| 11 | | Range of the random size | |
| 13 | | Unknown | 100 |
| 14 | Vector | Offset from the position | 0 |
| 15 | | Depth bias | 0 |
| 16 | | First picture of the sprite | |
| 17 | | Emitter that makes a new particle where a particle hits the ground | |

### Emitter flags

| Flag | Description |
|---|---|
| 1 | The particles move with the position |
| 2 | The particles turn with the position |
| 40 | Lines, not sprites |
| 80 | Random size |
| 100 | Start at the current position |
| 200 | Add the speed of the object |
| 4000 | Flat on the ground |

## Unknown

See [Appendix D](D-unknown.md#graphics).
