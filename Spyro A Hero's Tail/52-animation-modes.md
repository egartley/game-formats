# Animation modes

A mode is a state of an object, such as standing or running. A mode says what to play when the object changes to another mode.
An animation set says which [scripts](30-scripts.md) to play. A script plays one or more [animations](51-animations.md).
The records are in the tables of an [EDB](12-edb.md). Their `count` is in the [record](13-edb-records.md#animation-mode-20-bytes).

The modes of the player characters are in [Movement](61-movement.md#states-of-the-players).

## Layout

### Transition (8 bytes)

The data of a mode is `Transition[count]`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | mode | Index of the next mode in the table of modes |
| 0x04 | s32 | commands | Relative offset of the command list |

### Command list (4 + 4 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | 1 in all files |
| 0x04 | s32[count] | commands | Relative offset of each Command |

### Command (12 or 16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | command | See Commands |
| 0x04 | u32 | set | Index of the animation set, or 0xFFFFFFFF if there is none |
| 0x08 | u16 | flags | If the value is not 0, it replaces `flags` of the scripts. See Play flags. |
| 0x0A | u16 | has_time | If bit 0 is 1, `time` exists |
| 0x0C | s32 | time | It replaces `time` of the scripts |

### Track (8 + 12 × count bytes)

The data of a set has a Track for each of the `count` in its record.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | track | Number of the track. 0 in all files. |
| 0x02 | s16 | count | Number of scripts |
| 0x04 | f32 | weight | Start value for a track other than 0. 0.0 in all files. |
| 0x08 | TrackScript[count] | scripts | |

### TrackScript (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | script | Hashcode of a script. The code also accepts an animation. |
| 0x04 | u16 | flags | See Play flags |
| 0x06 | u16 | time | Duration of the change from the old pose to the new one. If the value is 0, the change is immediate. |
| 0x08 | u8[4] | curve | See Curve. 0 if the change is linear. |

## Values

### Commands

| Value | Description |
|---|---|
| 0C000002 | Plays the set. The old pose changes into the new one in `time`. |
| 0C000003 | The same, but `time` is added to that of the scripts. No file uses it. |
| 0C000004 | Stops everything that plays in the tracks of the set, and plays the set without a change |
| 0C000005 | Stops all tracks and holds the pose. `flags` has a bit for each track that holds it. No file uses it. |
| 0C000006 | Calls a function of the object. No file uses it. |

### Play flags

| Flag | Description |
|---|---|
| 1 | The animation repeats |
| 2 | The time advances. Without it, other code sets the time. |
| 4 | The script starts at the same point of its duration as the old one |
| 8 | The change starts from a copy of the current pose. The old animation does not continue. |
| 20 | The tracks that are not in the set continue. Without it, they stop. |

Some commands have more flags: 100, 200, 400 and 8000. See [Appendix D](D-unknown.md#animations).

## Rules

### Change of the mode

1. The game looks for the next mode in the transitions of the current mode.
2. If there is none, it looks in the transitions of mode 09000004. It is a list for all other cases.
3. If there is none in this list either, nothing changes.

More than one record of a mode can have the same data. If `count` in the record is 0, the mode has no transitions, and `offset` is that of other data.

### Curve

The four values are two points of a curve: x and y of the first point, then x and y of the second point. 100 is 1.0.
The curve goes through (0, 0), the two points and (1, 1). x is the time and y is the part of the new pose.
The game calculates it as a smooth curve (Catmull-Rom).

### Alignment

All structures start at a multiple of 4 bytes. Zeros fill the space after the last one to a multiple of 16 bytes.

## Example

`spyro.edb`, mode 09000002. Offsets are from the start of the file.

```
47BC  01 00 00 00            mode          1: mode 09000003
47C0  04 00 00 00            commands      0x47C0 + 4 = 0x47C4
47C4  01 00 00 00            count         1
47C8  04 00 00 00            command 0     0x47C8 + 4 = 0x47CC
47CC  02 00 00 0C            command       play a set
47D0  01 00 00 00            set           1: set 0A000003
47D4  00 00                  flags         those of the script
47D6  01 00                  has_time      1
47D8  0A 00 00 00            time          10
```

Set 0A000003 in the same file:

```
50B0  00 00                  track         0
50B2  01 00                  count         1
50B4  00 00 00 00            weight        0.0
50B8  01 00 00 84            script        84000001
50BC  2B 00                  flags         repeat, advance, copy of the pose, keep other tracks
50BE  05 00                  time          5
50C0  00 00 00 00            curve         linear
```

## Unknown

See [Appendix D](D-unknown.md#animations).
