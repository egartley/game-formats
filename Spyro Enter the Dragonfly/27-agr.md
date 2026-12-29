# AGR files

An AGR file is a text file that gives names to the animation clips of a model. The AI of an entity uses these names. The
`AGRFile` entry of an [EDF file](26-edf.md) names the AGR file. The files are in the [AGR bundle](12-bundles.md). The
syntax is the same as in EDF files.

## Entries

| Keyword | Values | Description |
|---|---|---|
| `CLIP_LIBRARY` | string | Optional. MRB file that contains more clips for the model. |
| `STATE_DEFINITION` | section | One section for each animation. The keyword of the section is the animation name. |
| `STATE_GRAPH` | section | One section for each animation: a list of names of other animations. When the animation starts, the game also loads the clips of the animations in its list. |

### Animation section

| Keyword | Values | Description |
|---|---|---|
| `FILE_NAME` | string | `NodeName` of the `c6Clip` in the MRB file of the model or in the clip library |
| `CYCLING` | | The clip repeats |
| `INTERRUPTIBLE` | | The next animation can start before the end of this one |
| `OVERRIDE` | | The animation starts immediately, also if the current one is not `INTERRUPTIBLE`. The game drops all waiting animations. |
| `NOBLEND` | | The animation starts without a blend from the one before |
| `PRECACHE` | | The game loads the clip when it loads the model, and not when the animation starts |
| `LOCKED` | | Like `PRECACHE`, and the clip stays in memory |
| `OVERLAPPING_AREA` | number | The animation plays on top of the current one, in the layer with this number |
| `CALLBACK` | section | Event in the clip. See [Callback](#callback). |

The game also knows these keywords, but no file uses them:

| Keyword | Description |
|---|---|
| `NORMALSPEED` | The clip plays at its own speed. The game ignores the speed factor of the caller. |
| `CHANGEDIR` | At its end, the clip plays in the other direction |
| `OVERLAPPING` | Like `OVERLAPPING_AREA`, in layer 0 |
| `FLUSH` | The same as `NOBLEND` |
| `LOCKTOSURFACE`, `FILTER`, `FIXEDSPEED`, `PERSISTENT` | Meaning unknown |

### Callback

| Keyword | Values | Description |
|---|---|---|
| `FRAME` | 2 numbers | Time as a fraction of the clip, 0 to 1. The game reads the second number but does not use it. |
| `SOUND` | number | [Sound](72-sound-users.md) ID |
| `FUNCTION_ID` | number | Number that the game gives to the code of the entity. The meaning is unknown. |

Instead of one ID, `SOUND` can have a list of up to 7 IDs in braces after `SEQUENTIAL_SOUND_LIST` (one after the other) or
`RANDOM_SOUND_LIST`. No file uses such a list.

## Rules

- To find the clip of an AI state: take `State_Anim` in the EDF file, find the section with this name in the AGR file, and
  take its `FILE_NAME`. Names are not case-sensitive.
- The animation manager of a clip library drives nodes of the model. Find each `ConnectedNodeIDArray` value in the MRB file
  of the model. See [Animation](50-animation.md).
- A few clip names do not exist, for example `df_fly_foward`.

## Example

A part of `b_urn.agr`, without comments:

```
STATE_DEFINITION
{
    idle { FILE_NAME "bu_Idle" PRECACHE INTERRUPTIBLE CYCLING }
    shake { FILE_NAME "bu_shake" INTERRUPTIBLE
        CALLBACK
        {
            FRAME 0.1 1.0
            SOUND 501
        }
    }
}
```

## Unknown

See [Appendix D](D-unknown.md#agr-files).
