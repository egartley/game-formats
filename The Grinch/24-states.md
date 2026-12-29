# States

A state selects an animation, the behavior lists and the movement of an [object](23-objects.md).
A transition is a sequence of states that starts on an event.

## Layout

### State (op 2F, 48 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | id | |
| 0x02 | u16 | animation | [Kind](22-resources.md#kinds) of the animation. With play flag 80: number of the [stream](51-streams.md) + 392. |
| 0x04 | u16 | play_flags | See Play flags |
| 0x06 | u16 | zero | Not used |
| 0x08 | u16 | list_1 | Id of a behavior list. 0 if there is no list. |
| 0x0A | u16 | zero | Not used |
| 0x0C | u16 | list_2 | Id of a behavior list. 0 if there is no list. |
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
| 0x02 | u16[5] | states | State ids, in order. 0xFFF0 fills the places after the last state. |

## Values

### Play flags

| Flag | Description |
|---|---|
| 1 | Loop. An animation starts only if flag 1 or 2 is set. |
| 2 | Play one time. At the end, the next state of the transition starts. |
| 40 | If the state before this one has the same animation, the animation continues at its frame. Without this flag it starts again. |
| 80 | Streamed from the disc. The animation always plays as with flag 2 only. |
| 800 | With 2: hold the last frame. The end of the animation does not start the next state. |

The files have only these values: 1, 2, 40, 41, 42, 82, 802, 882.

### State flags

[Movement of a state](25-state-movement.md) gives the flags for speed, direction, jumps and attacks. These are the others:

| Word | Flag | Description |
|---|---|---|
| flags_0 | 4 | Remove the object at the time when the next state would start |
| flags_0 | 400 | [Climb](61-movement.md#climb): stay at the wall |
| flags_0 | 02000000 | [Ledge](61-movement.md#ledge): stay at the edge |
| flags_1 | 01000000 | Start to climb if the object touches such a wall in the air |
| flags_1 | 02000000 | Hang on an edge if the object reaches it in the air |
| flags_1 | 40000000 | No collision |
| flags_1 | 20000 | Attached object: move to the reference node of the parent and turn with it around y |
| flags_1 | 1000 | Sets flag 800 in `status_1` of the object |
| flags_1 | 400000 | For an object with a parent: the vertical speed immediately becomes the wanted speed. With flag 20000, the collision shape is at the reference node (guess). |
| flags_2 | 400000 | The movement of the reference node becomes the speed of the object |

### Events

| Event | Description |
|---|---|
| 1 | Default. Starts after the last state of a transition. |
| 2 | Start of the object |
| 3 | An [attack](25-state-movement.md#victim) hit the object |
| 4 | The object has no health |

## Rules

- The next state of the transition starts when an animation with play flag 2 and without 800 ends, when an event
  selects it, or when an object with state flag 80 in `flags_0` is on the ground.
- After the last state, event 1 starts.
- Both lists also run when the state starts.
- An object of type 0E runs its lists in this order: `event_list` of the object, `list_1`, `list_2`.
  The first list that returns an event stops this sequence. The event starts a transition.
  [When lists run](30-behavior.md#when-lists-run) gives the conditions.
- State ids and event numbers from 10000 up are valid in the full level. No file uses this. Ids of lists from 10000 up are also valid in the full
  level, and some states use them.

## Unknown

See [Appendix D](D-unknown.md#level-script).
