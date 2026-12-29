# Conversation scripts

A conversation script is a text file (`.scr`) that controls a conversation: texts, choices, camera, gifts and world flags.
The section `Conversation_Control` of an [AI state](32-ai-actions.md#conversations) names it. The script files are members of the
[CNK archive](10-cnk.md), not of a bundle.

`#` starts a comment. Keywords are not case-sensitive. The commas between numbers are optional.

`demo1.scr` to `demo4.scr` are not conversation scripts. They are binary files.

## Layout

A script has header entries, then up to 25 `Branch` sections. The conversation starts with the first branch in the file.

### Header

A header entry with a value has a colon after the keyword.

| Keyword | Values | Default | Description |
|---|---|---|---|
| `Name` | string ID | 180 | Name of the character |
| `Grab` | | | The conversation starts at once |
| `Wait` | | | The conversation starts when the player presses the button |
| `Prompt` | string ID | 181 | Text that tells the player to press the button |
| `PromptHeight` | number | 250 | Height of the prompt above the character |
| `FaceHeight` | number | 100 | Height above the position of the character of the point that the player looks at |
| `SpeakAnim` | number | 0 | Animation of the character while the sound of its text plays |
| `WalkAnim` | number | 0 | Animation of the character while the player walks to it |
| `IdleAnim` | number | 0 | Animation of the character at other times |
| `InitAnim` | number | `IdleAnim` | Animation of the character when the level starts |
| `WalkSpeed` | number | 200 | Speed of the player on the way to the start point |
| `WalkToStart`, `WalkToPoint` | 3 numbers | | The player goes to this world position first |
| `WalkToRelative` | 3 numbers | | The same, relative to the character |
| `WalkToNone` | | yes | The player only turns to the character |
| `NonInterruptible` | | | The player cannot stop the conversation |
| `ReverseTab` | | | The tabs of the text box change sides: the tab of the character is where the tab of the player normally is |
| `InventoryItem` | world flag | | Item that the player gives away at the start |
| `Field` | number, section | | [Number in a text](#fields) |
| `Branch` | number, section | | [Part of the conversation](#branch) |
| `Verbose` | | | For tests. No file uses it. |

If a script has neither `Grab` nor `Wait`, the conversation does not start by itself.

### Branch

A branch has a number and a list of statements. The game does them in file order.

| Keyword | Values | Description |
|---|---|---|
| `Say`, `Player`, `Sparx` | string ID | A text of the character, the player or Sparx. The game waits for the button. |
| `ChoiceSay` | string ID | Text of a question. The game shows it at the end of the branch, see [Rules](#rules). |
| `Choice` | section | String ID of an answer and the number of its next branch. Up to 4. |
| `Condition` | section | [Test](#condition) that selects the next branch |
| `Branch` | number | Goes to this branch |
| `Anim` | number | Animation of the character |
| `Hide`, `Show` | | Hides the character after its animation, or shows it |
| `Pause` | seconds | Waits |
| `PlaySound` | [sound](72-sound-users.md) ID | Plays the sound. No file uses it. |
| `Give`, `Take` | word, value | `Gems` or `Dragonflies` and a number. `Give` also has `Projectile` and a name. `Take Dragonflies` has no effect. |
| `GiveEDF`, `SellEDF` | string | Gives an item. `SellEDF` also takes gems. |
| `WorldFlagOn`, `WorldFlagOff` | [world flag](30-ai-states.md#world-flag) | Sets the flag on or off |
| `FlagOn`, `FlagOff` | 0 to 15 | Sets a flag of this conversation |
| `LevelFlagOn`, `LevelFlagOff` | number | No effect |
| `Move`, `MoveRel`, `MovePRel`, `MoveSRel` | word, 6 numbers | Moves an object smoothly. See [Positions](#positions). |
| `Snap`, `SnapRel`, `SnapPRel`, `SnapSRel` | word, 6 numbers | Puts an object at the position at once |
| `CameraSpline` | `Single`, speed, string | The camera follows a path. `Dual` has a second path for the point that the camera looks at. |
| `PlayerSpline` | speed, string | The player follows a path |
| `CameraFollow` | word, 6 numbers | The camera moves with an object. `Off` stops this. |
| `CameraTrack` | word | The camera looks at an object. `Off` stops this. |
| `CameraRange` | number | Distance in units from the goal at which a camera movement is complete. The minimum is 10. No file uses it. |
| `CameraView` | | Puts the camera beside the character and the player, at twice the distance between them. It looks at the point between them, 100 units higher. No file uses it. |
| `NonInterruptible` | | The player cannot stop this branch |
| `NoLook` | | The player and the camera do not turn to the character |
| `FadeDown`, `FadeUp` | | Fades the picture out, or in |
| `AISpawnAndSwap` | | The conversation continues with the entity that `Spawn_Control` created |
| `DontReleaseZombie` | | The player and the camera stay under the control of the script at the end |
| `LoadLevel` | 2 strings | Loads a level. The game replaces the last three letters of both names with `TXT`. |

### Positions

The object is `Self`, `Player`, `Sparx` or `Camera`. The first three numbers are its position. The last three are the point
that it looks at.

| Suffix | Both positions are relative to |
|---|---|
| none | The world |
| `Rel` | The character |
| `PRel` | The player |
| `SRel` | Sparx |

A relative position uses the axes of the object that it is relative to. If there is no Sparx, the game skips `MoveSRel`.

### Condition

| Keyword | Values | Passes if |
|---|---|---|
| `Gems`, `Dragonflies` | number | The player has at least this number |
| `Points` | number | At least this number of points |
| `Visits` | number | The conversation ended at least this number of times |
| `WorldFlagOn` | world flag | The flag is on |
| `FlagOn` | 0 to 15 | The flag of the conversation is on |
| `WorldFlagCount`, `FlagCount` | number | Exactly this number of the flags is on. Without it, all must be on. |
| `SuccessBranch`, `FailBranch` | number | Not a test. The next branch. |

All entries must pass. A condition can have up to 5 tests. `WorldFlagOff` and `FlagOff` are not permitted here.

### Fields

`Field 0 { 200 minus Gems }` calculates a number that a text can show. It has a value, and optionally `plus`, `minus`,
`times` or `divide` and a second value. A value is a number, `Visits`, `Gems`, `Points`, `Dragonflies`, `GreenDFlies` or
`Special`. A script can have up to 10 fields. In a text, `\F` and the number of the
field mark the place, for example `\F0`.

## Rules

- **End of a branch.** After the last statement, the game does the first of these that applies: it shows `ChoiceSay` with the
  choices, it tests the `Condition`, or it ends the conversation. The position of `Condition` in the branch has no effect.
- A next branch that does not exist ends the conversation. If two branches have the same number, the game uses the first one.
- **Stop.** The player can stop a conversation with a button while a text is visible, if `NonInterruptible` does not
  prevent it.

## Example

A part of `dd_moneybags.scr`, without comments and empty lines:

```
Grab
Name :	436
SpeakAnim: 2
WalkToRelative:  0.0, 0.0, 450.0
Branch 2
{
	NonInterruptible
	SnapRel Camera		350.0, 150.0, 500.0		0.0, 150.0, 0.0
	Say	437
	Condition
	{
		Gems 200
		FailBranch 3
		SuccessBranch 4
	}
}
Branch 3
{
	Say	442
}
```

The camera jumps to a position beside the character, and the character says string 437. If the player has 200 gems or more, branch 4
is next. If not, the character says string 442, and the conversation ends.

## Unknown

See [Appendix D](D-unknown.md#ai-states).
