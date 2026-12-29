# Animation

Animation curves give a value over time. Connections make a curve drive an attribute of a node, such as a
translation or a texture offset. Clips group curves, and animation managers group clips. Most curve data is in
external `.ani` files. See [Scene graph](20-scene-graph.md#connection-32-bytes).

In each table, offsets are from the end of the `c6Base` fields.

## Layout

### c6AnimationCurve (c6Base)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | NumberKeys | Bits 0–15: the number of keys `n`. Bits 16–31: flags, see [Key flags](#key-flags). |
| 0x04 | u32 | MeshOffset | Only if flag `20000` is set. Byte offset in the `.ani` file. See [External animation](#external-animation). |
| 0x04 | f32[n] | KeyTime | Only if flags `20000` and `10000` are clear. Time of each key in seconds. |
| | f32[n] | KeyValue | Only if flag `20000` is clear. Value of each key. |
| | f32[n] | InTangentSlope | Only if flags `20000` and `10000` are clear. Slope of the curve before each key. |
| | f32[n] | OutTangentSlope | Only if flags `20000` and `10000` are clear. Slope of the curve after each key. |
| | enum | PreInfinityWrap | Value before the first key. See [Infinity](#infinity). |
| | enum | PostInfinityWrap | Value after the last key. See [Infinity](#infinity). |
| | bool | UseCurrentTime | True: the curve uses its own time, which advances by the elapsed time of each frame. True in all files. |

### c6Clip (c6Base + 21 + 8 × n bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | NumberAnimationCurves | Bits 0–15: the number of curves `n`. Bits 16–31: the value 1 means that the curves are external. 1 in all files. |
| 0x04 | ref[n] | AnimationCurveArray | The curves of the clip |
| | s32[n] | CharacterMapArray | Output of the animation manager that each curve drives. See [Clips](#clips). |
| | f32 | ClipStartTime | Start of the clip in seconds |
| | f32 | ClipEndTime | End of the clip in seconds |
| | enum | OffsetType | 1 in all files. See [Clips](#clips). |
| | bool | Loop | True: the clip starts again at its end |
| | f32 | Scale | Usually 1.0. The clip time advances by `elapsed time / Scale`. |

### c6AnimationManager (c6Base + 8 + 7 × NumberClips + 12 × NumberOutputs bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | NumberClips | Number of clips |
| 0x04 | s32 | NumberOutputs | Number of outputs. Each output is one attribute of a node. |
| 0x08 | ref[NumberClips] | ClipArray | The clips |
| | bool[NumberClips] | ActiveArray | True: the game starts the clip when it connects the graph |
| | s16[NumberClips] | PriorityArray | 0 in all files. Not used. |
| | u32[NumberOutputs] | ConnectedNodeIDArray | Node that each output drives |
| | u32[NumberOutputs] | ConnectedAttrArray | Bits 0–15: attribute id. Bits 16–31: index, for example the blend target. |
| | f32[NumberOutputs] | DefaultOutputArray | Rest value. Equal to the value of the attribute in the node. |

The game creates each animation manager as an `AnimStateArbitrator`.

### c6Ramp (c6Base + 8 + 8 × NumberKeys bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | Interpolation | See [Interpolation](#interpolation) |
| 0x04 | s32 | NumberKeys | |
| 0x08 | f32[NumberKeys] | KeyTime | |
| | f32[NumberKeys] | KeyValue | Value of each key |

### c6ColorRamp (c6Base + 8 + 16 × NumberKeys bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | Interpolation | See [Interpolation](#interpolation) |
| 0x04 | s32 | NumberKeys | |
| 0x08 | f32[NumberKeys] | KeyTime | |
| | rgb[NumberKeys] | KeyColor | Color of each key |

## Values

### Key flags

| Flag | Description |
|---|---|
| `10000` | Values only: no key times and no tangents |
| `20000` | External: the keys are not in the MRB file. Only `MeshOffset` follows. |

The files use all four combinations: 0, `10000`, `20000` and `30000`.

### Infinity

| Value | Name |
|---|---|
| 0 | Constant |
| 1 | Linear |
| 2 | Cycle |
| 3 | CycleOffset |
| 4 | Oscillate |

The files use only these (Pre, Post) pairs: (Constant, Constant), (Constant, Cycle) and (Cycle, Cycle).

### Interpolation

The formula gives the factor `f` of [Ramps](#ramps) from the position `u` between two keys.

| Value | Name | Formula | Used by |
|---|---|---|---|
| 0 | None | `f = 0` | No file |
| 1 | Linear | `f = u` | `c6Ramp`, `c6ColorRamp` |
| 2 | ExponentialUp | `f = u²` | No file |
| 3 | ExponentialDown | `f = 1 − (1 − u)²` | No file |
| 4 | Smooth | `f = u² × (3 − 2 × u)` | `c6Ramp`, `c6ColorRamp` |
| 5 | Bump | As ExponentialDown if the value increases to the next key, as ExponentialUp if it decreases | `c6Ramp` |
| 6 | Spike | As ExponentialUp if the value increases to the next key, as ExponentialDown if it decreases | No file |

### Driven attributes

The attribute ids of the connections in all files. The source of each connection is the `CurrentValue` attribute
(id 9) of a curve. See [Scene graph](20-scene-graph.md#rules) for the rule that gives the ids.

| Id | Attribute | Classes |
|---|---|---|
| 9 | Weight of the target `OutputIndex` | `c6PS2BlendShape` |
| 12 | UVOffsetU | `c6Texture` |
| 13 | UVOffsetV | `c6Texture` |
| 13 | Visible | `c6Transform`, `c6FullTransform` |
| 15, 16, 17 | TranslateX, TranslateY, TranslateZ | Transforms, joints, emitters |
| 15, 16, 17 | VisibleInReflections, VisibleInRefractions, CastsShadow | `c6PS2Mesh` |
| 15, 20 | None: the ids of this class end at 14 | `c6StaticTransform` |
| 19, 20, 21 | RotateX, RotateY, RotateZ | Transforms, joints |
| 23, 24, 25 | ScaleX, ScaleY, ScaleZ | Transforms, joints |
| 26 | Intensity | `c6Light` |
| 37 | Rate | `c6Emitter` |
| 45 | Speed | `c6Emitter` |

## Rules

### Curves

- A curve with keys gives `KeyValue[i]` at `KeyTime[i]`. Between keys `i` and `i + 1`, the value is a cubic Hermite
  curve. It uses `OutTangentSlope[i]` and `InTangentSlope[i + 1]`.
- If `OutTangentSlope[i]` has the bits `FFFFFFFF`, the segment is a step: the value stays at `KeyValue[i]`.
- The tangent slopes are in value units per second. In two-key linear curves that scroll textures, the slope is equal
  to `change of value / change of time`.
- A curve with flag `10000` has values only. Key `i` is at `StartTime + i / 30` seconds. The value between keys is
  linear.
- Before the first key and after the last key, the infinity mode gives the value:
  - Constant: the value of the nearest key.
  - Linear: a line with `InTangentSlope[0]` before the first key and `OutTangentSlope[n − 1]` after the last key.
    A values-only curve uses the value of the nearest key.
  - Cycle: the curve repeats.
  - CycleOffset: the curve repeats. Each cycle adds `last value − first value`.
  - Oscillate: the curve repeats. Each second cycle is reversed.

### Ramps

A ramp gives a value for a time from 0 to 1.

1. The game moves a time outside this range into it: only the fractional part counts.
2. Before the first key, the value is `KeyValue[0]`. After the last key, it is the value of the last key.
3. Between keys `i` and `i + 1`, the position is `u = (time − KeyTime[i]) / (KeyTime[i + 1] − KeyTime[i])`.
4. The value is `KeyValue[i] + f × (KeyValue[i + 1] − KeyValue[i])`. [Interpolation](#interpolation) gives `f`.

A color ramp does the same for each channel of `KeyColor`. For Bump and Spike, it compares the sums of the three channels of the two
keys, so all channels use the same `f`.

### External animation

- All clips are external: their curves are in an `.ani` file in the same CNK.
- The key of a clip is the hash of `sprintf("%08X%i%i%f%f", NodeID, n, OffsetType, ClipStartTime, ClipEndTime)`, with
  the clip's own fields. `n` is the number of curves. `%f` writes six decimals.
- The file name is `sprintf("%08x.ani", key)`. Hash it as a file name. All clips have their file.
- The CNK entry of a few clips has the size 0. These clips have no animation data.
- An `.ani` file has no header. It contains only the key arrays of the curves, as `f32` values.
- A curve with flag `20000` has its keys at the byte offset `MeshOffset` of the `.ani` file of its clip. The arrays
  are the same as in the MRB file, without space between them:

| Flags | Arrays | Size |
|---|---|---|
| `20000` | `KeyTime`, `KeyValue`, `InTangentSlope`, `OutTangentSlope` | `16 × n` bytes |
| `30000` | `KeyValue` | `4 × n` bytes |

- The curves of a clip usually fill the file without gaps. A few files have key data that no curve of the clip uses.
- `KeyTime[0]` is `StartTime` of the curve, and `KeyTime[n − 1]` is `EndTime`.

### Clips

- The animation manager drives the attributes of nodes. The curves of a clip have no connections.
- Curve `i` of a clip drives output `o = CharacterMapArray[i]` of the manager that has the clip in its `ClipArray`. The
  output is the attribute `ConnectedAttrArray[o]` of the node `ConnectedNodeIDArray[o]`.
- The clip evaluates its curves at a time from `ClipStartTime` to `ClipEndTime`. If `Loop` is true, it starts again at
  the end.
- If `OffsetType` is not 0, the value of the curve replaces the value of the attribute. If it is 0, the engine adds the
  value of the curve to `DefaultOutputArray[o]`.
- To blend clips, the engine multiplies the values by the weight of each clip. For angles, it first adds or subtracts
  2π to use the shorter way.
- Rotation values are in radians.

### Texture scrolling

- Connections to `UVOffsetU` and `UVOffsetV` scroll a texture. Most of them use a linear curve with two keys and
  Cycle infinity.
- The game uses `UVOffset` only if `UseOffsetScale` is true. See [Texture node](45-texture-node.md#uv-transform).

## Example

The curve `Universal_translateY` in `logos.mrb` (`LOGO.CNK`). Offsets are from the start of the file.

```
0286  2f 8c 5e 2d                       NodeType          2D5E8C2F   c6AnimationCurve
028A  3d 1a 95 b6                       NodeID            0xB6951A3D
028E  14 00 00 00 55 6e 69 76 ...       NodeName          "Universal_translateY"
02A6  89 88 08 3d 11 11 e1 40           StartTime, EndTime  0.0333, 7.0333
02AE  03 00 00 00                       NumberKeys        3, flags 0
02B2  89 88 08 3d 00 00 e0 40 11 11 e1 40   KeyTime       0.0333, 7.0, 7.0333
02BE  00 00 00 00 00 00 00 00 57 fa 0f c5   KeyValue      0, 0, −2303.65
02CA  00 00 00 00 00 00 00 00 b2 fa 86 c7   InTangentSlope   0, 0, −69109.4
02D6  00 00 00 00 b2 fa 86 c7 00 00 00 00   OutTangentSlope  0, −69109.4, 0
02E2  00 00 00 00 00 00 00 00           PreInfinityWrap, PostInfinityWrap   Constant, Constant
02EA  01                                UseCurrentTime    true
```

The value stays at 0 until 7.0 seconds. Then it falls to −2303.65 in 1/30 second. The slope −69109.4 is
−2303.65 / 0.0333.

## Unknown

See [Appendix D](D-unknown.md#animation).
