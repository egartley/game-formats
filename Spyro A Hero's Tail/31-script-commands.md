# Script commands

The commands of a [script](30-scripts.md). The commands are in the order of their start, except in a few scripts.
Numbers of types are hexadecimal without `0x`. Each command starts with `type`, `size`, `previous_size`, `group`, `start` and `length`, see
[Command](30-scripts.md#command).

## Types of commands

| Type | Size | Description |
|---|---|---|
| 2 | `28 + 16 × count + 12 × extra_count` | Animation of a skin |
| 3 | 24 | Entity |
| 4 | 24 | Another script |
| 5 | `32 + 4 × count` | Sound |
| 6 | 24 | [Particle system](44-particles.md) |
| 7 | 36 | Light |
| 8 | 24 | Map. The game creates an item without contents. Only `test_ka.edb` has it. |
| 9 | 12 | Item without contents. All files use it to change the color groups of a map. |
| A | 36 | Camera |
| B | `20 + 4 × count` | Event |
| C | 16 | Text |
| 10 | 24 | Loop |
| 11 | `9 + count`, rounded up to a multiple of 4 | Stop tracks |
| 12 | 8 | End |

The code has two more types, 1 and D. No file uses them. Type 1 changes the script itself with a controller, and type D is an item for collision.

## Layout

### Item (4 bytes)

The commands 2 to A create an item. They have these fields after the first 8 bytes. Event and text commands also have them, but the game does not use them there.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x08 | u16 | controller | Index in the controller list |
| 0x0A | u8 | track | |
| 0x0B | u8 | parent | Track of the item that this item moves with, or 0xFF |

### Animation, type 2

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x0C | u32 | name | Hashcode with which events find the item, or 0xFFFFFFFF |
| 0x10 | u8 | count | Number of ScriptAnimation |
| 0x11 | u8 | flags | See Animation flags |
| 0x12 | u8 | first | Index of the animation for the speed and the repeat |
| 0x13 | u8 | extra_count | Number of ExtraAnimation. 0 in all files. |
| 0x14 | u32 | skin_file | Hashcode of the EDB with the skin, or 0xFFFFFFFF for the file of the script |
| 0x18 | u32 | skin | Hashcode of the skin, or 0xFFFFFFFF for that of the first animation |
| 0x1C | ScriptAnimation[count] | | |
| | ExtraAnimation[extra_count] | | |

In `cs_r1a06.edb`, two commands name a skin that does not exist.

### ScriptAnimation (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | file | Hashcode of an EDB, or 0xFFFFFFFF for the file of the script |
| 0x04 | u32 | animation | Hashcode of an [animation](51-animations.md) |
| 0x08 | f32 | position | See Mixture of animations |
| 0x0C | s16 | first_frame | |
| 0x0E | s16 | last_frame | The game plays `last_frame − first_frame` frames. If this is not positive, it plays the complete animation. |

### ExtraAnimation (12 bytes)

The game uses only the weights of the [vertex sets](50-skins.md#skinsets-16-bytes) of this animation, for example for a face.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | file | Same as in ScriptAnimation |
| 0x04 | u32 | animation | |
| 0x08 | s16 | first_frame | Frame of the main animation where this one starts |
| 0x0A | s16 | last_frame | Frame of the main animation where this one ends |

### Entity, script, particle and map, types 3, 4, 6 and 8

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x0C | u32 | name | Same as in an animation |
| 0x10 | u32 | file | Hashcode of an EDB, or 0xFFFFFFFF for the file of the script |
| 0x14 | u32 | object | Hashcode of the entity, script, particle or map. 0xFFFFFFFF in two commands of `mr4_spx.edb`. |

### Sound, type 5

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x0C | u32 | name | |
| 0x10 | u32 | flags | See Sound flags |
| 0x14 | u8 | count | Number of sounds: 1, except in one command with 0 |
| 0x15 | u8 | volume | Percent. For the kind 1C, the strength of the reverb. |
| 0x16 | u8 | fade_in | Music: time to fade in the new music, in units of 0.1 seconds. See [Change of music](77-music.md#change-of-music). |
| 0x17 | u8 | fade_out | Music: time to fade out the old music |
| 0x18 | f32 | near | Distance. If `far` is 0, the game takes both distances from the [sound list](75-sound.md#sounddetail-12-bytes). |
| 0x1C | f32 | far | Distance where the sound stops |
| 0x20 | u32[count] | sounds | Hashcodes, see [Kinds of sounds](21-map-objects.md#kinds-of-sounds). 0xFFFFFFFF if there is none. |

### Light, type 7

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x0C | u32 | name | |
| 0x10 | u16 | form | 0 for a light at a position. With another value, the light has a direction (guess). 0 in all files. |
| 0x12 | u16 | angle | 180 in all files. Not used. |
| 0x14 | u32 | flags | 0 in all files |
| 0x18 | u8[4] | color | Red, green, blue and alpha. 255 is 1.0. |
| 0x1C | f32 | near | Distance (guess) |
| 0x20 | f32 | far | Distance where the light ends (guess). Channel 2000 replaces it. |

### Camera, type A

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x0C | u32 | name | |
| 0x10 | u32 | zero | 0 |
| 0x14 | f32 | film_width | Width of the picture at the distance `focal_length`. The ratio of width and height is 4:3, except in two commands. |
| 0x18 | f32 | film_height | Height of the picture at the same distance |
| 0x1C | f32 | focal_length | |
| 0x20 | f32 | ratio | 1.0 in all files |

The channels 4000 and 8000 of the controller replace these values. The camera looks along its z axis.
Its vertical angle is `2 × atan(film_height / (2 × focal_length))`.

### Event, type B

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x08 | u32 | | The same as in Item |
| 0x0C | u32 | event | See Events |
| 0x10 | u16 | count | Number of parameters: 8 or 0 |
| 0x12 | u16 | flags | If bit 0 is 1, the object gets the event in each update from `start` to `start + length − 1`. Otherwise it gets it one time. |
| 0x14 | u32[count] | parameters | The meaning depends on the event. 0 for most events. |

### Text, type C

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x08 | u32 | | The same as in Item |
| 0x0C | u32 | text | Hashcode of a [text](72-text.md). Its highest byte is 28. |

The game shows the text with the time `length − 120`, if `length` is less than 3000. The text 28000049 only prepares the text box (guess). One command has 0xFFFFFFFF.

### Loop, type 10

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x08 | u32 | minus_one | 0xFFFFFFFF |
| 0x0C | u8 | kind | If the value is 3, the code of the object decides if the script repeats. 1 in all files. |
| 0x0D | u8 | counter | Index of a counter |
| 0x0E | u16 | zero | 0 |
| 0x10 | u32 | times | Number of jumps, or 0xFFFFFFFF for no limit. 0xFFFFFFFF in all files. |
| 0x14 | u32 | frame | The script continues at this frame |

`length` has no purpose here. In an object with an animation set, the script always jumps.

### Stop tracks, type 11

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x08 | u8 | count | Number of tracks |
| 0x09 | u8[count] | tracks | The items in these tracks disappear |

`length` has no purpose here (guess).

### End, type 12

It has only the first 8 bytes. `start` is the duration of the script. `length` is the same, except in some scripts, where it is different.

## Values

### Animation flags

| Flag | Description |
|---|---|
| 1 | The game does not mix two animations. It uses only one of them. |
| 2, 4, 8 | The movement of the animation in x, y and z moves the item. Without these flags, the item does not move. An object with an animation set uses the flags of the animation itself. No file uses 2, 4 and 8. |

### Sound flags

Only the known flags are in this table.

| Flag | Description |
|---|---|
| 20 | The sound follows its position, and continues as long as the item exists |
| 100 | The sound stops when the script stops |
| 8000 | The game selects one of the sounds at random |
| 10000 | Music: the old and the new music fade at the same time |

### Events

The code of the object that plays the script decides what an event does. So the same event can have different effects for two objects.
These events have parameters, or an effect that is known:

| Event | Parameters | Description |
|---|---|---|
| FFFFFFFF | | The script has ended. The game sends it itself. |
| 16000004 | | In a cutscene: the end of the script, like FFFFFFFF. Characters use it for the end of an action (guess). |
| 1600001D | u32[8] | Models of a part of a changing scene. See Event 1600001D. |
| 1600001F | f32[4] | Shakes the camera and the controller: time of one cycle, size, duration, start angle. See [Shaking](62-cameras.md#shaking). |
| 16000035, 16000036 | 2 × u32 | Changes the entity of an item: the `name` of the item, and a hashcode of an entity. 16000035 and 16000036 are opposites (guess: hide and show). |
| 1600003D, 1600003E | | Takes the control of Spyro from the player, and gives it back (guess) |
| 1600003F | u32, f32 | What the camera does after the cutscene. See [End of a cutscene](62-cameras.md#end-of-a-cutscene). |
| 16000041 | u32 | Bit 0 hides or shows Spyro. With bit 1, the event is also for Sparx (guess). |
| 16000042 | u32 | Bit 0 hides or shows Sparx (guess) |
| 16000043 | u32 | Bit 0 hides or shows the object that started the cutscene (guess) |
| 16000046 | 2 × u32, f32[6] | Plays a sound or effect at a point of the body, and shakes the camera and the controller |
| 1600004F, 16000050 | | The screen becomes dark or visible again in `length` frames (guess) |
| 16000053 | 3 × u32 | Goes to another level: file, start point and kind |
| 16000054 | 3 × u32 | Moves Spyro to a start point: start point, file and map |
| 16000055, 16000056 | u32[8] | Changes up to eight placements with a hashcode. 16000055 and 16000056 are opposites (guess: hide and show). |
| 1600005E | 3 × u32 | The same parameters as 16000054, for the start point of the cutscene |
| 16000061 | u32, u32[7] | Loads or releases up to seven files: flags, then the hashcodes of the files |

See [Appendix D](D-unknown.md#scripts) for the other events.

### Event 1600001D

A trigger [41000024](24-trigger-values.md#parts-of-a-changing-scene-41000024-and-41000031) finds the event with the first parameter. The object of the script does nothing with it.

| Parameter | Description |
|---|---|
| 0 | 55xxxxxx, or 0xFFFFFFFF |
| 1 | 0 in all files |
| 2 | Entity or script before the change |
| 3 | Entity or script after the change |
| 4 | Entity or script during the change |
| 5 | The code stores it, but no state that uses it was found |
| 6, 7 | The same as 2 and 3. They replace these, if they are not 0 or 0xFFFFFFFF. |

## Rules

### Mixture of animations

An item with more than one ScriptAnimation has a value, for example for its speed. The code of the object sets it. `position` increases from one animation to the next.
The game takes the last animation with a `position` that is not larger than the value, and the next one, and mixes them linearly.
In this way, a walk becomes a run without a jump. Two commands do not have this order.

### Speed of an animation

The item has the time of the script in frames. If the `rate` of the script and of the animation differ, the game multiplies the time with
`rate of the animation / rate of the script`.

## Unknown

See [Appendix D](D-unknown.md#scripts).
