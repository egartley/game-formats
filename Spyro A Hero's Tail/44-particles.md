# Particles

A particle system creates many small pictures or entities that move, change and disappear, such as fire, smoke, water and sparks.
It is the data of a record in the table of particles of an [EDB](12-edb.md). The curves of a particle have the same form for all properties.

- **Who uses it:** the particle commands of [scripts](31-script-commands.md#entity-script-particle-and-map-types-3-4-6-and-8), and the code of objects.
- **Emitter:** the object that the system is attached to. It gives the position and the rotation of the system.
- **Step:** the game calculates particles in steps of 1/60 second. Values "for each step" are for this time.
- **Time of a particle:** it counts from 0.0 to 100.0, in percent of its life.

## Layout

### ParticleSystem (256 + 16 × keys + 4 × textures + 4 × entities bytes, rounded up to a multiple of 16)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | class | 700 |
| 0x04 | u32 | content | 1 for pictures, 3 for entities. The game only tests that it is not 0. |
| 0x08 | u32 | emitter_entity | Hashcode of an entity. The particles start at its vertices. 0 if there is none. |
| 0x0C | u32 | kind | 0 for a normal system. 1, 3 and 5 are other methods, see Other kinds. |
| 0x10 | f32[4] | box_min | Box for the test if the system is visible. Only with flag 4000, otherwise 0. |
| 0x20 | f32[4] | box_max | |
| 0x30 | u32 | flags | See Flags |
| 0x34 | f32 | warm_up | Number of steps that the game calculates before it shows the system. 0 in all files. |
| 0x38 | u32 | unknown_38 | 0, except in two test files |
| 0x3C | f32 | step | Time of one step in seconds: 1/60, except in two systems with 1/30 |
| 0x40 | f32 | depth | Position in the order of drawing. See Order of drawing. |
| 0x44 | u8 | layer | 0 in all files. See Order of drawing. |
| 0x46 | u16 | entity_flags | Bit 0: an entity turns into the direction of its movement. 0 in all files. |
| 0x48 | f32[3] | center | Center of the box in which particles start, relative to the emitter |
| 0x54 | f32[3] | half_size | Half the size of this box |
| 0x60 | f32[3] | start_size | Not used: the first keys of the curves 3 to 5 replace it |
| 0x6C | f32[3] | size_random | Largest random change of the size, in x, y and z |
| 0x78 | f32[3] | acceleration | The game adds it to the velocity in each step. The velocity is in units for each step. |
| 0x84 | f32[3] | drag | See Movement. 1.0 for no change. |
| 0x90 | f32 | angle | Angle between the direction and the y axis, in radians |
| 0x94 | f32 | angle_random | Largest random change of `angle` |
| 0x98 | f32 | azimuth | Angle around the y axis, in radians. 0 is the x axis, π/2 the z axis. |
| 0x9C | f32 | azimuth_random | Largest random change of `azimuth` |
| 0xA0 | f32 | speed | Units in one second |
| 0xA4 | f32 | speed_random | Largest random change of `speed` |
| 0xA8 | f32 | life | Life of a particle in seconds. Also the time of one cycle of the system. |
| 0xAC | f32 | life_random | Largest random change of `life` |
| 0xB0 | f32 | near | Distance for `rate` and `maximum`. Only with `by_distance`. |
| 0xB4 | f32 | rate | Number of new particles for each step |
| 0xB8 | u32 | maximum | Largest number of particles at the same time |
| 0xBC | f32 | far | Distance for `far_rate` and `far_maximum` |
| 0xC0 | f32 | far_rate | |
| 0xC4 | u32 | far_maximum | |
| 0xC8 | u8 | by_distance | If the value is 1, the number of particles depends on the distance to the camera |
| 0xC9 | u8[3] | zero | 0 |
| 0xCC | u32 | texture_order | Order of the textures of new particles: 0 one after the other, 1 forward and back, 2 random |
| 0xD0 | u32 | color_from_cycle | See Color from the cycle |
| 0xD4 | u32 | cycle | For `color_from_cycle`: 0 starts again, 1 forward and back, 2 random |
| 0xD8 | u32 | facing | For entities. If the value is 0, the curves 0 to 2 turn the entity. If it is 1, the entity always faces the camera. |
| 0xDC | u32 | unknown_DC | 0 or 1. Only the kinds 1 and 3 read it. |
| 0xE0 | u8 | normals | If not 0, particles of an `emitter_entity` start in the direction of the normal of the vertex. 0 in all files. |
| 0xE1 | u8 | unknown_E1 | 0 |
| 0xE2 | u8 | local | If the value is 1, the particles move together with the emitter. 0 in all files. |
| 0xE3 | u8 | unknown_E3 | 0 |
| 0xE4 | u8 | parameter_flags | One bit for each of eight parameters for the code. 0 in all files. |
| 0xE5 | s24 | parameters | Signed offset of the parameters that exist, relative to 0xE4. 0 if there are none. |
| 0xE8 | u32 | special | Hashcode of a special class, or 0xFFFFFFFF. See Special classes. |
| 0xEC | u32 | texture_count | |
| 0xF0 | s32 | textures | Relative offset of `texture_list` |
| 0xF4 | u32 | entity_count | 0 or 1 |
| 0xF8 | s32 | entities | Relative offset of `entity_list` |
| 0xFC | Key[] | keys | See Key. The list ends with a u32 that is 0xFFFFFFFF. |
| | u32[texture_count] | texture_list | Indexes in the table of textures of the file |
| | u32[entity_count] | entity_list | Local hashcode of the entity that each particle shows |

The local hashcodes of entities are 0x82000000 + the index, also if the record has a global hashcode.

### Key (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | curve | See Curves |
| 0x04 | f32 | time | Time in percent, from 0.0 to 100.0 |
| 0x08 | f32 | value | Value at this time |
| 0x0C | f32 | slope | Change of the value for each percent, until the next key of the same curve |

The keys of all curves are in one list, in the order of their time. Each curve has a key at 0.0 and at 100.0.

## Values

### Curves

| Curve | Property |
|---|---|
| 0, 1, 2 | Rotation around x, y and z in radians. Pictures only use z. |
| 3, 4, 5 | Size in x, y and z. Pictures use x and y: the complete width and height. Entities use it as a scale. |
| 6, 7, 8 | Red, green and blue. 128 is the color of the texture, and 255 is twice as bright. |
| 9 | Alpha. 128 is 1.0. For entities, 32 is 1.0. |
| 10 | Additional speed of new particles. Only with flag 200. Its time is that of the cycle. |
| 11 | Time at which new particles start, in percent of their life. Only with flag 100. Its time is that of the cycle. |

### Flags

| Flag | Description |
|---|---|
| 1 | One time: the system creates `maximum` particles and then ends |
| 2 | Each particle starts with a random rotation around z |
| 4 | Without flag 2: the rotation around z follows the start direction |
| 8 | The color is added to the picture: `texture × alpha + picture` |
| 10 | The color is subtracted from the picture: `picture − texture × alpha` |
| 20 | Normal mixing. All systems without flag 8 have it. The game does not read it, and tests only 8 and 10. |
| 40 | `size_random` has no effect |
| 80 | The system uses the [fog](20-maps.md) of its zone |
| 100, 200 | The curves 11 and 10 have an effect |
| 2000 | The system is calculated also if its zone is not visible. The special classes set it. No file has it. |
| 4000 | The game draws the system only if its box is visible |
| 8000 | The system stops its time if its box is not visible |
| 80000 | Unknown. All systems with the special class 1700000D have it. |

Without the flags 8 and 10, the game mixes normally: `texture × alpha + picture × (1 − alpha)`.

### Special classes

The code of the game has its own classes for some effects. An object of the game must first connect the hashcode with a class. Without this connection,
the system is a normal one.

| Hashcode | Class |
|---|---|
| 17000001 | `ParticleSys_CustomFlame` |
| 17000002 | `ParticleSys_CustomMoveRel`. One object uses `ParticleSys_CustomMoveRelY`. |
| 17000005 | `ParticleSys_CustomIce` |
| 17000006 | `ParticleSys_CustomWater` |
| 17000007, 1700000A | `ParticleSys_BossFlame` |
| 17000008 | `ParticleSys_GruntFlame` |
| 17000009 | `ParticleSys_BossIce` |
| 1700000C | `ParticleSys_BossFlameJB`. No file uses it. |
| 1700000D | `ParticleSys_Snow` |
| 1700000E | `ParticleSys_MapFlame` |
| 1700000F | `ParticleSys_CustomFlameEmber` |
| 17000003, 17000010 | Used in files, but the executable does not connect a class |

- The classes named Custom add a part of the movement of the emitter to the velocity of new particles.
- The particles of `BossFlame` and `BossIce` test if they touch the player. They have an effect on the player and then stop.

### Other kinds

With the kinds 1, 3 and 5, another part of the code moves and draws the particles. Only `test_nb.edb` and `test_nb2.edb` have a system with kind 1, and no
file has the kinds 3 and 5.

## Rules

### New particles

1. The game adds `rate` to a counter in each step. When the counter is 1.0 or more, it creates as many particles as the whole part says, and sets the counter to 0.0.
   It never has more than `maximum`. If `rate` and `life` need less than `maximum`, the game reserves less.
2. Random changes are equal in both directions: `value + random × change`, with `random` from −1.0 to 1.0.
3. The position is `center + random × half_size`, with one random number for each axis, turned with the emitter and added to its position.
4. The start velocity for each step is the direction multiplied by `speed × step`. The direction, before the rotation of the emitter, is:

```
x = sin(angle) × cos(azimuth)
y = cos(angle)
z = sin(angle) × sin(azimuth)
```

For example, `angle` 0 with `angle_random` π and `azimuth_random` π/2 gives all directions, and `angle` π/2 with `azimuth` 3π/2 goes along −z.

### Movement

In each step, the position changes by the velocity. Then the velocity becomes `velocity × drag ^ (1 / t) + acceleration`, separately for each axis.
`t` is the time of the cycle of the system in percent. If `drag` is 0.0, the old velocity is lost.

### Curves and time

- The value at a time `t` is `value + slope × (t − time)` of the last key of this curve whose time is not larger than `t`.
- At each key of the curves 3 to 5, the game adds a new random change from `size_random`, if flag 40 is not set.
- Colors and alpha are limited to the range from 0 to 255 when the game draws.

### Color from the cycle

With `color_from_cycle`, the game reads the curves 6 to 9 with the time of the cycle when it creates a particle, and the particle keeps this color and alpha.
In this way all particles of one moment have the same color.

### Number by distance

With `by_distance`, the game uses `rate` and `maximum` up to the distance `near`, and `far_rate` and `far_maximum` from the distance `far`.
Between them, the values change with the distance.

### Order of drawing

- If `depth` is 0.0 (the whole part counts), the game sorts the system by its distance to the camera.
- With a positive `depth`, the game draws the system before these systems, and with a negative `depth` after them (guess). Inside the group, `depth` gives the order.
- If `layer` is 1 or 4, the system is in another group, before or after all of these (guess for the order of the groups).

## Example

`albatros.edb`, particle 0. Offsets are from the start of the system.

```
0000  00 07 00 00  01 00 00 00      class 700, pictures
      ...
0030  CB 00 00 00                   flags 1, 2, 8, 40, 80: one time, random rotation, add, size not random, fog
003C  88 88 88 3C                   step                1/60
0054  CD CC 4C 3F  (3 times)        half_size           0.8, 0.8, 0.8
007C  0D 74 DA BB                   acceleration y      −0.00667
0094  91 0A 86 3F                   angle_random        1.047: a cone of 60 degrees around y
009C  DA 0F C9 3F                   azimuth_random      1.571
00A0  00 00 80 41  00 00 00 41      speed               16.0 ± 8.0
00A8  AA AA 2A 3F  AA AA AA 3E      life                0.667 ± 0.333
00B4  00 00 40 41  18 00 00 00      rate 12.0, maximum 24
00EC  01 00 00 00  C0 01 00 00      1 texture, at 0xF0 + 0x1C0 = 0x2B0
00F4  00 00 00 00  BC 01 00 00      no entity
      ...
012C  03 00 00 00                   curve 3: size x
0130  00 00 00 00                   time                0.0
0134  40 98 6D 3F                   value               0.928
0138  00 00 00 00                   slope               0.0
      ...
02AC  FF FF FF FF                   end of the keys
02B0  02 00 00 00                   texture 2
```

## Unknown

See [Appendix D](D-unknown.md#particles-and-swooshes).
