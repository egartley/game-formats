# Sound banks

A sound bank contains sounds, and the samples that they play. A sound is a set of rules: which samples, how loud, and how many at the same time.
The header and the hashcodes are in [Sound](75-sound.md).

## Layout

The parts are in this order. Each part starts at a multiple of 0x800.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Header | | See [Sound](75-sound.md#header-32-bytes) |
| 0x20 | u32 | sounds | Offset of the sounds, 0x800 |
| 0x24 | u32 | sounds_size | |
| 0x28 | u32 | samples | Offset of the samples |
| 0x2C | u32 | samples_size | |
| 0x30 | u32 | empty | Same as `data`. Not used. |
| 0x34 | u32 | empty_size | 0 |
| 0x38 | u32 | data | Offset of the ADPCM data |
| 0x3C | u32 | data_size | Size of the ADPCM data. It is not larger than the [slot](75-sound.md#slot-12-bytes). |

### Sounds

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | |
| 0x04 | SoundIndex[count] | | In no order of hashcodes |
| | Sound[count] | | In the same order, without space between them |

### SoundIndex (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | Lower 24 bits of the hashcode: 00F00001 is 1AF00001 |
| 0x04 | u32 | offset | Position of the Sound, from the start of the sounds (`count`) |

### Sound (18 + 8 × count bytes)

A Sound can start at an odd multiple of 2.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | duck_time | For how long other sounds are less loud, in units of 10 ms |
| 0x02 | s16 | delay_min | Time before the next sample, in ms. See Several samples. |
| 0x04 | s16 | delay_max | |
| 0x06 | s8 | reverb | 0 without reverb, else 100. The game only tests for 0. |
| 0x07 | s8 | kind | See Kinds |
| 0x08 | s8 | voices | How many times the sound can play at the same time. 0 is no limit. |
| 0x09 | s8 | priority | 0 to 100. See Limits. |
| 0x0A | s8 | duck | How much less loud other sounds are, in percent. 0 for no change. |
| 0x0B | s8 | volume | Percent |
| 0x0C | u16 | group | Bits 0 to 11 are the number of a group. Bits 12 to 15 are how many sounds of the group can play at the same time. 0 is no limit. |
| 0x0E | u16 | flags | See Flags |
| 0x10 | s16 | count | |
| 0x12 | SampleRef[count] | | |

### SampleRef (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | sample | Index of a Sample. If the value is negative, `−1 − sample` is the index of a [stream](77-music.md#streams). With flag 400, it is the number of another sound: 166 is 1AF000A6. |
| 0x02 | s8 | pitch | In units of 1/60 octave (0.2 semitones) |
| 0x03 | u8 | pitch_random | Largest random change up or down, in units of 1/120 octave (0.1 semitones) |
| 0x04 | s8 | volume | Percent |
| 0x05 | s8 | volume_random | Largest random change up or down |
| 0x06 | s8 | pan | −100 to 100. Only for the kinds 0 and 4. |
| 0x07 | s8 | pan_random | Largest random change up or down |

With flag 400, the game does not read the values after `sample`.

### Samples

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | |
| 0x04 | Sample[count] | | |

### Sample (32 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | flags | 1 if the sample repeats, else 0 |
| 0x04 | u32 | offset | Position from `data`. The samples follow each other. |
| 0x08 | u32 | size | `used`, rounded up to a multiple of 64 |
| 0x0C | u32 | rate | Samples per second |
| 0x10 | u32 | used | Size of the ADPCM data |
| 0x14 | u32 | unused_14 | `96 × i`, where `i` is the index. Offset of data that this platform does not have. |
| 0x18 | u32 | loop_start | 0 in all files. The start of the loop is in the ADPCM data, see Loops. |
| 0x1C | u32 | duration | In ms |

## Values

### Kinds

| Value | Description |
|---|---|
| 0 | Without a position. `pan` gives the direction. |
| 1 | Comes from in front, and also from behind if the player selected surround sound. The volume depends on the distance. |
| 2 | At a position |
| 3 | At a random point near the listener, up to 10.0 away on each axis. The volume depends on the distance to the real position. |
| 4 | Like 0, but also from behind, if the player selected surround sound |
| 5 | Like 3, but with the full volume. No file uses it. |

### Flags

| Flag | Description |
|---|---|
| 1 | If the sound already plays `voices` times, the new one does not start. Without this flag, the oldest one stops. |
| 2 | The sound can start while the sound effects are faded out, such as in a pause |
| 4 | The volume setting of the player and the fades do not change the sound |
| 8 | The samples play one after the other. Without this flag, the game selects one of them at random. |
| 10 | The game does not read this flag |
| 20 | With flag 8: in random order |
| 40 | The sound starts again when it ends |
| 80 | With flag 8: all samples play at the same time, each one after its own random delay. Without flag 8, it has no effect. |
| 100 | The sound keeps its volume under water. Other sounds have half of their volume there. |
| 200 | The game stops the sound during a fade of the sound effects, and continues it after that. Without this flag, the sound continues silently. |
| 400 | `sample` is the number of a sound in the same bank |
| 800 | If the sound already plays `voices` times, the quietest of them moves to the position of the new one and continues. If none is quieter than the new one, nothing changes. The limit of the group has no effect. |
| 1000 | The sound uses the volume and the fade of the music |
| 2000 | The sound is alone in its group: it stops the others, and no other sound of the group starts while it plays. This needs a group with a limit. |
| 4000 | If the limit of the group is reached, the new sound does not start. Without this flag, the oldest sound of the group stops. |
| 8000 | The sound starts only once in each step of the driver |

## Rules

### Several samples

- With flag 8, the game waits for a random time between `delay_min` and `delay_max` after each sample. If the time is negative, the next sample starts before the end of the present one.
- With flag 40, the same time is between two repetitions.

### Limits

- A sound of the kind 2 with a `priority` below 100 and without flag 40 does not start if it is farther away than `far`.
- The console plays at most 30 samples at the same time for sound effects. If a new sound needs more, the sounds with the lowest `priority` stop.

### Less loud sounds

A sound with `duck` makes the music and the other sounds with a `duck` of 0 less loud for `duck_time`. The music has `100 − duck` percent of its volume.
For sound effects, the change is a third of this. Speech uses it.

### Loops

- A sample without a loop ends with two blocks with the flags 1 and 7. All other blocks have the flag 0.
- A sample with a loop has one block with the flag 6, where the loop starts. The last block has the flag 3. All blocks between have the flag 2.
  Blocks before the start have the flag 0 or 2.

## Example

`eng_sb_player_ball.sfx`. Offsets are from the start of the file.

```
0854  A8 00 F0 00       hashcode        1AF000A8
0858  58 03 00 00       offset          0x358: the sound is at 0xB58

0B58  00 00             duck_time       0
0B5A  00 00             delay_min       0
0B5C  00 00             delay_max       0
0B5E  64                reverb          100
0B5F  02                kind            2: at a position
0B60  03                voices          3
0B61  5F                priority        95
0B62  00                duck            0
0B63  46                volume          70
0B64  01 00             group           1, no limit
0B66  80 00             flags           80
0B68  01 00             count           1
0B6A  17 00             sample          23
0B6C  00 00             pitch           0, no random change
0B6E  3E 00             volume          62, no random change
0B70  00 00             pan             0, no random change

12E4  01 00 00 00       flags           1: repeats
12E8  C0 05 02 00       offset          0x205C0: the data is at 0x21DC0
12EC  C0 0E 00 00       size            3776
12F0  50 46 00 00       rate            18000
12F4  90 0E 00 00       used            3728
12F8  A0 08 00 00       unused_14       96 × 23
12FC  00 00 00 00       loop_start      0
1300  6F 01 00 00       duration        367 ms
```

## Unknown

See [Appendix D](D-unknown.md#sound).
