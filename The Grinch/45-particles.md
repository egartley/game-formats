# Particles

Particles have no data of their own. [Behavior lists](30-behavior.md) set an emitter, then emit particles from it.

| Step | Command |
|---|---|
| Select an emitter for the object | [Action 76](33-actions.md), setting 7 |
| Change the emitter | Action 76, other settings |
| Emit | [Op 56](31-commands.md#with-flag-80000000), flags 80200000 |

There are 10 emitters. All objects share them. An object that did not select an emitter uses emitter 0.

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
| 0800 | | | Time of the middle in frames |

### Settings

| Setting | Parts | Description | Default |
|---|---|---|---|
| 01 | Color | Color of the front end of a line | (100, 100, 255) |
| 02 | Color | Color of the back end of a line | (0, 0, 50) |
| 03 | | Life of a particle in frames | 40 |
| 04 | | Particles in one emission | 10 |
| 05 | | Speed in 1/32 unit for each frame | 600 |
| 06 | | Angle of the cone of directions. A full turn is 4096. | 500 |
| 07 | | Select emitter `b` for this object | |
| 08 | | Frames in which the particles start | 10 |
| 09 | | Position: 0 = reference node of the object, other = object | |
| 0A | | [Emitter flags](#emitter-flags) | 40 |
| 0B | | Id of the object whose sprite is used. If there is no such object, the emitter makes lines. | |
| 0C | | Drag for each frame, in 1/4096 | 100 |
| 0D | Time | Angle | 0 |
| 0E | Time | Size of the sprite | 100 |
| 0F | Time | Brightness | 0x830 |
| 10 | Vector | Acceleration | 0 |
| 11 | | Range of the random size | 0 |
| 13 | | The game does not read it | 100 |
| 14 | Vector | Offset from the position | 0 |
| 15 | | Depth bias | 0 |
| 16 | | Picture of the sprite, counted from 0. No file uses it. | 0 |
| 17 | | Emitter that makes a new particle where a particle reaches the ground. The ground is the height below the object. | None |

### Emitter flags

| Flag | Description |
|---|---|
| 1 | The particles move with the position |
| 2 | The particles turn with the position |
| 10 | Always the first picture of the sprite. No file uses it. |
| 40 | Lines, not sprites |
| 80 | Random size |
| 100 | Start at the current position |
| 200 | Add the speed of the object |
| 400 | The particles hit objects with flag 4000 in [`flags_2`](23-objects.md#object-flags). The hit sets 4000 in `status_2`, and the type of the hit is the number of the emitter. |
| 800 | The particles start at equal intervals, not at random times. No file uses it. |
| 1000 | With flag 1 or 2: a fixed matrix replaces the matrix of the position. No file uses it. |
| 2000 | The particles stay in the space of the position. No file uses it. |
| 4000 | Flat on the ground |

The files also set the flags 4, 8 and 20. The game does not read them.

## Rules

- All emitters together have a maximum of 120 particles. If all are in use, the game takes the oldest particle of the first emitter that has one.
- The setting 0F of a sprite is its brightness × 16. The game limits the brightness to 0 or more.
- The game does not draw a particle that is very near the camera.

