# AGR files

An AGR file is a text file that gives names to the animation clips of a model. The AI of an entity uses these names. The
`AGRFile` entry of an [EDF file](26-edf.md) names the AGR file. The files are in the [AGR bundle](12-bundles.md). The
syntax is the same as in EDF files.

## Entries

| Keyword | Values | Description |
|---|---|---|
| `CLIP_LIBRARY` | string | Optional. MRB file that contains more clips for the model. |
| `STATE_DEFINITION` | section | One section for each animation. The keyword of the section is the animation name. |
| `STATE_GRAPH` | section | Unknown. |

### Animation section

| Keyword | Values | Description |
|---|---|---|
| `FILE_NAME` | string | `NodeName` of the `c6Clip` in the MRB file of the model or in the clip library |
| `CYCLING` | | The clip repeats (guess) |
| `INTERRUPTIBLE` | | A different animation can stop this one (guess) |
| `PRECACHE` | | The game loads the clip with the level (guess) |
| `OVERRIDE` | | Unknown |
| `CALLBACK` | section | Event in the clip. `FRAME`: time as a fraction of the clip, 0 to 1, then a second number that the game reads but does not use. `SOUND`: [sound](72-sound-users.md) ID. It can be a list in braces after `SEQUENTIAL_SOUND_LIST` (one after the other) or `RANDOM_SOUND_LIST`, up to 7 IDs; no file uses this. `FUNCTION_ID`: number. |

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
