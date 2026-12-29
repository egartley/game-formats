# Streams

`XA/SPEECHES.XA` contains 65 streams. A stream is an [animation](50-animation.md) mixed with speech in all languages.
The game reads it from the disc during playback.

- **Selection:** a [state](24-states.md) with play flag 80. Animation number = stream number + 392.
- **Position:** the streams are one after the other. A table in the executable gives their lengths.

## Layout

### Sectors

| Sector number modulo 8 | Contents |
|---|---|
| 0 | Data |
| 1 to 7 | XA audio. The audio channel is the [language setting](11-bzz.md#member-types) + 1. |

- XA audio sectors have 2324 bytes. A copy of the file with 2048 bytes in each sector has no complete audio.
- If the first 12 bytes of a data sector are zero, the game ignores the sector.
- The other data sectors, put together, are the stream data.

### Stream data

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | frame_count | There is no end frame |
| 0x02 | u16 | ticks | Ticks for each frame. 1 in all streams. |
| 0x04 | u16 | buffer_size | Size of the buffer in sectors. More than 10 stops the stream. |
| 0x06 | u16 | data_sectors | 1 |
| 0x08 | u16 | sector_rate | 75 sectors in each second. The game does not read it. |
| 0x0A | u16 | frame_rate | Frames for each data sector × 4096. 0x3333 = 3.2. |
| 0x0C | StreamFrame[frame_count] | frames | |

This gives 75 / 8 × 3.2 = 30 frames in each second.

### Stream frame

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | size | Size of the frame and its padding in bytes |
| 0x02 | u16 | checksum | Sum of the first 4 and the last 4 of these bytes. If it is wrong, the game stops the stream. |
| 0x04 | [Frame](50-animation.md#frame) | frame | Zeros fill it to a multiple of 4 bytes |

## Rules

- A cutscene stream moves the full scene with one skeleton. It has a maximum of 168 nodes.
- Some streams have only 2 nodes that almost do not move. They probably exist only for the speech (guess).

## Values

Sector numbers are from the start of the file.

| Stream | Animation | First sector | Sectors | Frames |
|---|---|---|---|---|
| 0 | 392 | 0 | 11496 | 4505 |
| 1 | 393 | 11496 | 9496 | 3702 |
| 2 | 394 | 20992 | 904 | 272 |
| 3 | 395 | 21896 | 2336 | 842 |
| 4 | 396 | 24232 | 2392 | 862 |
| 5 | 397 | 26624 | 448 | 82 |
| 6 | 398 | 27072 | 2800 | 1022 |
| 7 | 399 | 29872 | 872 | 252 |
| 8 | 400 | 30744 | 824 | 232 |
| 9 | 401 | 31568 | 1648 | 562 |
| 10 | 402 | 33216 | 2248 | 702 |
| 11 | 403 | 35464 | 1376 | 452 |
| 12 | 404 | 36840 | 1376 | 452 |
| 13 | 405 | 38216 | 3472 | 1302 |
| 14 | 406 | 41688 | 2720 | 1052 |
| 15 | 407 | 44408 | 2512 | 905 |
| 16 | 408 | 46920 | 2248 | 802 |
| 17 | 409 | 49168 | 2400 | 862 |
| 18 | 410 | 51568 | 2872 | 1052 |
| 19 | 411 | 54440 | 800 | 222 |
| 20 | 412 | 55240 | 1032 | 342 |
| 21 | 413 | 56272 | 2584 | 932 |
| 22 | 414 | 58856 | 1392 | 452 |
| 23 | 415 | 60248 | 872 | 242 |
| 24 | 416 | 61120 | 1472 | 482 |
| 25 | 417 | 62592 | 1392 | 451 |
| 26 | 418 | 63984 | 1392 | 451 |
| 27 | 419 | 65376 | 1272 | 421 |
| 28 | 420 | 66648 | 864 | 312 |
| 29 | 421 | 67512 | 1528 | 505 |
| 30 | 422 | 69040 | 1904 | 661 |
| 31 | 423 | 70944 | 704 | 182 |
| 32 | 424 | 71648 | 560 | 121 |
| 33 | 425 | 72208 | 992 | 302 |
| 34 | 426 | 73200 | 2008 | 762 |
| 35 | 427 | 75208 | 2696 | 977 |
| 36 | 428 | 77904 | 640 | 152 |
| 37 | 429 | 78544 | 1592 | 547 |
| 38 | 430 | 80136 | 2808 | 1022 |
| 39 | 431 | 82944 | 1344 | 437 |
| 40 | 432 | 84288 | 560 | 121 |
| 41 | 433 | 84848 | 3664 | 1367 |
| 42 | 434 | 88512 | 2664 | 967 |
| 43 | 435 | 91176 | 1552 | 522 |
| 44 | 436 | 92728 | 984 | 297 |
| 45 | 437 | 93712 | 800 | 222 |
| 46 | 438 | 94512 | 1000 | 302 |
| 47 | 439 | 95512 | 984 | 292 |
| 48 | 440 | 96496 | 1640 | 557 |
| 49 | 441 | 98136 | 840 | 241 |
| 50 | 442 | 98976 | 1744 | 602 |
| 51 | 443 | 100720 | 3384 | 1248 |
| 52 | 444 | 104104 | 848 | 236 |
| 53 | 445 | 104952 | 952 | 280 |
| 54 | 446 | 105904 | 760 | 242 |
| 55 | 447 | 106664 | 832 | 122 |
| 56 | 448 | 107496 | 14568 | 5702 |
| 57 | 449 | 122064 | 1128 | 352 |
| 58 | 450 | 123192 | 424 | 92 |
| 59 | 451 | 123616 | 392 | 82 |
| 60 | 452 | 124008 | 464 | 112 |
| 61 | 453 | 124472 | 1632 | 552 |
| 62 | 454 | 126104 | 800 | 227 |
| 63 | 455 | 126904 | 840 | 238 |
| 64 | 456 | 127744 | 472 | 92 |

## Example

Start of stream 0:

```
000  99 11     4505 frames
002  01 00     1 tick for each frame
004  0A 00     buffer of 10 sectors
006  01 00     1 data sector
008  4B 00     75 sectors in each second
00A  33 33     3.2 frames for each data sector
00C  04 06     first frame: 1540 bytes
00E  2A 02     checksum
010  FF 02     length
012  8C 00     140 ops
```
