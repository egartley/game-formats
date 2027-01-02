# Sound

The files in `audio\` contain all sounds, speech and music. The format is MUSX. The [file list](11-file-list.md) has their names.

| Subpage | Subject |
|---|---|
| [Sound banks](76-sound-banks.md) | Sound effects: samples, and the rules to play them |
| [Music and streams](77-music.md) | Long sounds that the game reads from the disc while they play, and their loops |

| File | Contents |
|---|---|
| `eng_sb_*.sfx` | Sound banks |
| `eng__streamdata.sfx` | Streams: speech and other long sounds |
| `eng__sounddetails.sfx` | List of all sounds, with their distances |
| `_mus_mfx_*.sfx` | Music, one file for each piece |
| `__musicdetails.sfx` | List of all music |
| `__projectdetails.sfx` | Memory for the sound banks |

## Layout

All offsets count from the start of the file. The bytes between two parts are 0xAB.

### Header (32 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | char[4] | magic | `MUSX` |
| 0x04 | u32 | hashcode | Lower 16 bits of the hashcode of the file. See Hashcodes of the files. |
| 0x08 | u32 | version | 4. The game also accepts 0xFFFFFFFF. |
| 0x0C | u32 | size | Size of the file, or 0 in the two lists |
| 0x10 | char[4] | platform | `PS2_` |
| 0x14 | u32 | time | Time when the file was made, in seconds since the start of 2000 (guess) |
| 0x18 | u32 | codec | 0. The game accepts only 0 and 0xFFFFFFFF in the file `__projectdetails.sfx`. |
| 0x1C | u32 | zero | 0 |

The contents after the header depend on the kind of the file.

### Sound list, `eng__sounddetails.sfx`

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x20 | u32 | first | 1AF00000, the hashcode of the first sound |
| 0x24 | u32 | last | Hashcode of the last sound |
| 0x28 | SoundDetail[last − first + 1] | | The index is `hashcode − first`. Some of these sounds are in no bank. |

### SoundDetail (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | near | Up to this distance, the sound has its full volume |
| 0x02 | s16 | far | Distance where the sound stops |
| 0x04 | f32 | duration | Duration in seconds, in most sounds that of the first sample. 0.0 in sounds that contain only other sounds. |
| 0x08 | u8 | looped | 1 if the sound repeats, else 0 |
| 0x09 | u8 | kind | Same as `kind` in the [sound](76-sound-banks.md#sound-18--8--count-bytes), except in a few sounds |
| 0x0A | u8 | streamed | 1 if the sound uses a stream, else 0 |
| 0x0B | u8 | placed | 1 if the sound has a position (`kind` 1, 2 and 3), else 0. The game starts a sound with a position only if it is near enough. |

### Music list, `__musicdetails.sfx`

The executable has no code that loads this file.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x20 | u32 | first | 1B000001 |
| 0x24 | u32 | last | Hashcode of the last music |
| 0x28 | MusicDetail[] | | The index is the lower 12 bits of the hashcode. The first record is 0. |

### MusicDetail (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | 1B0000xx |
| 0x04 | f32 | duration | Duration in seconds. It is wrong in some records. |
| 0x08 | u32 | looped | 1 if the music repeats, else 0. It is wrong in two records with a wrong duration. |
| 0x0C | u32 | zero | 0 |

### Project, `__projectdetails.sfx`

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x20 | u32 | start | 0x800, offset of the following data |
| 0x24 | u32 | size | Size of this data |

The offsets in this data count from `start`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | slot_count | |
| 0x04 | u32 | slots | Offset of the slots |
| 0x08 | u32 | bank_count | |
| 0x0C | u32 | banks | Offset of the banks |
| 0x10 | u32[8] | zero | 0 |
| 0x30 | Slot[slot_count] | | |
| | SlotBank[bank_count] | | |

### Slot (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | number | |
| 0x04 | u32 | size | Memory for one bank, in units of 1024 bytes |
| 0x08 | u32 | count | 1. Number of banks that can be in memory at the same time. |

### SlotBank (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | bank | Number of the bank: 1 is 1AE00001 |
| 0x04 | u32 | slot | `number` of the slot |

## Values

### Hashcodes of sounds

| Hashcode | Description |
|---|---|
| 1AFxxxxx | Sound effect or speech. The lower 20 bits are the index in the sound list. Banks contain the lower 24 bits. |
| 1AE000xx | Sound bank |
| 1Bsssxxx | Music. The lower 12 bits are the number of the file, and the 12 bits above are the [start marker](77-music.md#startmarker-24-bytes). All files of the game use start marker 0. |
| 1C000000 | Not a sound: it sets the reverb. The `volume` is the strength in percent. |

### Hashcodes of the files

The file list has these hashcodes. Bits 16 to 23 are the number of the language. This version has only English sounds, with the number 0.

| Hashcode | File |
|---|---|
| 2100A000 | Music list |
| 2100B000 | Sound list |
| 2100C000 | Project |
| 2100D000 | Streams |
| 2100E0xx | Sound bank 1AE000xx |
| 2100F0xx | Music 1B0000xx |

### Slots

| Slot | Banks |
|---|---|
| 0 | 1AE00001, `generic`. The game loads it at the start. |
| 1 | The character: 1AE00026 for Hunter, 1AE00027 for the ball gadget, 1AE0002A for Blinky, 1AE00025 for Spyro and all others |
| 2 | The level or minigame. The trigger [410000BE](24-trigger-values.md#sound-410000be) gives the bank. |

## Rules

- All sounds are ADPCM of the console: blocks of 16 bytes with 28 samples. Byte 0 has the filter in its upper 4 bits and the shift in its lower 4 bits,
  byte 1 has the flags, and each of the other bytes has two samples, the lower 4 bits first. The standard filters 0 to 4 are used.
- When the game loads a bank into a slot with a `count` of 1, it removes the bank that was there.
- If a sound is in more than one loaded bank, the game uses the bank that it finds first. The same hashcode can have different contents in two banks.
- The strength of the reverb changes slowly, by at most 16 up and 4 down in each step of the driver. The reverb is a studio (type 4 of the sound library).

### Volume

The volumes are percentages. For a sound effect:

1. `volume = volume of the sample × volume of the command × volume of the sound × distance`. Commands are those of scripts, maps and animations.
2. `distance` is 1.0 up to `near` and 0.0 from `far` on, and linear between them. Sounds of the kinds 0, 4 and 5 do not use it.
3. The driver uses the square: half of the volume becomes a quarter.

Music uses its volume, the setting of the player and the fade in the same way.

### Distances

If a sound in a map or in a script has a `far` of 0, the game uses `near` and `far` of the sound list.

## Unknown

See [Appendix D](D-unknown.md#sound).
