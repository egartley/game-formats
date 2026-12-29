# Recorded input

Recorded input is a recording of two controllers. The game uses it in place of the player in the demos of the title screen.

- **Location:** member 4. [Script](20-script.md) group 46, op 47 gives `u32 offset, u32 size`.

## Demo

- The game starts a demo when no button is pressed for 900 ticks in `TITLE` or `LANGUAGE`.
- The demos are the [levels](10-disc.md#level-numbers) 8, 17 and 23, one after the other: `WVCH01`, `WDSG01`, `WLUW01`.
- Any button stops the demo.
- If the player starts one of these levels, the game does not use the recording.

## Layout

One record of 14 bytes for each tick: controller 1, then controller 2.

### Controller (7 bytes)

These are the bytes 1 to 7 of the standard controller reply.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | type | 0x41 for a digital controller, 0x73 for an analog controller |
| 0x01 | u8 | buttons_high | Bits 8 to 15 of the [buttons](31-commands.md#controller-test-op-58). A pressed button has 0. |
| 0x02 | u8 | buttons_low | Bits 0 to 7 of the buttons. A pressed button has 0. |
| 0x03 | u8[2] | right_stick | x, y. The center is 0x80. |
| 0x05 | u8[2] | left_stick | x, y. The center is 0x80. |

## Values

| Archive | Offset | Size | Ticks |
|---|---|---|---|
| WDSG01 | 0x86514 | 16268 | 1162 |
| WLUW01 | 0x663B0 | 13552 | 968 |
| WVCH01 | 0x88E8C | 17010 | 1215 |
| WFCC01 | 0 | 0 | 0 |

## Example

First tick of `WDSG01`:

```
73  FF FF  74 64  8F 5C     controller 1: analog, no button, right stick 0x74, 0x64, left stick 0x8F, 0x5C
73  FF FF  76 79  74 80     controller 2: analog, no button
```
