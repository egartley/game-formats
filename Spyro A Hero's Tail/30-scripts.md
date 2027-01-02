# Scripts

A script plays several things together: animations, entities, particles, sounds, cameras and events. Cutscenes are scripts, but also the
attack of a character or the flash of a gem. The records are in the table of scripts of an [EDB](12-edb.md).

| Subpage | Subject |
|---|---|
| [Script commands](31-script-commands.md) | The commands and their parameters, events |

- **Frame:** the unit of time in a script. `rate` gives the number of frames in a second.
- **Item:** something that a command creates, such as an entity or a sound. It exists from its start until a command stops it.
- **Track:** a place for one item. A new item in a track replaces the old one.
- **Controller:** the changes of an item in time, for example of its position. It has one or more channels.

An object starts its scripts with an [animation set](52-animation-modes.md). [Triggers](22-triggers.md) also start scripts: characters and monitors play cutscenes with their [trigger scripts](25-trigger-scripts.md), and one type of trigger plays a script all the time.

## Layout

The parts are in this order: header, commands, controller list, controllers and their data, tracks.
Zeros fill the space after the tracks to a multiple of 16 bytes.

### Script (68 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | class | 300 |
| 0x04 | u32 | length | Duration in frames. Same as `start` of the last command. |
| 0x08 | u8 | track_count | |
| 0x09 | u8 | loop_count | Number of counters for the loop commands |
| 0x0A | u16 | flags | See Script flags |
| 0x0C | f32 | rate | Frames in a second: 30.0 or 60.0 |
| 0x10 | f32[3] | box_min | Lowest corner of a box around the visible items |
| 0x1C | f32 | zero | 0 |
| 0x20 | f32[3] | box_max | Highest corner |
| 0x2C | f32 | zero | 0 |
| 0x30 | s32 | groups | Relative offset of a list of u32, see `group` in a command. The list is empty in most scripts. Then the offset is that of the controller list. |
| 0x34 | s32 | controllers | Relative offset of the controller list |
| 0x38 | s32 | tracks | Relative offset of `Track[track_count]` |
| 0x3C | u16 | channel_count | Number of channels in all controllers. It is lower in some cutscenes. |
| 0x3E | u16 | state_count | Sum of `state_count` of the tracks |
| 0x40 | u32 | used | Bit `n` is 1 if the script has commands of the type `n`. Types of 0x10 and higher have no bit. |
| 0x44 | Command[] | commands | The last command has the type 12 (hexadecimal) |

### Command

All commands start with these 8 bytes. [Script commands](31-script-commands.md) gives the other fields.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | type | See [Types of commands](31-script-commands.md#types-of-commands) |
| 0x01 | u8 | size | Size of the command in bytes. 0 for the last command, which has 8 bytes. |
| 0x02 | u8 | previous_size | Size of the command before this one, or 0 for the first command |
| 0x03 | u8 | group | Index in the list `groups` (guess), or 0xFF |
| 0x04 | s16 | start | Frame. It can be negative: the item started before the script. |
| 0x06 | u16 | length | Duration in frames. See Time. |

### Controller list

An s32 for each controller: the relative offset of the Controller. The list has no count. It ends where the first controller or its data starts.
Some controllers are not used by a command.

### Controller (12 + 8 × channel_count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | channel_count | Number of channels: the number of bits in `channels` |
| 0x02 | u16 | value_count | Number of values that change: the sum of the column Values in Channels |
| 0x04 | u32 | channels | See Channels. 0 if nothing changes. |
| 0x08 | u32 | channels_2 | Same as `channels`, except in a few controllers, where a bit is missing. Not used. |
| 0x0C | Channel[channel_count] | | In the order of the bits, from the lowest one |

### Channel (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | count | Number of keys. If the value is negative, the number is `−count`, and the curve is smooth. |
| 0x02 | s16 | extra | Relative offset of the additional data of the channels 1, 2, 200 and 400. 0 for other channels. |
| 0x04 | s32 | keys | Relative offset of `Key[count]`, or 0 if there are no keys |

### Key (4 + 4 × n bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32 | time | In frames from the start of the item. Each key is later than the one before it. Some lists have their last key two times. |
| 0x04 | f32[n] | values | `n` is in the column Values in Channels |

### TimeRange (12 bytes)

Additional data of the channels 1 and 2.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | repeat | See Repeat |
| 0x02 | u16 | zero | 0 |
| 0x04 | f32 | first | |
| 0x08 | f32 | last | |

### Sequence (4 + 2 × n bytes)

Additional data of the channels 200 and 400. Two bytes 0 are after it if the next data needs them.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | step | Number of frames for one element. Only used if the channel has no keys. |
| 0x02 | s8 | count | Number of elements. If the value is negative, there are `−count` maps. |
| 0x03 | u8 | repeat | See Repeat. 0 in all files. |
| 0x04 | u16[count] | sets | Positive `count`: index of a color set or blend shape |
| 0x04 | s16[−count] | maps | Negative `count`: relative offset of a MapColors |

### MapColors (12 + 4 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | map | Local hashcode of a [map](20-maps.md) |
| 0x04 | u32 | count | |
| 0x08 | u32 | zero | 0 |
| 0x0C | u32[count] | groups | Indexes of [color groups](20-maps.md#colorgroup-8-bytes) |

### Track (4 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | state_count | Largest `value_count` of the controllers in this track. The game allocates 8 bytes for each. |
| 0x02 | u16 | channel_count | Largest `channel_count` of the controllers in this track |

## Values

### Script flags

| Flag | Description |
|---|---|
| 1 | In an object with an animation set, all commands work. Without it, some do not. See Objects with animation sets. No file uses it. |
| 2 | Belongs to flag 1. See [Appendix D](D-unknown.md#scripts). No file uses it. |
| 4 | The same as flag 1, but only for sounds |
| 8 | A sound of the script has sound flag 100. The game stops these sounds with the script. |

### Channels

| Bit | Values | Description |
|---|---|---|
| 1 | 1 | Time for all other channels of the controller |
| 2 | 1 | Time of the item, such as the frame of an animation |
| 4 | 3 | Position x, y, z |
| 8 | 4 | Rotation: a unit quaternion x, y, z, w |
| 10 | 3 | Scale in x, y and z |
| 40 | 3 | Color: red, green, blue. 1.0 is the normal color of an entity. The values of a light are larger. |
| 80 | 1 | Alpha. 1.0 is opaque. |
| 200 | 1 | [Color set](43-meshes.md#color-sets-block-5) of an entity, or the value of color groups of a map |
| 400 | 1 | [Blend shape](43-meshes.md#blend-shapes-block-4) of an entity |
| 4000 | 1 | Camera: `focal_length` |
| 8000 | 2 | Camera: `film_width` and `film_height` |

The code has more channels. No file uses them.

| Bit | Values | Description |
|---|---|---|
| 100 | 1 | A color for the complete scene (guess) |
| 800 | | Replaces textures of an entity. Its additional data is a list of textures, each with its own channel. |
| 1000 | 3 | See [Appendix D](D-unknown.md#scripts) |
| 2000 | 1 | Light: `far` |
| 10000 | 1 | Camera: `ratio` |
| 20000 | 4 | Camera: rectangle on the screen |

### Repeat

| Value | Description |
|---|---|
| 0 | The time stops at `last` |
| 1 | The time starts again at `first` |
| 2 | The time goes forward and back |

## Rules

### Time

- The time of an item is the time of the script minus `start`. If the item has a parent, it is the time of the parent minus the difference of their starts.
- An item does not stop after `length`. A command of the type 11 (hexadecimal) stops its track, or the script ends. The game uses `length` only when it jumps to a frame,
  to find the items that exist at this time.
- At the end, the object gets the event FFFFFFFF, if it plays the script without an animation set.

With channel 1 or 2, the game calculates a new time. `t` is the value of the keys, or the old time if there are no keys. `size` is `last − first`.

| `repeat` | New time |
|---|---|
| 0 | The smaller one of `first + t` and `last` |
| 1 | `first + t mod size` |
| 2 | The same as 1 if `t / size`, rounded down, is even. Otherwise `last − t mod size`. |

### Values between two keys

After the last key, its values stay. With a positive `count`, the values change linearly, and a rotation with spherical interpolation.
With a negative `count`, the curve is smooth. For the keys `a`, `b`, `c` and `d` with the times `ta` to `td`, and a time between `b` and `c`:

1. The slope at `b` is `(c − a) / (tc − ta)`, and that at `c` is `(d − b) / (td − tb)`.
2. The curve is the polynomial of degree 3 with these values and slopes.

If there is no `a` or no `d`, the curve has degree 2: it has the values of `b` and `c`, and only the slope that is known.
If there are only two keys, both slopes are 0. A smooth rotation is calculated for each of the four numbers, and then gets the length 1.

### Color sets and blend shapes

1. Without keys, the value is the time divided by `step`. With keys, it is the value of the channel.
2. The value is a position in `sets`. For example, 1.25 is a mixture of 75% of `sets[1]` and 25% of `sets[2]`.
3. If `sets` is empty, the value is the index itself.

With a MapColors, the value is the value of the color groups, from 0.0 to 1.0. See [Color sets](21-map-objects.md#color-sets).

### Position of an item

- The game scales the item, turns it, and then adds the position.
- The result is relative to the parent, or to the object that plays the script if there is no parent.
- A script that is not at an object, such as a cutscene, has the positions of the map.

### Objects with animation sets

An object that plays a script from an animation set uses only some commands: animation, sound, event, text, stop, loop and end.
It gives commands for entities, scripts and particles to its own code, which ignores them for most objects.

## Example

`realm1a.edb`, script 04000214: an object becomes smaller and disappears, with a sound. Offsets are from the start of the file.

```
3E4060  00 03 00 00            class          300
3E4064  3C 00 00 00            length         60 frames
3E4068  02 00 00 00            track_count    2
3E406C  00 00 70 42            rate           60.0
3E4070  2C B1 96 C0 ...        box_min        -4.71, -0.56, -0.07
3E4080  85 4E 9C 40 ...        box_max        4.88, 8.59, 0.25
3E4090  64 00 00 00            groups         0x3E4090 + 0x64 = 0x3E40F4: empty
3E4094  60 00 00 00            controllers    0x3E4094 + 0x60 = 0x3E40F4
3E4098  A4 00 00 00            tracks         0x3E4098 + 0xA4 = 0x3E413C
3E409C  01 00 03 00            channel_count 1, state_count 3
3E40A0  28 00 00 00            used           types 3 and 5
3E40A4  03 18 00 FF            type 3: entity, size 24
3E40A8  00 00 3C 00            start 0, length 60
3E40AC  00 00 00 FF            controller 0, track 0, no parent
3E40B0  FF FF FF FF            name
3E40B4  FF FF FF FF            file           this file
3E40B8  47 00 00 82            entity         82000047
3E40BC  05 24 18 FF ...        type 5: sound 1AF006B7 in track 1
3E40E0  11 0C 24 FF            type 11: stop, size 12
3E40E4  19 00 3C 00            start 25
3E40E8  01 01 00 00            one track: 1
3E40EC  12 00 0C FF            type 12: end
3E40F0  3C 00 3C 00            start 60, length 60
3E40F4  28 00 00 00            controller 0   0x3E40F4 + 0x28 = 0x3E411C
3E40F8  38 00 00 00            controller 1   0x3E40F8 + 0x38 = 0x3E4130: no channels
3E40FC  00 00 00 00            key 0          time 0.0
3E4100  00 00 80 3F ...                       1.0, 1.0, 1.0
3E410C  00 00 70 42            key 1          time 60.0
3E4110  00 00 00 00 ...                       0.0, 0.0, 0.0
3E411C  01 00 03 00            channel_count 1, value_count 3
3E4120  10 00 00 00            channels       scale
3E4124  10 00 00 00            channels_2
3E4128  02 00 00 00            count 2, no additional data
3E412C  D0 FF FF FF            keys           0x3E412C − 0x30 = 0x3E40FC
3E413C  03 00 01 00            track 0        state_count 3, channel_count 1
3E4140  00 00 00 00            track 1
```

## Unknown

See [Appendix D](D-unknown.md#scripts).
