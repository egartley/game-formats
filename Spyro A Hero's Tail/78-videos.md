# Videos

The videos are normal files on the disc, with the extension `.PSS`. They are standard MPEG program streams with MPEG-2 video.
Only the sound is special: a private stream with 16-bit samples. Some programs play the pictures without the sound.

| File | Contents | Pictures | Duration | When it plays |
|---|---|---|---|---|
| `EUROCOMN.PSS` | Logo of Eurocom | 161 | 5.37 s | When the game starts |
| `NVUGLOGO.PSS` | Logo of Vivendi Universal Games | 203 | 6.77 s | After the logo of Eurocom |
| `NSPYRO.PSS` | Trailer of the game | 2465 | 82.25 s | After 30 seconds at the title screen without a button |
| `NCRASH.PSS` | Trailer of a Crash Bandicoot game | 2666 | 88.96 s | Extras, "Play Crash Bandicoot Trailer" |

## Layout

```
pack (0x4000 bytes), again and again
├── pack header      14 bytes
├── system header    15 bytes, only in the first pack
└── packets          video, sound or padding, to the end of the pack
end code             4 bytes: 00 00 01 B9
```

The file size is `packs × 0x4000 + 4`. All headers are **big-endian**, as in every MPEG stream. The header of the sound is little-endian.

| Start code | Contents |
|---|---|
| 00 00 01 BA | Pack header of MPEG-2 |
| 00 00 01 BB | System header |
| 00 00 01 E0 | Packet with video |
| 00 00 01 BD | Packet with sound (private stream 1) |
| 00 00 01 BE | Padding, all bytes are FF |

The u16 after the start code of a packet is the number of bytes after this u16. In video and sound packets, these follow:

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[4] | start_code | 00 00 01, then E0 or BD |
| 0x04 | u16 | size | Bytes after this field |
| 0x06 | u8[2] | flags | The upper 2 bits of the second byte: 2 = one time (display), 3 = two times (display, then decoding) |
| 0x08 | u8 | header_size | Bytes of the header after this field |
| 0x09 | | times | Each time is 5 bytes, 33 bits, in 1/90000 s, in the standard form of MPEG |
| 0x09 + header_size | | data | |

## Video

Put the data of all packets E0 together. The result is a normal MPEG-2 video stream, with an end code at its end.

| Property | Value |
|---|---|
| Size | 512 × 448 pixels, shown as 4:3 |
| Rate | 30000 / 1001 pictures per second |
| Profile | Main profile, main level, 4:2:0, 4000000 bits per second |
| Pictures | Whole frames with two fields, upper field first |
| Order | Groups of up to 15 pictures: I, then P and two B. A sequence header is in front of each group. |

The pictures of a group are complete: no picture needs to be repeated or left out.

## Sound

Each sound packet starts with the bytes FF A0 00 00. Remove them, and put the rest of all packets together:

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | char[4] | magic | `SShd` |
| 0x04 | u32 | header_size | 0x18, bytes after this field, up to `SSbd` |
| 0x08 | u32 | format | 1 (guess: 16-bit samples without compression) |
| 0x0C | u32 | rate | 48000 samples per second |
| 0x10 | u32 | channels | 2 |
| 0x14 | u32 | interleave | 512, bytes of one side |
| 0x18 | s32 | loop_start | −1 (guess: no loop) |
| 0x1C | s32 | loop_end | −1 (guess: no loop) |
| 0x20 | char[4] | data_magic | `SSbd` |
| 0x24 | u32 | data_size | Bytes of the samples |
| 0x28 | s16[] | samples | 512 bytes of the left side, then 512 bytes of the right side, and so on |

The samples are little-endian. The sound is less than 0.01 s longer than the pictures, and both start at the same time.

To make the times of the sound packets again, use `time of the first packet + bytes before this packet × 90 / 192`. The bytes include the 40 bytes of the header.

## Playback

- The game finds a video by its name without the extension, such as `NSpyro`. It adds `.pss`, changes the name to capital letters and reads the file from the root of the disc.
  The videos are not in the [file list](11-file-list.md).
- **Header of the sound:** the game skips it without reading it. Sound with another rate or interleave would play wrong.
- **Times:** the game does not use them. It shows one picture every two fields of the television, and starts the sound when its buffer is full.
- **Volume:** the setting for the music.
- **Stop:** a button stops both trailers. The logos always play to the end.

## Example

Start of the sound in `EUROCOMN.PSS`:

```
53 53 68 64  magic          "SShd"
18 00 00 00  header_size    24
01 00 00 00  format         1
80 BB 00 00  rate           48000
02 00 00 00  channels       2
00 02 00 00  interleave     512
FF FF FF FF  loop_start     -1
FF FF FF FF  loop_end       -1
53 53 62 64  data_magic     "SSbd"
00 C0 0F 00  data_size      1032192 = 5.376 s
```

## Unknown

No open questions.
