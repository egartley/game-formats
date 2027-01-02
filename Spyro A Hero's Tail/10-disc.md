# Disc

The disc has the executable, videos and modules as normal files. All other data is in the [file list](11-file-list.md) and its data file.

| File | Contents |
|---|---|
| `SYSTEM.CNF` | Start file of the console: `BOOT2 = cdrom0:\SLUS_208.84;1`, `VER = 1.00`, `VMODE = NTSC` |
| `SLUS_208.84` | Executable. ELF for the R5900 processor. It also contains the microcode of the vector units. |
| `NSPYRO.PSS`, `NCRASH.PSS`, `NVUGLOGO.PSS`, `EUROCOMN.PSS` | [Videos](78-videos.md): logos and trailers |
| `DATA/FILELIST.BIN` | [File list](11-file-list.md) |
| `DATA/FILELIST.000` | Data file |
| `IOPFILES/*.IRX` | Modules for the I/O processor. See Modules. |
| `IOPFILES/IOPRP300.IMG` | Standard system image for the I/O processor |

## Modules

| File | Contents |
|---|---|
| `EXAUDVD.IRX`, `EXAUDCD.IRX` | Audio driver of the engine: plays [sounds](75-sound.md) and reads files. The game loads one of them, for a DVD or for a CD. |
| `EXAUDIO.IRX` | Another version of the audio driver. Not used: the executable does not contain its name. |
| `LIBSD.IRX`, `SDRDRV.IRX` | Standard sound modules |
| `SIO2MAN.IRX`, `PADMAN.IRX` | Standard modules for the controllers |
| `MCMAN.IRX`, `MCSERV.IRX` | Standard modules for the memory card |
| `CDVDSTM.IRX` | Standard module to stream from the disc |
| `MTAPMAN.IRX`, `USBD.IRX`, `USBKB.IRX`, `USBMOUSE.IRX` | Standard modules for the multitap and USB devices. The executable does not contain their names. |

## Unknown

See [Appendix D](D-unknown.md#disc).
