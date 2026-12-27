# Gems, containers and eggs

The [object data](55-objects.md#object-data) of the objects that give something to the player, and of the objects that belong to them.
The classes are in [Appendix E](E-classes.md). All fields that are not in the tables are 0 in the file or not read.

## Layout

"Object" in a table means an s32 object number of the same scene.

### Gem (24 bytes)

Spyro 1: classes 83 to 87. Spyro 2 and 3: class 1. Only the start angle of the wobble has a value in the file.

| Spyro 1 | Spyro 2 | Spyro 3 | Type | Name | Description |
|---|---|---|---|---|---|
| 0x00 | 0x00 | | s32[3] | velocity | While the gem falls |
| | | 0x04 | s16[3] | velocity | While the gem falls |
| 0x0E | 0x13 | 0x11 | u8 | support | 0: the ground does not move. 1: the gem follows the ground. 2: it stays on one triangle |
| 0x10 | 0x14 | 0x12 | u8 | bounces | |
| 0x13 | 0x12 | 0x10 | u8 | phase | Start angle of the wobble, 256 is one turn |
| 0x14 | 0x15 | 0x13 | u8 | sparkle | Number of the light effect. 0xFF: none |

### Containers

A container has its content in the field [content](55-objects.md#content). More gems can be in [spawn points](#spawn-point).
All containers that shake when Spyro hits them start with the same fields. All are 0 in the file, with the exceptions of `follow` and `shake`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | time | Time since the hit |
| 0x04 | s32[2] | angles | Angles before the hit |
| 0x0C | s32 | z | Height before the hit |
| 0x10 | s32 | follow | 1: the container follows ground that moves |
| 0x14 | s32 | glow | |
| 0x18 | u32 | shake | Spyro 2 and 3: offset of the [shake table](#shake-table) |

Fields of single classes:

| Game | Class | Offset | Type | Name | Description |
|---|---|---|---|---|---|
| 1 | 194 | 0x00 | s32 | | 0, 1 or 2. The code does not use it |
| 1 | 194 | 0x04 | s32 | follow | The same as above |
| 1 | 421 | 0x14 | s32 | follow | The same as above |
| 2, 3 | 200 | 0x00 | s32 | follow | The same as above |
| 1 | 174 | 0x00 | object | key | The key (class 173) that opens the chest |
| 3 | 205 | 0x1C | object | key | The key (class 212) that opens the chest |
| 1 | 299 | 0x00 | s32 | bonus | Seconds that the timer gets: 2 or 3. It also selects the number that appears, class 344 + `bonus` |
| 1 | 299 | 0x04 | s32 | kind | Which counter of the speedway it adds to |
| 1 | 299 | 0x08 | s32 | | 128. The code does not use it |
| 2, 3 | 207 | 0x1C | u32 | shake | Offset of the shake table |
| 2, 3 | 206 | 0x00 | u32 | places | Offset of the [places](#places) |
| 2 | 209 | 0x00 | object | shield | −1, or an object. Flames break the container only while the `state` of that object is 0 |
| 3 | 72 | 0x10 | u32 | shake | Offset of the shake table. The code does not use it |

### Spawn point

An invisible object for a gem that comes out of another object: a container with more than one gem, or a boss. Its `content` is the gem.

| Spyro 1 | Spyro 2, 3 | Type | Name | Description |
|---|---|---|---|---|
| 0x00 | 0x00 | object | owner | The gem appears when this object is gone |
| 0x04 | 0x04 | s32[3] | position | 0 or old values in the file. The game uses it for the start of the flight |
| 0x18 | | s32 | from_owner | 1: the gem flies from the owner to the spawn point. 0: it starts at the place of the owner |
| 0x24 | | s32 | no_ground | 1: the game does not look for the ground |
| | 0x14 | u32 | counter | Offset of a u32 that all spawn points of the owner use. It gives the order of the gems |

In Spyro 2 and Spyro 3, `counter` is behind the data of one of these spawn points, which then has 28 bytes.

### Rocket (Spyro 1, class 402)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | object | target | The safe (class 401) that explodes |
| 0x14 | u32 | path | Offset of a [path](#path) |
| 0x18 | s32 | start | 1: turn to the second point of the path at the start |

### Egg thief (Spyro 1, class 33)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | path | Offset of a [path](#path) |
| 0x08 | s32 | behavior | 0 to 6. See Values |
| 0x2C | s32 | range | × 1024 position units |
| 0x34 | s32 | see | Not 0: the thief starts to run only when he sees Spyro |
| 0x44 | Box | area | Only for `behavior` 4 |

### Egg (Spyro 3, class 132)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | number | 0 to 5, the number of the egg in the level. It selects the [character](27-characters.md) |
| 0x06 | s16 | angle | −1: the angle of the object |
| 0x14 | s16 | sound | −1 |
| 0x16 | s16 | any_angle | 1: Spyro does not have to stand in front of the egg |

### Life container (Spyro 2 and 3, class 563)

The code makes the object with the extra life (class 211). Spyro 2 has one field: 0x08, object. −1, or an object that adds an effect to
the extra life while its `state` is not 0.

### Prizes of Super Bonus Round (Spyro 3)

In entry 170, some objects give gems that are not in a `content` field or a spawn point. The amount is in their object data.

| Class | Object | Offset of the number | Offset of the gems (s32) | Gems |
|---|---|---|---|---|
| 517 | Thief in a whirlwind | 0x30 | 0x34 | 5 × 150 |
| 224 | UFO | 0x30 | 0x34 | 7 × 175 |
| 40 | Submarine | 0x68 | 0x6C | 7 × 175 |
| 117 | Hunter, for the win of the race | | 0x1CC | 1250 |

The number (s32) is unique for each object of the class. It selects the flag that saves that Spyro has the prize.

### Respawner

Spyro 1: class 323. Spyro 2: class 3. Spyro 3: class 1002. It brings back the small animals that give butterflies.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | class | Class of the animals. −1: none |
| 0x04 | s32 | timer | |
| 0x08 | s32 | interval | 300, once 200. When the time is over, an animal more than 0x6000 position units from Spyro comes back |

### Path

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | count | Number of points |
| 0x01 | u8 | current | The next point |
| 0x06 | s16 | direction | 1 or −1: step from point to point |
| 0x08 | s32[4][count] | points | x, y, z and a value for the class |

### Places

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | count | Number of points |
| 0x02 | s16 | current | |
| 0x0C | u32 | points | Spyro 3 only: offset of the points |
| 0x0C, 0x10 | s32[4][count] | | Spyro 2, Spyro 3: x, y, z, 0 for each point. Two points for each place |

### Box

`s32 x, y, z, half_length, half_width, angle`. A point is inside if its distance along both axes of the box is less than the half size. 256 units of the angle
are one turn. The height does not matter.

### Shake table

32 pairs of s8: the change of the first two angles, one pair for two frames. All levels have the same table. The object also moves up
by (|first| + |second|) × 6 position units, 8 for the heavy chests of Spyro 1.

### Tables in the executable

| Table | Spyro 1 | Spyro 2 | Spyro 3 |
|---|---|---|---|
| Gems of each level | 0x8006F438, u16 | 0x800647F4, u8, × 100 | 0x80066F54, u8, × 100 |
| Orbs of each level | | 0x80064834, u8 | |
| Eggs of each level | | | 0x80066F7C, u8 |
| Limits for each egg | | | 0x80066BDC, 6 records of 3 bytes for each level |

The order is that of the [entries of the levels](11-wad.md#entry-numbers), first the homeworld, without gaps.

Limits for an egg: `u8 kind_and_place, u8 low, u8 high`. The lower 4 bits are the number of the sublevel, 0 for the main level.

## Values

### Hits

The game sets bits in the object field `hits`, and the code of the class tests them.

| Bit | Attack |
|---|---|
| 10000 | Flame |
| 20000 | Charge |
| 40000 | Spyro 3: added to 20000 for the fast charge |
| 80000 | Spyro 1: explosion, superflame, fast charge. Spyro 3: Spyro comes down on the object |

| Container | Breaks with |
|---|---|
| Spyro 1: 194, 329, 421 | Flame, charge, 80000 |
| Spyro 1: 195 | Charge, 80000 |
| Spyro 1: 401 | 80000 |
| Spyro 1: 174 | The key, 80000 |
| Spyro 1: 390 | Flames until the fan is fast enough, 80000 |
| Spyro 1: 312 | A flame lights it, then it explodes. Charge and 80000 break it |
| Spyro 2, 3: 200 | Any hit |
| Spyro 2, 3: 201 | Charge, 40000, 100000 |
| Spyro 2, 3: 202 | 80000, 40000, 100000 |
| Spyro 2, 3: 203 | 40000, 100000 |
| Spyro 2, 3: 207 | A flame lights it, then it explodes. Charge and 80000 break it at once |
| Spyro 2: 209 | Charge, 80000. Flame: see `shield` |
| Spyro 3: 209 | Flame, charge, 80000, 100000 |

### Behavior of the egg thief

| Value | Description |
|---|---|
| 0 | Stands. Runs when Spyro is closer than 0x1C00 |
| 1 | Runs around the first point of the path, 0x1800 from it, and stays on the other side when Spyro comes closer than 0x3000. If Spyro chases it for 30 steps, it runs across |
| 2 | Waits, and runs when Spyro is close |
| 3 | Runs away along the path if Spyro is closer than `range` |
| 4 | Runs when Spyro is in `area` |
| 5 | Runs around a place |
| 6 | Stands and turns to Spyro. It never runs |

### Kind of an egg

Upper 4 bits of `kind_and_place`.

| Value | Description |
|---|---|
| 1 | The counter is the time in this part of the level: 1 for each 900 frames |
| 2 | The counter is the number of tries. The code of the level adds 1 at an event that it selects: the start of the task, or a failure |
| 3 | No counter |

The game compares the counter with `low` and `high` and changes a score from −40 to 30, which starts at 0. The score gives the
[difficulty](55-objects.md#difficulty): −20 and below = hard, −19 to 10 = normal, 11 and above = easy.

| Counter | When | Score |
|---|---|---|
| Below `low` | Spyro gets the egg | −10 |
| `low` to `high` | Spyro gets the egg | 5 closer to 0. Not for egg 0 |
| Above `high` | At once | +10, and the difficulty is easy until he gets the egg |

## Rules

- The gems of a level are the values of all loose gems, all `content` fields and all spawn points. In Spyro 3 the sublevels count for the level.
  In entry 170 of Spyro 3, the [prizes](#prizes-of-super-bonus-round-spyro-3) are added: 550 + 4450 = 5000.
  The sum is equal to the table of the game in all levels with gems.
- A prize falls out as gems of 25, 10, 5, 2 and 1. The game adds the full prize to the total when the last gem falls out,
  or at the end of the explosion. The gems of a prize do not count when Spyro takes them.
- In Spyro 1, a loose gem can have a gem in its `content` field. It does not count.
- Class 206 does not break until the last place. Before that, each hit moves it to the next place.
- The speedways have no gem objects.
- The table of eggs gives 5 for entry 152 of Spyro 3, but the level has 6 [characters](27-characters.md). In all other levels both are equal.
- The number of an egg is unique in its level. Not all eggs are objects in the file: the code of other objects makes the others.

## Example

Spyro 1, entry 13: chest 174 has `key` = 0x1A. Object 26 is the key, class 173. The gems of the entry are 192, and 8 in spawn points: 200.
