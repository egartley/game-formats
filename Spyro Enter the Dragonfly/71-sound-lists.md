# Sound lists

A sound list is a text file that gives an ID to each sound of a CNK, with its file, volume and rate. The other files use only the
ID. A dialog list has the same format and names the voice files of one language.

- **Location:** members of the [CNK](10-cnk.md). The [world definition](14-world-definition.md) names them.

## World definition

| Keyword | Value |
|---|---|
| `SoundList:` | Name of the sound list, in quotes |
| `DialogList:` | Name of a dialog list, in quotes. One line for each language. |

Some worlds name a sound list that is not in the CNK, such as `null_soundlist.txt`. They have no sounds.

## Layout

The first token is `Version`, then a number. All files have version 4. The game also reads versions 2 and 3. `#` starts a comment that
continues to the end of the line. Comments often describe the sound. Each other row has 11 values:

```
 1       "dd.ilv"            0.70      0.00       44100     1  1  0  1  0       0    0        # Music
```

| Column | Type | Name | Description |
|---|---|---|---|
| 1 | u16 | id | ID of the sound |
| 2 | string | file | VAG or ILV file, in quotes. Upper and lower case are equal. |
| 3 | f32 | volume | 0.0 to 1.0 |
| 4 | f32 | pitch | −1.0 to 1.0. Change of the rate: 1.0 doubles it. 0 in all files. |
| 5 | s32 | rate | Sample rate in Hz |
| 6 | flag | stereo | The file is an ILV file with two channels |
| 7 | flag | stream | The game reads the sound from the disc while it plays |
| 8 | flag | loop | The sound repeats. See [Rules](#rules). |
| 9 | flag | music | The music volume setting applies |
| 10 | flag | voice | The sound is a voice: the other sounds become quieter while it plays. See [Volume of sounds](73-sound-volume.md). |
| 11 | u8 | priority | No effect. The game reports an error if it is not 0 and `stream` is 0. 0 in all files. |
| 12 | u8 | unknown_12 | 0 in all files. Not used. |

A flag is set if the value is 1. White space between columns is optional after a quote. A row can continue on the next line.

## Values

The files use these combinations of the flags:

| `stereo` | `stream` | `loop` | `music` | `voice` | Use |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 1 | 0 | Music, ILV file |
| 0 | 0 | 0 | 0 | 0 | Effect |
| 0 | 0 | 1 | 0 | 0 | Effect that loops, also the music of the loading screens |
| 0 | 0 | 1 | 0 | 1 | `luau05.vag` |
| 0 | 1 | 0 | 0 | 0 | All voices in the dialog lists |

The voices do not have the `voice` flag. The effects volume setting applies to them. See [Volume of sounds](73-sound-volume.md).

## Rules

- An ID is valid only in its CNK. The same ID can be a different sound in a different CNK.
- If an ID occurs again, the game ignores the later row. The game reads the sound list first, then one dialog list.
- A list can have up to 512 rows.
- The game ignores the rate in the VAG header. It plays a sound with the SPU2 pitch `p + trunc(p × pitch)`, where
  `p = floor(4096 × rate / 48000)`. The SPU2 pitch 4096 plays 48000 samples in each second.
- With `loop` 0, the sound driver stops the sound at the first end block, also if the file has [loop flags](70-sound.md#block-flags).
  With `loop` 1, it lets the sound continue. The file must have the loop flags. `mm01.vag` does not have them, so it plays one time.
- If a file is not in the CNK, the game reports an error and does not play the sound. Many voices are absent, most of them in the
  `uk` lists.

### Language

The game has a language code of two letters. The start value comes from the language setting of the console. The language screen of
`LANG_SEL` can change it.

| Code | Language |
|---|---|
| `us` | English. Also the start value for a console language that is not in this table. |
| `fr` | French |
| `sp` | Spanish |
| `ge` | German |
| `it` | Italian |
| `du` | Dutch |

A Japanese console sets `jp`. No file uses it.

1. Make the text `<code>.txt`, for example `fr.txt`.
2. Use the last `DialogList` of the world whose name contains this text.
3. If there is none, use the first `DialogList`. It is the `us` list in all worlds.

No code selects the `uk` lists.

The name of a voice file is `d<code><id>.vag`, for example `dfr10401.vag`. The game does not depend on this rule: it reads the name from
the list.

## Unknown

See [Appendix D](D-unknown.md#sound).

