# AI states

The behavior of an entity is a state machine. The section `AI_Definition_Control` of an [EDF file](26-edf.md) defines it.
Enemies use it, and also doors, buttons, characters that talk, and other entities.

| Subpage | Subject |
|---|---|
| [AI actions](32-ai-actions.md) | Damage, projectiles, effects, flags and conversations of a state |
| [Conversation scripts](31-conversation-scripts.md) | Texts, choices, camera and gifts of a conversation |
| [Projectiles and shrapnel](33-projectiles.md) | Files for shots, pickups and broken pieces |

## Layout

| Keyword | Values | Description |
|---|---|---|
| `Startup_State` | word | Name of the first state |
| `Startup_Health` | number | Health at the start. 1 if the entry is absent. |
| `Move_Control` | section | [Movement limits](#movement-limits) |
| `AI_State_Control` | section | A state. One section for each state. |
| `Never_Prune` | | The game updates the entity in each frame. See Distance in [Rules](#rules). |
| `CountableEnemy`, `CountableEnemy2`, `CountableEnemy3` | world flag | Adds the flag to the first, second or third [counter](14-world-definition.md#counters) of the level |
| `Flagged_Anim` | string, world flag | Animation that replaces `State_Anim` while the world flag is on. Only in states with `Allow_Flagged_Anim`. |
| `CollideNPE_Ignore` | | The entity goes through other entities. See [Collision](61-entity-collision.md#collision-between-entities). |
| `Spawn_Pool` | section | Entities that the game creates with the level, for `Spawn_Control`. `EDF` is the file and `Max_Count` the number of entities. |
| `Boss_Control` | section | Points of a boss level |

### State

| Keyword | Values | Description |
|---|---|---|
| `State_Name` | word | Name of the state. Not case-sensitive. |
| `State_Anim` | string | Animation name in the [AGR file](27-agr.md) |
| `State_AnimTweak` | number | Factor for the speed of the animation |
| `Conditions_Control` | section | Tests that must pass before the state can start. See [Conditions](#conditions). |
| `State_Control` | section | Exits of the state: `State_Flow` entries. See [State flows](#state-flows). |
| `Movement_Control` | section | [Movement](#movement) |
| `Vulnerabilities_Control` | section | Attacks that take health in this state. See [Attack flags](#attack-flags). |
| `INVISIBLE` | | The entity is not visible in this state |
| `FORCE_CAMERA_LOOK` | | While the state is active, the player stops and the camera looks at the entity |
| other sections | section | See [AI actions](32-ai-actions.md) |

## State flows

`State_Flow` has a number and the name of a next state. The number tells when the game tests the flow.

| Number | Time of the test | Description |
|---|---|---|
| 0 | Each update | The state changes at once, in the middle of the animation |
| 1 | End of a cycle | The game always tests the flow |
| 2 or more | End of a cycle | The game tests the flow with a chance of 1 in this number |
| −1 | End of a cycle | Fallback. The game does not test the conditions of the next state. |

A flow passes if all conditions **of the next state** pass.

### Order of the tests

In each update:

1. The game tests the flows with number 0 in file order. The first one that passes is the next state.
2. If none passes and the cycle is at its end, the game chooses with the rules below.

At the end of a cycle, with `min` and `max` from `Num_times`:

1. The number of cycles increases by 1.
2. If it is less than `min`, the state runs again.
3. The game tests all flows with number 1 or more. The **last** one that passes is the next state.
4. If none passes, and the number of cycles is less than `max` or `Num_times` is `0 0`, the state runs again.
5. If not, the last flow with a negative number is the next state.
6. If there is none, the state runs again.

A state without flows is a last state. When its first cycles end, the state machine stops. `Num_times` `0 0` prevents this.

While a conversation runs, the game does not test flows with number 0.

### Cycle

| State | End of a cycle |
|---|---|
| Normal | The end of the animation. For an animation that repeats, the end of each pass. |
| `Run_On_Spline_From` `One_Way` or `Points` | The entity arrives at the end of the path |
| `Conversation_Control` | The end of the conversation. See [Conversations](32-ai-actions.md#conversations). |
| `Freeze_Control` | Never. Only flows with number 0 can end the state. |
| Damage motion `Tumble` or `Rocket` | The end of the motion. See [Damage effects](32-ai-actions.md#damage-effects). |
| Damage effect `Ice` | 5 seconds |

## Conditions

All entries of `Conditions_Control` must pass. Distances are in world units. Ranges include both limits.

| Keyword | Values | Passes if |
|---|---|---|
| `Time_limit` | seconds | The current state is active for at least this time. The game counts from the start of the current state. |
| `Health` | min, max | The health of the entity is in the range |
| `Num_times` | min, max | Not a test. Number of cycles of the state. See Order of the tests. |
| `Horiz_Range` | min, max | The distance to the player in x and z is in the range. `0 0` disables the test. |
| `Vert_Range` | min, max | The y of the player minus the y of the entity is in the range. `0 0` disables the test. |
| `Yaw_Range` | min, max | The angle between the front of the entity and the direction to the player, around the y axis, in degrees. `0 0` disables the test. |
| `Outer_Yaw_Range` | 0, angle | The same angle is at least `angle`: the player is not in front |
| `Pitch_Range` | min, max | Like `Yaw_Range`, for the vertical direction. `0 0` in all files. |
| `Target_Range` | min, max | The distance to the target in x and z is in the range. Fails if there is no target. |
| `On_Damaged` | | The entity lost health since the start of the cycle |
| `On_Killed` | | The health became 0. No file uses it. |
| `On_Spyro_Damaged` | | The entity hurt the player since the start of the cycle |
| `On_Spyro_Killed` | | The player is dead |
| `On_Distance_Limit` | | The entity reached `Horiz_Limit` |
| `In_Player_View` | | The entity is in the view of the camera |
| `Player_In_View` | | A clear line of sight. No file uses it. |
| `HasItemID` | number | The player has the item. No file uses it. |
| `WorldFlag_On`, `WorldFlag_Off` | world flag | The flag is on, or off. A state can have up to 6 of these entries. |
| `WorldFlag_Count` | number | Exactly this number of the `WorldFlag` entries agree. Without it, all must agree. |
| an attack keyword | | This attack hit the entity since the start of the cycle. See Attack flags. |

- An attack keyword can be on the line of a different entry: `On_Damaged Lightning` is two conditions.
- An attack keyword does not need a vulnerability. `On_Damaged` does. An entity that `Ice` does not hurt can still react to
  `Ice`.
- If a state has more than one attack keyword, all attacks must hit at the same time.
- A state with a `Time_limit` can never start from itself.

### World flag

A world flag is one bit of the saved game state. It has two numbers, the level and the number in the level. The index of
the bit is `level × 256 + number`. If the first number is 10 or more, it is the index, and there is no second number.

## Movement

`Movement_Control` applies while the state is active.

| Keyword | Values | Description |
|---|---|---|
| `Turn_Rate` | number | Maximum turn, in degrees per second. If it is 0, the entity does not turn. |
| `Max_Speed` | number | World units per second |
| `Acceleration`, `Deceleration` | number | World units per second, per second |
| `Gravity`, `Vertical_velocity` | number | Meaning unknown. The movement of the entity does not use them. |
| `Turn_To` | word | The player is the goal. The entity turns to it and moves to it. The game ignores the word. |
| `Turn_From` | word | The goal is in the direction away from the player |
| `Run_On_Spline_From` | word | Follows the path. See Path modes. |
| `Secondary_Spline` | string | Name of the path. If absent, the path is `Spline` of `Move_Control`. |
| `Resumable_Spline` | | The entity continues at its last position on the path. Without it, each start of the state starts at the start of the path. |
| `Find_And_Go` | word | Moves to a target: `Player_Character`, `Start_Point`, `Farthest`, `Cow_Abductee`, `Tipped_Cow`, `Balloon`, `Baby_Manta`, `Ladybug_Collectable` |
| `Find_And_Go_EDF` | string | Moves to the entity that this node name gives |
| `Reverse` | | The entity moves backward |
| `Forward_Only` | | The entity moves only in the direction of its front |
| `Absolute` | | After the end of a `One_Way` or `Points` path, the entity does not go back to the start of the path |

### Path modes

| Word | Description |
|---|---|
| `One_Way` | To the end of the path. Then the cycle ends. |
| `Points` | In straight lines from control vertex to control vertex of the curve. The cycle ends after the last one. |
| `ToAndFro` | To the end, then back to the start, without end |
| `Loop` | To the end, then again from the start, without end |
| `Player_Character` | Along a closed path, always in the direction away from the player |

- Except for `Points`, a goal point moves on the path and the entity moves to it. The goal point waits while the entity is more than 200
  units away from it. For `ToAndFro` and `Loop`, it moves with 3000 units per second. The entity has its own speed.
- `One_Way`: the path is complete when the goal point is at the end and the entity is less than 50 units from it. The game then puts the entity
  exactly on the end point.
- `Points`: the next vertex is the goal when the entity is less than 100 units from the current one, or after 20 seconds.
- `ToAndFro`, `Loop` and `Player_Character` do not change the end of a cycle. The cycle ends with the animation.

`Patrol_Control` makes the entity move to random points near its position at the start of the state. The game selects the
distance in x and in z from `Horiz_Range` and the distance in y from `Vert_Range`, each with a random sign.

### Movement limits

`Move_Control` applies to all states.

| Keyword | Values | Description |
|---|---|---|
| `Movement_Type` | word | `Biped`, `Quad` or `Air`. The game pulls `Biped` and `Quad` down with 981 units per second, per second. |
| `Horiz_Limit` | number | Maximum distance from the start position in x and z. If it is 0, there is no limit. |
| `Vert_Limit` | number | Maximum distance from the start position in y. If it is 0, there is no limit. |
| `Yaw_Limit`, `Pitch_Limit` | number | 0 in all files |
| `Spline` | string | Name of the curve node of the path |
| `AttachedTo` | 2 strings | The entity stays beside a different entity, always on the side of the player, and faces the player. The values are the EDF file of the other entity and a node in it. The files have `-` as the node. |
| `Offset` | 3 numbers | Only for `AttachedTo`. The third number is the horizontal distance to the other entity in units. The game does not use the first two. |

## Attack flags

The attack keywords are bits. An attack hurts the entity if its flag is in the vulnerabilities of the current state.

| Flag | Keyword | Flag | Keyword |
|---|---|---|---|
| 1 | `Charge` | 100 | `Flame` |
| 4 | `Aerial_Charge` | 200 | `Ice` |
| 8 | `Underwater_Charge` | 400 | `Lightning` |
| 10 | `Super_Charge` | 800 | `Bubble` |
| 20 | `Super_Smash` | 1000 | `Super_Flame` |
| 40 | `Aerial_Super_Charge` | 2000 | `Super_Ice` |
| 80 | `Underwater_Super_Charge` | 4000 | `Super_Lightning` |
| FFFF | `All` | 8000 | `Super_Bubble` |
| 0 | `Nothing` | | |

## Rules

- **Start of a state.** The game clears the hits and events, and sets the time and the number of cycles to 0. It clears
  the hits and events at the start of each cycle too.
- **Health.** An attack takes 1 health if the vulnerabilities have its flag.
- **Distance.** The game updates an entity less often if it is not drawn and is far from the player: 2 times per second from
  3000 units, 1 time per second from 5000 units. An entity that is drawn, or that has `Never_Prune`, is updated in each frame.
- **Reset.** When the state machine stopped, an entity can start again. This occurs when the player is farther from the start
  position than `RespawnDistance` of the [EDF file](26-edf.md). The game tests this 1 time per second. If the distance is 0, the
  entity does not start again. The game puts the entity back at its start position in `Startup_State` with its start health.
- **Frozen entities.** Most frozen states have a flow with number 0 to a state with `Time_limit` 10. The entity is
  frozen for 10 seconds.

## Example

A part of `thunder_cloud.edf`, without other sections:

```
AI_State_Control
{
    State_Name  STATE_ATTACK
    State_Anim  "attack"
    Conditions_Control
    {
        Time_limit   0
        Health       1 1
        Num_times    1 1
        Horiz_Range  0 2000
        Vert_Range   -2000 2000
        ...
    }
    State_Control
    {
        State_Flow  0   STATE_DIE
        State_Flow  1   STATE_RECOVER
        State_Flow  1   STATE_VICTORY
        State_Flow  -1  STATE_BRAIN
    }
}
```

The attack can start if the player is at most 2000 units away. It runs one time. If the entity loses its health, `STATE_DIE`
starts at once. At the end, `STATE_VICTORY` starts if the attack hurt the player, because its conditions have `On_Spyro_Damaged`.
If not, `STATE_RECOVER` starts, because it has no special conditions.

## Unknown

See [Appendix D](D-unknown.md#ai-states).
