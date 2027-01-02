# Trigger scripts

A small program for a [trigger](22-triggers.md). It is compiled from a text into [instructions](26-trigger-instructions.md).
Only characters (type 41000034) and monitors (type 41000078) run their script. The game ignores a script of other types.

- **Function:** a part of a script with a name. Functions can run at the same time, up to 16 in one script.
- **Event:** something that the game reports to the script. It starts a function.
- **Variable:** an s32. Shared variables belong to the script, the others to one running function.

## Layout

The parts are in this order: script index, then for each script the header, functions, instructions, 16 bytes of zeros.
The next script starts directly after it.

### ScriptEntry (8 bytes)

The number of entries is `offset / 8` of the first entry, because the first script starts after the last entry.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | offset | Relative offset of the script |
| 0x04 | u32 | unknown_04 | A number that increases from entry to entry |

### TriggerScript (36 + 16 × function_count + 8 × instruction_count + 16 bytes)

A script without contents has only 16 bytes of zeros. The game takes its size from the next entry, or from the end of the block.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | zero | 0 |
| 0x04 | s8[16] | events | Index of the function for each event, or −1. See Events. |
| 0x14 | u16 | instruction_count | |
| 0x16 | char[7] | magic | `GRIM:)` and a zero byte |
| 0x1D | u8 | variable_count | Number of all variables |
| 0x1E | u8 | shared_count | Number of shared variables, 24 or more. They are the first ones. |
| 0x1F | u8 | function_count | |
| 0x20 | u8 | version | 0x31, the character `1` |
| 0x21 | u8 | unknown_21 | 0 or 1. The game does not read it. |
| 0x22 | u16 | zero | 0 |
| 0x24 | ScriptFunction[function_count] | functions | |
| | Instruction[instruction_count] | instructions | |
| | u8[16] | zero | 0 |

### ScriptFunction (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | start | Index of the first instruction. The function ends at the start of the next one. |
| 0x02 | u8 | paused | 0. The game stores 1 here while the function is paused. |
| 0x03 | u8 | zero | 0 |
| 0x04 | char[10] | name | Zero-terminated, at most 9 characters. The bytes after the zero can have parts of other names. |
| 0x0E | u8 | immediate | 0 in all files. With another value, the function runs to its end in one step. |
| 0x0F | u8 | zero | 0 |

### Instruction (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | op | See [Trigger instructions](26-trigger-instructions.md) |
| 0x01 | u8 | a | |
| 0x02 | u8 | b | |
| 0x03 | u8 | c | |
| 0x04 | s32 | value | |

## Values

### Events

The index in `events`. The name is the name of the function in the files. The game does not read the names.

| Event | Name | Starts |
|---|---|---|
| 0 | `Main` | After the event 1, or directly if there is no function for it |
| 1 | `OnCreate` | When the object is created |
| 4 | | When a monitor is removed. The monitor stays until the function ends. No file uses it. |
| 5 | `OnArriveA` | When a character comes nearer than 2.0 to the point where it walks. It starts again only after the character was farther away. |
| 6 | `OnMessage` | When another object sends a number. The number is in the variable 7. |
| 7 | `OnContext` | Character: when the player talks to it. Monitor: when the player comes into its shape. |

The game does not start the other events. An event does not start a function that is running.

### Variables

| Variable | Description |
|---|---|
| 0 to 23 | Reserved |
| 5 | Answer to the last question, 0 or 1. See the instruction 6F. |
| 7 | Number of the last message |
| 24 to `shared_count − 1` | Shared variables of the script |
| From `shared_count` | Variables of the running function. Each start of a function has its own set. |

Instructions before the first function set start values of shared variables. They never run. All shared variables start with 0.

## Rules

### Execution

1. In each frame, each running function executes up to 5 instructions. Then the next function continues.
2. An instruction that waits stops its function until the condition is true. The other functions continue.
3. `Main` and the other functions end at the instruction 1E.
4. A paused function keeps its position, and continues there.

### Jumps

- An instruction with a distance in `a` jumps to its own index plus `a`. The instruction 1A jumps to its own index plus `a` plus 1.
- A jump to `value` uses the index from the first instruction of the script, not of the function.

## Example

`titles.edb`, script 0 of the only map. It loads the first scene of the title screen and plays it. Offsets are from the start of the map.

```
06B4  00 00 00 00                            zero
06B8  00 FF FF FF ... FF                     events             event 0: function 0
06C8  08 00                                  instruction_count  8
06CA  47 52 49 4D 3A 29 00                   magic              GRIM:)
06D1  19 19 01                               25 variables, 25 of them shared, 1 function
06D4  31 00 00 00                            version
06D8  00 00 00 00                            start              0
06DC  4D 61 69 6E 00 ... 00                  name               Main
06E8  6E FF 00 00  29 00 00 01               0: cutscenes are in the file 01000029
06F0  99 FF 00 00  50 01 00 04               1: load the cutscene 04000150
06F8  0E 18 00 01  00 00 00 00               2: variable 24 = 0
0700  1A 02 18 01  00 00 00 00               3: while variable 24 == 0, else go to 6
0708  9B FF 00 18  50 01 00 04               4:   variable 24 = is 04000150 loaded
0710  1B 00 00 00  03 00 00 00               5:   go to 3
0718  A9 03 00 00  50 01 00 04               6: play 04000150, and wait for its end
0720  1E 00 00 00  00 00 00 00               7: return
0728  00 00 00 00 ... 00                     zero
```

## Unknown

See [Appendix D](D-unknown.md#triggers).
