# AI actions

The sections in an [AI state](30-ai-states.md) that make the entity do something, such as an attack, a projectile or a conversation. "Cycle"
is the [cycle of the state](30-ai-states.md#cycle).

## Layout

"Start" is the start of the state.

| Section | Time | Description |
|---|---|---|
| `Damage_Control` | All of the state | The player loses 1 health if they touch a box of the model, but only one time in each cycle |
| `Projectile_Control` | End of each cycle | Launches [projectiles](33-projectiles.md) from a node, along the z axis of the node |
| `Shrapnel_Control` | Start or end of each cycle | Creates [pieces](33-projectiles.md#shrapnel) at a node |
| `Treasure_List_Control` | Start | Creates an entity at a node, for example a gem |
| `Spawn_Control` | End of each cycle | Puts an entity of the [`Spawn_Pool`](30-ai-states.md#layout) at a node |
| `Damage_Effect_Control` | Start | [Reaction to an attack](#damage-effects) |
| `Health_Control` | Start or end of each cycle | Changes the health of the entity or of the player |
| `Flag_Control` | Start | Changes a [world flag](30-ai-states.md#world-flag) |
| `Target_Control` | All of the state | Selects the target. An attack keyword in the section is the attack that hits the target. |
| `Freeze_Control` | All of the state | The entity is frozen |
| `Laser_Control` | All of the state | Controls the laser of the entity |
| `Minigame_Control` | Start | Action in a [minigame](29-minigames.md): `Win`, `Lose`, `Count`, `EnemyCount`, `Points`, `AddTime`, `SubtractTime`, `ShowIcon` or `Teleport_To_Start` |
| `Conversation_Control` | All of the state | Runs a [conversation](#conversations) |
| `Fire_MantaNet` | End of each cycle | Fires the net of the manta level |

`Assert`, `Sound_Control`, `ForceFeedback_Control`, `Screenshake_Control` and `Teleport_Control` also exist. Of these, only
`Assert` is in the files. It is for tests.

### Entries

| Section | Entry | Description |
|---|---|---|
| `Damage_Control` | `Node` | Name of the box |
| `Damage_Control` | `Damage_Type` | [Damage type](#damage-types) |
| `Damage_Control` | `Damage_Amount` | Not used |
| `Projectile_Control` | `Projectile_Type` | Name of the projectile file |
| `Projectile_Control` | `Projectile_Count` | Number of projectiles |
| `Projectile_Control` | `Node` | Node from which the projectile starts |
| `Projectile_Control` | `Kill_Enemies_Too` | The projectile also hits enemies |
| `Projectile_Control` | `Launch_As_Player` | The projectile is a projectile of the player |
| `Shrapnel_Control` | `Preceed_With` | Shrapnel file for the start |
| `Shrapnel_Control` | `EDF` | Shrapnel file for the end of each cycle |
| `Shrapnel_Control` | `Node` | Node at which the pieces start |
| `Treasure_List_Control` | `EDF` | File of the entity |
| `Treasure_List_Control` | `Node` | Node at which the entity appears |
| `Treasure_List_Control` | `Velocity_Range` | Minimum and maximum speed of the entity |
| `Treasure_List_Control` | `Yaw_Range`, `Pitch_Range` | Ranges of the direction. `0 0` in all files. |
| `Spawn_Control` | `EDF` | File of the entity |
| `Spawn_Control` | `Node` | Node at which the entity appears |
| `Spawn_Control` | `Velocity_Range` | Minimum and maximum speed of the entity |
| `Spawn_Control` | `Yaw_Range`, `Pitch_Range` | Ranges of the direction. `0 0` in all files. |
| `Health_Control` | `Die` | At the start, removes the collision of the entity. When the cycle ends, the state machine stops. |
| `Health_Control` | `Add_Health_Point` | Adds health at the end of each cycle |
| `Health_Control` | `Add_Spyro_Health_Point` | At the start, adds 1 health to the player if the player has less than 4 |
| `Flag_Control` | `Flag_Index` | World flag |
| `Flag_Control` | `WorldFlag_On`, `WorldFlag_Off` | New value of the flag. The default is on. |
| `Target_Control` | `Remove_Target` | Removes the target at the start |
| `Target_Control` | a word of [`Find_And_Go`](30-ai-states.md#movement) | Selects the target |
| `Target_Control` | `Find_And_Go_EDF` | Selects the entity that this node name gives as the target |
| `Target_Control` | `Target_Transform` | Name of a node of the model, probably the node that turns to the target (guess) |
| `Target_Control` | `Damage_Radius` | The entity hits the target at this distance |
| `Freeze_Control` | `ShowCube` | Shows an ice cube and gives it collision |
| `Laser_Control` | `On` | Turns the laser on |
| `Laser_Control` | `AimAtSpyro` | Aims the laser at the player |

### Damage types

`Damage_Type` selects only the animation of the player. `Damage_Control` always takes 1 health; a
[projectile](33-projectiles.md#contact) takes its `DamageAmount`. Under water and in some other states of the
player, the type has no effect.

| Word | Reaction of the player (animation names: guess) |
|---|---|
| `Super_Smash` | `damageFlat`, or `dieFlat` if the player dies |
| `Flame`, `Super_Flame`, `Lightning` | `damageBurn` or `dieBurnt` |
| `Aerial_Charge`, `Underwater_Charge` | `damageSpin` or `groundDie` |
| others | `damage` or `groundDie` |

### Conversations

| Keyword | Values | Description |
|---|---|---|
| `Script` | string | Name of the [conversation script](31-conversation-scripts.md) |
| `ScriptWait` | | After the conversation ended, it starts again only when the player presses the button. Without it, it starts again at once when the state runs again. |
| `MustRun` | | If the player cannot get to the start point in 10 seconds, the conversation continues. Without it, the conversation ends. The cycle ends only if the script ran. |
| `WaitAnim` | | Not used |

### Damage effects

An entry has an attack keyword, an effect, a motion and an MRB file, for example `Flame None Tumble "PoofFx.mrb"`. It applies if
the attack hit the entity before the state started. `Nothing` always applies. If more than one entry applies, the last one is used.

| Effect | Description |
|---|---|
| `None` | No effect |
| `Ice` | Ice color. The cycle ends after 5 seconds. |
| `Lightning` | The MRB effect starts at the start of the state, not at the end of the cycle |
| `Flame`, `Bubble` | The same as `None` |

| Motion | Description |
|---|---|
| `None` | No motion |
| `Tumble` | The entity moves away from the player. The speed is `Max_Speed` plus the speed of the player, and decreases by `Deceleration`. If `Acceleration` is not 0, it is the percentage of the speed of the player that is added. The entity turns back from walls with half of the speed. |
| `Rocket` | The entity goes up with 2000 units per second |

A motion continues for at least 1 second. Then it ends with the animation, or after a random time between 1.2 and 2 seconds.
The MRB effect starts at the end of the cycle, except for the effect `Lightning`.

## Example

A state of the character Moneybags that runs a conversation has this section:

```
Conversation_Control
{
    Script    "DD_Moneybags.scr"
    ScriptWait
    WaitAnim
}
```

After the first conversation, the player must press the button to start it again.

## Unknown

See [Appendix D](D-unknown.md#ai-states).
