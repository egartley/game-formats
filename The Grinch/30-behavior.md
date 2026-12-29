# Behavior

Behavior lists control the objects. A list contains rules. A rule has conditions and actions.

| Subpage | Subject |
|---|---|
| [Commands](31-commands.md) | The ops 4D to 60 and their operands |
| [Conditions](32-conditions.md) | Condition numbers |
| [Actions](33-actions.md) | Action numbers |
| [Variables](34-variables.md) | Variables, saved bits, object references |
| [Camera](35-camera.md) | Camera command and camera paths |

## Location

Lists are in the [level script](20-script.md), in the groups of objects and resources. Op 4D starts a list and gives its id.
The list continues to the next op 4D or to the end of the group.

## When lists run

| Owner | List | Time |
|---|---|---|
| Object of type 0E | `event_list` of the object | In each tick, if a status bit in `event_masks` is set |
| Object of type 0E | `list_1`, then `list_2` of the [state](24-states.md) | In each tick, and when the state starts |
| Object | `first_list` (op 39) | First in each tick |
| Logic object (type 10) | First list in its group | In each tick |
| [Zone](23-objects.md#zones) | List whose id selects the object | In each tick, for each object in the box |
| Resource | All lists of the resource | In each frame of the animation |
| All | Any list | When a command runs it (op 5D, or op 56 with flag 8) |

Only active objects run lists.

## Rules in a list

Each condition starts with a u16. Its low byte contains control bits:

| Bit | Name | Meaning |
|---|---|---|
| 01 | and | Test this condition only if the result is true. If the result is false, the rule fails. |
| 02 | or | Test this condition only if the result is false |
| 04 | not | Invert the result of this condition |
| 08 | rule | Start of a rule. If the rule before it succeeded, the list ends here. |
| 10 | independent rule | Start of a rule that runs in all cases |
| 20 | nested rule | Start of a rule that runs only if the rule before it is true |
| 40 | call | Test this condition only if the result is true, as with 01. Then the result is always true. Used by ops 5D, 5E and 60. |

- Rules with bit 08 are an "if, else if" chain.
- Actions follow the conditions. They run if the rule is true.
- "or" binds before "and": `a and b or c` means `a and (b or c)`.
- When a nested rule fails, the game still tries the next rule with bit 08, although the outer rule was true.

## Events

A list can return an event with op 4E, or with [op 56](31-commands.md#compound-action-op-56). The list then ends. The event starts a [transition](24-states.md#transition-op-31-12-bytes) of the object.

| Value | Meaning |
|---|---|
| 1 to 0xFFFF | Start the transition with this event number |
| 01000000 | Start the current step of the transition again |
| 02000000 | Previous step of the transition |
| 20000000 | Next step of the transition |
| `04000000 + n` | Step `n` of the transition, from 0 |
| 08000000 | Internal: an attack [hit](25-state-movement.md#victim) the object |
| 10000000 | Internal: the object has no health |
| 80000000 | No event. The list ends. |

If a list runs another list on the same object (op 5D with reference 0C), an event of the second list also ends the first
list. In the files, op 4E has only event numbers and 80000000.

## Example

Start of list 478 of logic object 220 in `WVDT01`:

```
4D  DE 01                       list 478
52  0C 00  19 00  02 00  54 00  rule, not: G[84] & 2
52  01 00  01 00  00 00  56 00  and: L[86] == 0
53  0A 00  02 00  56 00         action: L[86] = 2
```

The rule means: if bit 2 of G[84] is clear and L[86] is 0, set L[86] to 2.

## Unknown

See [Appendix D](D-unknown.md#behavior).
