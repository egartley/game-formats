# Animation

An animation moves the nodes of a skeleton. It is a list of frames. Each frame contains ops that change nodes.

- **Location:** member 4. Op 25 of a [resource](22-resources.md) gives the offset and size.
- **Streamed animations:** see [Streams](51-streams.md).

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | unknown_00 | 0x50 in all files. The game does not read it. |
| 0x02 | u8 | duration | Time of one frame in 1/60 second: 1, 2, 4 or 6. The game uses ticks: `duration / 2`. The value 1 occurs only in animations with one frame. |
| 0x03 | u8 | zero | 0 |
| 0x04 | u16 | frame_count | Includes the end frame |
| 0x06 | u16 | zero | 0 |
| 0x08 | Frame[frame_count] | frames | |

### Frame

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | length | Length of the frame in u16, minus 2. Different in animations with one frame. The game does not read it. |
| 0x02 | u16 | op_count | |
| 0x04 | u32 | number | Frame number, from 0 or from 1. The game does not use it to play the animation. |
| 0x08 | Op[op_count] | ops | |

### Op

An op is one u16, then operands.

| Bits | Contents |
|---|---|
| 0 to 7 | Node number, from 1, in the order of creation |
| 8 to 11 | [Type](#op-types) |
| 12 to 15 | Flags. Their meaning depends on the type. |

## Values

### Op types

The size of the operands is in u16.

| Type | Operands | Size | Description |
|---|---|---|---|
| 100 | See Parts | 2 to 9 | Set the parts that the flags select |
| 200 | u16 group | 1 | Set the vertex group |
| 300 | u16 parent | 1 | Set the parent node. A node with parent 0 has the object as its parent. |
| 400 | Packed rotation, packed position | 4 | Set rotation and position. Scale = 1.0. |
| 600 | u16 value, u16 | 2 | Put a value in the node. No file uses it. |
| 700 | Packed rotation, packed position | 4 | Set rotation and position |
| 800 | | 0 | Create, delete, show or hide a node |
| 900 | See Bounding box | 7 or 4 | Set the bounding box |
| A00 | | 0 | This node becomes the reference node |
| B00 | See Parts | 2 to 5 | Add to the parts that the flags select |
| C00 | u8 group, u8 parent | 1 | As 800. Also set the vertex group and the parent. A node with parent 0 has the object as its parent. |
| D00 | See Parts | 0 to 9 | As 100, but first reset all parts |
| E00 | Packed rotation | 2 | Set the rotation |

The ops 100, 200, 400, B00, C00 and D00 also show a hidden node.

### Parts (types 100, B00, D00)

| Flag | Part | Types 100 and D00 | Type B00 |
|---|---|---|---|
| 2000 | Rotation x, y, z | s16[3] | s8[3] |
| 4000 | Scale x, y, z | s16[3] | s8[3] |
| 8000 | Position x, y, z | s16[3] | s8[3] |
| 1000 | Position x, y, z | Packed position | |

The parts are in this order. In type B00, a zero byte fills the last u16 if necessary.

### Node commands (types 800, C00)

| Flags | Command |
|---|---|
| 0000 to 8000 | Create a node |
| A000 | Show the node |
| B000 | Hide the node. Its scale becomes 0. |
| Other values with flag 1000 | Delete the node |

### Packed rotation (two u16)

| Component | Bits 0 to 3 | Bits 4 to 7 | Bits 8 to 11 |
|---|---|---|---|
| x | u16 0, bits 0 to 3 | u16 0, bits 4 to 7 | u16 0, bits 8 to 11 |
| y | u16 1, bits 0 to 3 | u16 1, bits 4 to 7 | u16 1, bits 8 to 11 |
| z | u16 1, bits 12 to 15 | u16 0, bits 12 to 15 | Op, bits 12 to 15 |

### Packed position (two u16)

| Component | Bits |
|---|---|
| x | s8, low byte of u16 0 |
| y | s16, u16 1 |
| z | s8, high byte of u16 0 |

### Bounding box (type 900)

| Flag 1000 | Operands |
|---|---|
| Not set | s16 minimum x, maximum y, minimum z, maximum x, minimum y, maximum z; u16 radius |
| Set | s8[6] to add to these values, u16 radius |

## Rules

### Playback

- The last frame of an animation with more than one frame has no ops. It is only the end mark. The game does not show it.
- The first frame sets all nodes. The other frames contain only changes.
- There is no interpolation between frames.
- A loop starts again with the first frame.

### Bounding box

- The game adds the `margin` of the [object](23-objects.md#size-and-physics) to the box in x and z.
- Most characters have an empty box in the file.

### Matrix

`T × Rx × Ry × Rz × S`, then the matrix of the parent node, then the matrix of the object.

### Reference node

A reference node marks a position on the model, for example a hand. The game uses it for these functions:

- Attached objects follow the reference node.
- Spawned objects start at the reference node.
- With [state flags](24-states.md#state-flags) 20000 and 400000, the node moves the object.

## Example

Skeleton of `WVDT01`, member 4, resource 597. Offsets are from the start of the animation at 0x5F2AC.

```
00  50 00  01  00  01 00  00 00     1 frame
08  28 00  0D 00  00 00 00 00       13 ops, frame 0
10  01 08                           create node 1
12  02 08                           create node 2
14  02 03  01 00                    parent of node 2 = node 1
18  03 08                           create node 3
1A  03 03  01 00                    parent of node 3 = node 1
```

## Unknown

See [Appendix D](D-unknown.md#animation).
