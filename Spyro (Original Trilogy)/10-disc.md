# Disc

## Files

| File | Game | Contents |
|---|---|---|
| `SYSTEM.CNF` | all | Name of the executable |
| `SCUS_942.28`, `SCUS_944.25`, `SCUS_944.67` | 1, 2, 3 | Executable |
| `WAD.WAD` | all | [Archive](11-wad.md) |
| `PETEXA0.STR` to `PETEXA5.STR` | 1 | XA audio |
| `SPEECH.STR` | 2, 3 | XA audio |
| `SOURCE/SOURCE.TRD`, `SPYRO2.TRD` | 1, 2 | Filler. All sectors are the same text. |
| `3MN_BLNK.DAT` | 3 | Filler. All bytes are 0. |
| `S0/`, `KART/`, `CRASHBSH/` | 1, 2, 3 | Demos of other games. Not described here. |

## XA audio

The `.STR` files are standard CD-XA files with Mode 2 sectors. They contain audio only. Several tracks share a file: each has a channel.

- **Sector size:** 2336 bytes: the subheader of 8 bytes, then the data. The file has no sync bytes and no sector header.
- **Subheader:** `file`, `channel`, `submode`, `coding`, and the same four bytes again.
- **Coding:** Spyro 1 uses 0x01 (stereo, 37800 Hz). `SPEECH.STR` uses 0x01 and 0x04 (mono, 18900 Hz).
- **Empty sectors:** Spyro 1 has sectors with `submode` 0 or 0x80 and `coding` 0. They contain no audio.
- **Filler:** the last part of `SPEECH.STR` has stereo sectors with `channel` 255 between the sectors of the last speech. They are silent, and all have
  the same data (Spyro 2: 1947 from sector 126283, Spyro 3: 2336 from sector 123392).
- **Tracks:** See [Music and speech](71-music.md).

## Demos of other games

The title screen starts the demo while it waits for Start. The player must hold these [buttons](22-scene.md#buttons):

| | Spyro 1 | Spyro 2 | Spyro 3 |
|---|---|---|---|
| Buttons | L1 + Triangle | L1 + R2 + Square | L1 + R2 + Square |
| Other buttons | Allowed | Not allowed | Not allowed |
| File | `S0/CRASH.EXE` | `KART/PSX.EXE` | `CRASHBSH/SHELL.EXE` |

The game stops its sound, pictures and controllers. Then it calls the function LoadExec of the system with the name of the file, the stack address
0x801FFF00 and the stack size 0. The demo gets no other parameters, and there is no code to return to Spyro.
