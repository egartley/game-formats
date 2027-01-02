# Trigger values

The parameters of the most used [trigger types](23-trigger-types.md): the values 0 to 8 of a [trigger](22-triggers.md), its links, and `flags`.
Other types are in [Appendix D](D-unknown.md#triggers).

## Hashcodes in values

A value can be a number, an f32 or a hashcode. Numbers 0 in the lower 24 bits mean "none".

| Highest byte | Description |
|---|---|
| 01 | EDB file |
| 02, 03, 04, 05 | Entity, animation, script, map. 82 to 85 are local hashcodes of the map's EDB. |
| 0B | [Path](21-map-objects.md#path-80-bytes) |
| 11 | Particle |
| 1A | Sound |
| 28 | Text |
| 41, 42 | Type and subtype of a trigger |
| 44 | Objective: a bit in the saved game that the code and the scripts set and test. See Objectives and tasks. |
| 45 | Task: two bits in the saved game. See Objectives and tasks. |
| 4A | [Start point](27-levels.md#start-points) |
| 50 | What an enemy leaves behind. See Rewards. |
| 51 | Gems in a chest. See Gem groups. |
| 55 | Event in a script. See Parts of a changing scene. |
| 56 | Character of the player, see [Trigger instructions](26-trigger-instructions.md#characters) |

### Objectives and tasks

- Objective 44000000 + `n`: bit `n − 1` of a field with 512 bits. 44000000 means "none".
- Task 45000000 + `n`: the two bits `2 × (n − 1)` and `2 × (n − 1) + 1` of a field with 160 bits. `n` is from 1 to 80.
- Five objectives also set an ability: 44000001 sets the bit 1, 44000003 the bit 10, 44000025 the bit 4000, 4400009C the bit 10000 and 4400009D the bit 8000.
  If the player already has the ability, the objective counts as done.

### Gem groups

The table at 0x43E930 in the executable. An entry has 8 bytes: u8[4] number of gems with the values 1, 5, 25 and 100, and u32 value of all gems.
The code gives the index of a hashcode.

| Hashcode | Index | 1 | 5 | 25 | 100 | Value |
|---|---|---|---|---|---|---|
| 51000011 | 0 | 10 | 3 | 0 | 0 | 25 |
| 51000014 | 1 | 0 | 0 | 1 | 0 | 25 |
| 51000010 | 2 | 5 | 4 | 0 | 0 | 25 |
| 5100000F | 3 | 0 | 5 | 0 | 0 | 25 |
| 51000017 | 4 | 0 | 0 | 4 | 0 | 100 |
| 51000018 | 5 | 0 | 0 | 0 | 1 | 100 |
| 5100001B | 6 | 1 | 0 | 0 | 0 | 1 |
| 5100001C | 7 | 0 | 1 | 0 | 0 | 5 |
| 5100001D | 8 | 0 | 0 | 0 | 5 | 500 |

The object that creates the gems also gives a value, 25 for a chest. The game uses the group only if its value is the same. In all other cases, and for other hashcodes such as 5100000C, the game divides the value into gems:

- If there are 65 gems or more in the level (guess for what the code counts), it uses the largest gems that fit.
- Otherwise it repeats four steps until nothing is left: for 25 or more, one of the groups 0 to 3, each in turn; then five gems of 1, one gem of 5 and one gem of 25, each if the rest is large enough. If the rest is less than 5, it becomes gems of 1.
  If this gives more than 16 gems, it replaces small gems with larger ones.

So a chest with 5100000C gives one of the groups 0 to 3.

### Rewards

| Hashcode | Object |
|---|---|
| 50000006 | One of the others, by chance. The chances depend on the minigame. |
| 5000000E | Health, 4200005E |
| 5000000F | Better weapon, 4200004B |
| 50000010 | Smart bomb, 4200006B |
| 50000011 | Gems with the value 25 |
| 50000012 | Gems with the value 50 |
| 50000013, 14, 15, 16 | Breath: fire, electricity, ice, water |
| 50000017 | Lock-pick, 4200007C |
| 50000018 | Gems with the value 100, as one gem |
| 5000001B | Blink bomb, 4200006D |
| 5000001D | Missiles, 42000034 |
| 50000024 | Flame arrow, 42000082 |

The objects are subtypes of 41000002 in [Trigger types](23-trigger-types.md#types).

## Types

Values that are not in the tables are in the files, but their meaning is not known.

### Start point, 41000003

| Value | Description |
|---|---|
| 0 | [Start point](27-levels.md#start-points). 4A00000B and 4A000012 are places where the player starts again. The map screen shows them. |
| 1, 2 | Text and character (guess) |

### Load and unload a level, 4100005A

The trigger acts when the player goes through a flat area. The area is in the plane through `position`, turned by `rotation`.

| Subtype | Description |
|---|---|
| 4200001A | Load a level |
| 4200001B | Unload a level |
| 42000083 | Unload a level, in a lift |
| 42000084 | Load a level, in a lift |

| Value | Load | Unload |
|---|---|---|
| 0 | Width | Width |
| 1 | Height | Height |
| 2 | EDB file | EDB file |
| 3 | Start point | Map, or 05000000 |
| 4 | Map, or 05000000 | |
| Link 0 | Trigger that gives the position of the loaded level | |

The game searches the [levels](27-levels.md#levels) for the file and the map. If none has this map, such as with 05000000, it takes the first level of this file.

| Flag | Description |
|---|---|
| 1 | The area is a rectangle. Without this flag, it is an ellipse. |
| 2 | The trigger is switched off |

### Chests and vases

41000026, 41000027, 41000028, 4100002A, 4100003B, 4100018D, 4100018E.

| Value | Description |
|---|---|
| 1 | Contents, 51xxxxxx. See Gem groups. |
| 2, 3 | Angles in degrees for the direction of the contents (guess) |
| 7 | Objective that is set when the chest is open (guess) |

### Parts of a changing scene, 41000024 and 41000031

A trigger 41000031 (`MorphEnvControl`) has a script that changes a scene (guess: one time, such as a bridge that breaks). The triggers 41000024 (`MorphEnv`) are the parts of the scene.

| Trigger | Value | Description |
|---|---|---|
| 41000031 | 24 | Script of the change |
| 41000024 | 0 | 55xxxxxx: selects an event 1600001D in this script. The [event](31-script-commands.md#event-1600001d) has the models of the part for each state. |
| 41000024 | Link 0 | The trigger 41000031 |

The state of a part is 0 before the change, 1 from the `start` of its event to the end of the script, and 2 after it.

### Gems, 41000097

| Subtype | Value | Description |
|---|---|---|
| 4200000B, one gem | 0 | Entity of the gem. 0 or 02000000 is the entity 02000027. |
| 42000010, chain of gems | 0 | Path of the chain |
| 42000010, chain of gems | 1 | Entity of the gems |

### Light gems and dark gems, 4100001F and 41000020

| Value | Description |
|---|---|
| 1 | Objective that is set (guess) |
| 6 | Dark gem: script when the gem breaks. 04000000 or 0xFFFFFFFF is the script 0400003F. |
| Links | Dark gem: triggers that the gem switches (guess) |

### Dragon eggs, 41000036

The subtype is the set of the egg. There are eight sets with ten eggs each. A complete set opens an extra.

| Subtype | Set | Extra (guess) |
|---|---|---|
| 4200004D | 1 | Concept art |
| 4200004E | 2 | Model viewer |
| 4200004F | 3 | Play as Ember |
| 42000050 | 4 | Play as Flame |
| 42000051 | 5 | Minigames with Sgt. Byrd |
| 42000052 | 6 | Minigames with the turret |
| 42000053 | 7 | Minigames with Sparx |
| 42000054 | 8 | Minigames with Blinky |

The eggs of the egg thieves, 41000033, are in the set 1.

### Character, 41000034

The character runs the script of the value 26.

| Value | Description |
|---|---|
| 3 | Path. Its points are the points of the instructions. |
| Links | Targets of the instruction 63 |

| Flag | Description |
|---|---|
| 1 | Changes how the shadow is placed (guess) |
| 2 | The character has a second object, and is not shown itself |
| 4 | The character is not visible at first |
| 8 | The character follows the path (guess) |

### Monitor, 41000078

An object without a model that runs the script of the value 26. It is used for cutscenes and for things that a level must watch.

| Value | Description |
|---|---|
| 24, 25 | Model for the instructions 6A to 6D, rarely used |
| 27 | Shape. The event 7 starts when the player comes into it. |
| Links | Targets of the instruction 63 |

### Animation script in a level, 41000023

| Value | Description |
|---|---|
| 0 | Path (guess) |
| 24 | [Script](30-scripts.md) that the object plays all the time |

### Popup text, 41000116

Shows a text while the player is near.

| Value | Description |
|---|---|
| 0 | Text |
| 1, 2 | Objective. The object is not created if it is set. The value 1 is used only if the value 2 is 44000000. |
| 3, 4 | f32, distances from the trigger (guess: show and hide) |
| 5, 6 | f32, heights. Their difference is used. |
| 7 | Objective, or 44000000 (guess: set after the text) |

### Gates, 41000039

| Subtype | Value | Description |
|---|---|---|
| 42000001 | 0 | f32, distance that the gate moves |
| 42000001 | 5, 6 | Sounds. 1AF00001 is the normal sound: 1AF002C8 and 1AF002C9. |
| 4200005B | 0 | f32, distance to the player at which the gate reacts (guess) |
| 4200005B | 24 | Script that opens and closes the gate |

Flag 1 of the subtype 42000001: the gate moves up. Flag 2: it moves down.

### Switches, 41000010

| Value | Description |
|---|---|
| 0 | f32, time (guess) |
| 3 | Objective (guess) |
| 4 | Entity while the switch is off |
| 5 | Entity while the switch is on |
| Links | Triggers that the switch changes, such as gates |

### Platform on a path, 4100000A

| Value | Description |
|---|---|
| 6 | Path |

### Small animals, 41000007

| Value | Description |
|---|---|
| 0 | Path that limits the area |

### Flying birds, 41000045

| Value | Description |
|---|---|
| 0 | Path |
| 6 | f32, distance. 0.0 is 10.0. |
| 7 | Second path |
| 8 | f32. 0.0 is 3.0. |

### Ball gate of the flying levels, 41000092

| Value | Description |
|---|---|
| 3, 4 | Script and its file, when the player goes through |
| 5 | Subtype of the reward: 42000032 and 42000033 add to a counter |
| 6 | f32, amount of the reward |
| 7, 8 | Script and its file, all the time |

### Generators, 41000058 and 410000C0

| Value | Description |
|---|---|
| 0, 1 | Type and subtype of the objects that the trigger creates |
| 2, 3 | Paths for these objects, only for the type 41000058 |

### Placements on paths, 41000193

| Value | Description |
|---|---|
| 0 to 3 | Paths |
| 4 to 7 | Entity for each path |
| 8 | f32, radius. The smallest value is 0.5, without a value it is 4.0. |

### Clouds, 41000192

| Value | Description |
|---|---|
| 0 | Particle |
| 1 | Path |

### Pad for a gadget, 41000066

| Value | Description |
|---|---|
| 1 | Kind of pad: 0, 1 or 2 |
| 2, 3 | Texts |
| 6, 7 | EDB file and map |

### Sound, 410000BE

| Value | Description |
|---|---|
| 0 | [Sound bank](75-sound.md#slots), 1AE000xx |

### Shaking of the camera, 41000186

| Value | Description |
|---|---|
| 0 | f32: duration in units of 20 steps of 1/60 second |
| 1 | f32: size in units of 0.35. See [Shaking](62-cameras.md#shaking). |
