# AI actions

The sections in an [AI state](30-ai-states.md) that make the entity do something, such as an attack, a projectile or a conversation. "Cycle"
is the [cycle of the state](30-ai-states.md#cycle).

## Layout

| Section | Time | Description |
|---|---|---|
| `Damage_Control` | All of the state | `Node`: name of a box in the model. The player loses 1 health if it touches the box. Only one time in each cycle. `Damage_Type`: see Damage types. The game does not use `Damage_Amount`. |
| `Projectile_Control` | End of each cycle | Launches a projectile from `Node`, along the Z axis of the node. `Projectile_Type`: name of the [projectile file](33-projectiles.md). `Projectile_Count`: number. `Kill_Enemies_Too`, `Launch_As_Player`: flags. |
| `Shrapnel_Control` | `Preceed_With`: start. `EDF`: end of each cycle. | Creates [pieces](33-projectiles.md#shrapnel) at `Node` |
| `Treasure_List_Control` | Start | Creates the entity `EDF` at `Node`, for example a gem. `Velocity_Range`: speed. |
| `Spawn_Control` | End of each cycle | Creates entities of the file `EDF` at `Node` |
| `Damage_Effect_Control` | Start | See Damage effects |
| `Health_Control` | `Die`: start. `Add_Health_Point`: end of each cycle. | `Die` removes the collision of the entity. When the cycle ends, the state machine stops. `Add_Health_Point` adds health. `Add_Spyro_Health_Point` adds 1 health to the player at the start, if the player has less than 4. |
| `Flag_Control` | Start | `Flag_Index`: world flag. `WorldFlag_On` or `WorldFlag_Off`: new value. On is the default. |
| `Target_Control` | All of the state | Selects the target. `Remove_Target` removes it at the start. `Damage_Radius`: the entity hits the target at this distance with the attack keyword of the section. |
| `Freeze_Control` | All of the state | The entity is frozen. `ShowCube` shows an ice cube and gives it collision. |
| `Laser_Control` | All of the state | `On` turns the laser on. `AimAtSpyro` aims it at the player. |
| `Minigame_Control` | Start | `Win`, `Lose`, `Count`, `EnemyCount`, `Points`, `AddTime`, `SubtractTime`, `ShowIcon`, `Teleport_To_Start` |
| `Conversation_Control` | All of the state | See Conversations |
| `Fire_MantaNet` | End of each cycle | Fires the net of the manta level |

`Assert`, `Sound_Control`, `ForceFeedback_Control`, `Screenshake_Control` and `Teleport_Control` also exist. Of these, only
`Assert` is in the files. It is for tests.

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
| `WaitAnim` | | Not used by the game |

### Damage effects

An entry has an attack keyword, an effect, a motion and an MRB file, for example `Flame None Tumble "PoofFx.mrb"`. It applies if
the attack hit the entity before the state started. `Nothing` always applies. If more than one entry applies, the last one is used.

| Effect | Description |
|---|---|
| `None` | |
| `Ice` | Ice color. The cycle ends after 5 seconds. |
| `Lightning` | The MRB effect starts at the start of the state, not at the end of the cycle |
| `Flame`, `Bubble` | The state machine has no special action for them |

| Motion | Description |
|---|---|
| `None` | |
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
