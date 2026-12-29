# Minigames

This page describes the `Minigame` section of [EDF files](26-edf.md). Two kinds of entities have it:

- The arbitrator: the character that starts the minigame and has its rules (`Type: MiniGameArbitrator`).
- An item: an entity that belongs to the minigame, for example a target or a ring. It has `Item_ID`.

[AI states](32-ai-actions.md) of items can also count, win or lose with `Minigame_Control`.

## Sequence

1. The player talks to the arbitrator. Its `Script` runs.
2. If the player accepts, all items go back to their start and the counters are 0.
3. The game runs until the player wins or loses. A death of the player is a loss.
4. The script runs again with the result.

A minigame has two rounds. The second round starts after a win of the first. `RoundFlag` tells the game that the first round is
already won. Item flags and `SecondTimer` select what is different in the second round.

## Arbitrator

| Entry | Values | Description |
|---|---|---|
| `Type` | word | `Speedway` (1), `Platform` (2), `TikiDrum` (3), `Slide` (4), `SlideHM` (5), `Climbing` (6). If absent, 0. |
| `Script` | string | [Conversation script](31-conversation-scripts.md) |
| `RoundFlag` | 2 numbers | [World flag](30-ai-states.md#world-flag): if it is set, the minigame starts with round 2 |
| `ExitInfo`, `TransitionInfo` | strings | Exit after the minigame. See [Exits](28-mechanisms.md#exits). |
| `Vehicle` | | The player uses a vehicle. The picture fades before the start. |
| `SpyroMeter` | | Shows the health |

### Win and loss

| Entry | Values | Description |
|---|---|---|
| `Timer` | number | Time in seconds. The player loses when it ends. |
| `SecondTimer` | number | Time in round 2 |
| `WinTimer` | number | Time in seconds. The player wins when it ends. No file uses it. |
| `Counter` | string | Icon (MRB file) of the counter. The player wins when all `Countable` items are counted. |
| `CounterTotal` | | Shows the total after the counter, for example `3/10` |
| `CounterPosition` | 2 numbers | Position of the counter on the screen. Default 0.7, −1.0. |
| `EnemyCounter` | string | Icon of a second counter, for the opponent |
| `EnemyCounterTarget` | number | The player wins if their counter is first at this value. The player loses if the opponent is first. |
| `TalkToWin` | | The player wins if they come back to the arbitrator and press the action button |
| `WinOnTimeLeft` | | The same, before the time ends |

## Items

| Entry | Values | Description |
|---|---|---|
| `Item_ID` | number | [Kind of the item](#item-kinds) |
| `Countable` | | The item adds 1 to the total of the counter |
| `Points` | number | Points or seconds of the item |
| `Radius` | number | Radius in meters |
| `Icon`, `Geometry_File` | string | MRB file of an icon that the item shows at the player. Both words are the same entry. |
| `AlwaysVisible` | | The item is visible also when the minigame does not run |
| `Invisible` | | The item is not visible (guess, from the name). No file uses it. |
| `FirstRound`, `SecondRound` | | The item is only in this round. No file uses `FirstRound`. |
| `ResetAtEnd` | | The AI of the item starts again when the minigame ends |
| `HideAtEnd` | | The item disappears when the minigame ends |
| `IdleAnim`, `DeathAnim`, `DamagedAnim`, `BoostAnim`, `WinAnim`, `LoseAnim` | string | Names of animations |
| `Path` | string | Name of the path on which the item moves |
| `Speed` | number | Speed in meters per second |
| `MoveSound` | number | [Sound](72-sound-users.md) ID while the item moves |
| `Poof` | string | Effect MRB when the item dies |
| `Shrapnel` | string | [Shrapnel file](33-projectiles.md#shrapnel) when the item dies |
| `Recoil` | section | How a hit item flies away: `Acceleration`, `Deceleration`, `Max_Speed`, `Gravity` |

`Recoil` applies only to items 122 to 125 and 150. The item flies in the direction in which the player looks, with this speed:

```
speed = Max_Speed + player_speed * Acceleration / 100
```

`Max_Speed` is in units per second. It is not a maximum: the item always flies faster than this. `Acceleration` is a
percentage. If it is 0, the game adds the full speed of the player. `Deceleration` is the loss of speed and `Gravity` the gain of falling
speed, both in units per second². The item loses half of its speed when it hits a wall.

### Item kinds

| `Item_ID` | Item | Behavior |
|---|---|---|
| 4 | Cow of the UFO game | Walks. The beam of the UFO lifts it. |
| 51 | Cow catcher of the UFO game | Like a plain item |
| 61 | Teleporter | Like a plain item |
| 71 | Cow that tips over | Falls when the player hits it |
| 81, 82 | Bus passenger, bus stop | Unknown. No file uses them. |
| 91 | Enemy to kill | Its death adds 1 to the counter |
| 101 | Character to protect | Its death is a loss |
| 111 | Points | Contact adds `Points` to the counter |
| 115 | Flag of a slide | The player goes through it and gets `Points` seconds |
| 120 | Checkpoint ring | The player must go through the rings in order. `FinishLine`: model at the finish. |
| 121 | Collection ring | Speedway item. Counts when the player goes through it. |
| 122 to 125 | Enemy of a speedway | Speedway item. Follows `Path`. Counts when the player destroys it. |
| 126 | Lantern | Speedway item. Counts when the player burns it. |
| 127 | Racer | Opponent in a race. Follows `Path`. A hit plays `DamagedAnim`, a booster ring plays `BoostAnim`. |
| 128 | Rocket ring | Puts the pickup `Projectile_Type` (a [projectile file](33-projectiles.md)) in its center |
| 130 to 133 | Drummer | Drum 0 to 3 of the opponent |
| 134 to 137 | Drum of the player | Drum 0 to 3 |
| 150 | Climbing spider | Follows a path. Contact hurts the player. |
| others | Plain item | Only the common entries. The AI of the entity does the work. |

No file uses 51, 71, 81, 82, 101, 111 and 125.

## Speedways

A speedway has two modes. In the time attack, the player must destroy or collect all items before the time ends. In the race, the player
must finish three laps before all racers.

| Entry | Values | Description |
|---|---|---|
| `TimeAttackEntry`, `RaceEntry` | string | Entry point of the player in each mode |
| `TimeAttackTimeLimit` | number | Time in seconds |
| `TimeAttackCompleteFlag` | 2 numbers | World flag that the game sets after a won time attack |
| `GuideBall` | string | MRB file of the balls that show the way |
| `SpeedwayID` | number | Number of the speedway, from 0 |
| `SpeedwayPath` | string | Path of the camera in the menus |
| `SpeedwayItems` | section | Lines with an `Item_ID` and an icon. The icon has the nodes `colored` and `grayed`. |

## Drum game

The opponent plays a sequence of drums and the player must repeat it. Each sequence is one note longer than the one before.

| Entry | Values | Description |
|---|---|---|
| `SequenceNum`, `SequenceNum2` | number | Number of sequences in round 1 and round 2. Without `SequenceNum2`, both rounds are equal. |
| `SequenceLength_Time` | 2 numbers | Number of notes, and seconds that the player has for them, in round 1 |
| `SequenceLength_Time2` | 2 numbers | The same for round 2 |
| `DrumAnim` | string | Animation of a drummer for a hit. The entry can occur several times: the game selects one of them at random for each hit. |

## Example

From `ufo_gold.edf`, an item only of round 2:

```
Minigame
{
    Item_ID : 61
    SecondRound
    HideAtEnd
}
```

## Unknown

See [Appendix D](D-unknown.md#edf-files).
