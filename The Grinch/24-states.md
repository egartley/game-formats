# States

A state selects an animation, the behavior lists and the movement of an [object](23-objects.md).
A transition is a sequence of states that starts on an event. The files have 7228 states and 5990 transitions.

## Layout

### State (op 2F, 48 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | id | |
| 0x02 | u16 | animation | [Kind](22-resources.md#kinds) of the animation. With play flag 80: number of the [stream](51-streams.md) + 392. |
| 0x04 | u16 | play_flags | See Play flags |
| 0x06 | u16 | zero | Not used |
| 0x08 | u16 | list_1 | Behavior list, 0 = none |
| 0x0A | u16 | zero | Not used |
| 0x0C | u16 | list_2 | Behavior list, 0 = none |
| 0x0E | u16 | zero | Not used |
| 0x10 | u32 | flags_0 | See State flags |
| 0x14 | u32 | flags_1 | |
| 0x18 | u32 | flags_2 | |
| 0x1C | s16[9] | movement | Speed, friction, damage, target and events. See [Movement of a state](25-state-movement.md#values). |
| 0x2E | u16 | zero | Not used |

### Transition (op 31, 12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | event | Event number that starts the transition |
| 0x02 | u16[5] | states | State ids, in order. 0xFFF0 = none. |

## Values

### Play flags

| Flag | Description |
|---|---|
| 1 | Loop |
| 2 | Play one time |
| 40 | Unknown |
| 80 | Streamed from the disc |
| 800 | Hold at the end |

| Value | States |
|---|---|
| 1 | 1683 |
| 2 | 3080 |
| 40 | 1 |
| 41 | 220 |
| 42 | 118 |
| 82 | 130 |
| 802 | 1994 |
| 882 | 2 |

### State flags

[Movement of a state](25-state-movement.md) gives the flags for speed, direction, jumps and attacks. These are the others:

| Word | Flag | Description |
|---|---|---|
| flags_0 | 4 | Remove the object at the end of the animation |
| flags_0 | 400 | [Climb](61-movement.md#climb): stay at the wall |
| flags_0 | 02000000 | [Ledge](61-movement.md#ledge): stay at the edge |
| flags_1 | 01000000 | Start to climb if the object touches such a wall in the air |
| flags_1 | 02000000 | Hang on an edge if the object reaches it in the air |
| flags_1 | 40000000 | No collision |
| flags_1 | 20000 | Attached object: move to the reference node of the parent and turn with it around y |
| flags_1 | 1000 | Sets flag 800 in `status_1` of the object |
| flags_1 | 400000 | With flag 20000, the collision shape is at the reference node (guess) |
| flags_2 | 400000 | The movement of the reference node becomes the speed of the object |

### Events

| Event | Description |
|---|---|
| 1 | Default. Starts after the last state of a transition. |
| 2 | Start of the object |
| 3 | An [attack](25-state-movement.md#victim) hit the object |
| 4 | The object has no health |

## Rules

- When a "play one time" animation ends, the next state of the transition starts. After the last state, event 1 starts.
- Both lists also run when the state starts.
- An object of type 0E runs its lists in each tick in this order: `event_list` of the object, `list_1`, `list_2`.
  The first list that returns an event stops this sequence. The event starts a transition.
- State ids and event numbers from 10000 up are valid in the full level. No file uses this.

## Unknown

See [Appendix D](D-unknown.md#level-script).
