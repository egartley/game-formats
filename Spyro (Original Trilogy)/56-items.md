# Gems, containers and eggs

This page describes the [moby data](55-mobys.md#moby-data) of the mobys that give something to the player, and of the mobys that belong to them.
The classes are in [Appendix E](E-classes.md). All fields that are not in the tables are 0 in the file or not read.
A step is one step of the game, normally 1/30 second.

## Layout

"Moby" in a table means an s32 moby number of the same scene.

### Gem (24 bytes)

S1: classes 83 to 87. S2 and S3: class 1. `phase` has a value in the file, and `support` in a few gems. `sparkle` is 0 in S1 and 0xFF in S2 and S3. The other fields are 0.

| S1 | S2 | S3 | Type | Name | Description |
|---|---|---|---|---|---|
| 0x00 | 0x00 | | s32[3] | velocity | Velocity in x, y, z while the gem falls |
| | | 0x04 | s16[3] | velocity | The same |
| 0x0E | 0x13 | 0x11 | u8 | support | What the gem does when the ground below it moves. See [Support of a gem](#support-of-a-gem) |
| 0x10 | 0x14 | 0x12 | u8 | bounces | Number of times that the gem must still bounce before it can lie still. In S2 it is 3 or 0 when the gem comes out of a container |
| 0x13 | 0x12 | 0x10 | u8 | phase | Start angle of the wobble, 256 units are one turn |
| 0x14 | 0x15 | 0x13 | u8 | sparkle | Number of the light effect on the gem, or 0xFF if there is none |

### Containers

A container has its content in the field [content](55-mobys.md#content). More gems can be in [spawn points](#spawn-point).
All containers that shake when Spyro hits them start with the same fields. All are 0 in the file, with the exceptions of `follow` and `shake`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | time | Time since the hit in 1/60 second. The container shakes until it is 64 |
| 0x04 | s32[2] | angles | The first two angles of the moby before the hit |
| 0x0C | s32 | z | z of the moby before the hit |
| 0x10 | s32 | follow | 1 if the container follows ground that moves, else 0 |
| 0x14 | s32 | glow | How much the container glows from the heat of a flame. The game makes the color of the moby from it |
| 0x18 | u32 | shake | S2 and S3: offset of the [shake table](#shake-table) |

Fields of single classes:

| Game | Class | Offset | Type | Name | Description |
|---|---|---|---|---|---|
| S1 | 194 | 0x00 | s32 | | 0, 1 or 2. The code does not use it |
| S1 | 194 | 0x04 | s32 | follow | The same as above |
| S1 | 421 | 0x14 | s32 | follow | The same as above |
| S2, S3 | 200 | 0x00 | s32 | follow | The same as above |
| S1 | 174 | 0x00 | moby | key | The key (class 173) that opens the chest |
| S3 | 205 | 0x1C | moby | key | The key (class 212) that opens the chest |
| S1 | 299 | 0x00 | s32 | bonus | Seconds that the timer gets: 2 or 3. It also selects the number that appears, class 344 + `bonus` |
| S1 | 299 | 0x04 | s32 | kind | Which counter of the speedway it adds to |
| S1 | 299 | 0x08 | s32 | | 128. The code does not use it |
| S2, S3 | 207 | 0x1C | u32 | shake | Offset of the shake table |
| S2, S3 | 206 | 0x00 | u32 | places | Offset of the [places](#places) |
| S2 | 209 | 0x00 | moby | shield | A moby. Flames break the container only while the `state` of that moby is 0. If it is −1, flames do not break the container |
| S3 | 72 | 0x10 | u32 | shake | Offset of the shake table. The code does not use it |

### Spawn point

An invisible moby for a gem that comes out of another moby: a container with more than one gem, or a boss. Its `content` is the gem.

| S1 | S2, S3 | Type | Name | Description |
|---|---|---|---|---|
| 0x00 | 0x00 | moby | owner | The gem appears when this moby is gone |
| 0x04 | 0x04 | s32[3] | position | 0 or old values in the file. The game uses it for the start of the flight |
| 0x18 | | s32 | from_owner | 1 if the gem flies from the owner to the spawn point, 0 if it starts at the place of the owner |
| 0x24 | | s32 | no_ground | 1 if the game does not look for the ground below the gem, else 0 |
| | 0x14 | u32 | counter | Offset of a u32 that all spawn points of the owner use. It gives the order of the gems |

In S2 and S3, `counter` is behind the data of one of these spawn points, which then has 28 bytes.

### Rocket (S1, class 402)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | moby | target | The safe (class 401) that explodes |
| 0x14 | u32 | path | Offset of a [path](#path) |
| 0x18 | s32 | start | 1 in the file. The rocket then turns to the second point of the path in the first step, and the code sets the field to 2 |

### Egg thief (S1, class 33)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | path | Offset of a [path](#path) |
| 0x08 | s32 | behavior | 0 to 6. See [Behavior of the egg thief](#behavior-of-the-egg-thief) |
| 0x14 | s32 | speed | Only for `behavior` 5: speed on the circle, in position units for each step. In the others it is 0 in the file |
| 0x2C | s32 | range | Only for `behavior` 3: `range` × 1024 is a distance in position units |
| 0x34 | s32 | see | Only for `behavior` 3: 1 if the thief starts to run only when he sees Spyro, else 0 |
| 0x44 | Box | area | Only for `behavior` 4 |

### Egg (S3, class 132)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | number | 0 to 5, the number of the egg in the level. It selects the [character](27-characters.md) |
| 0x06 | s16 | angle | Angle of the fairy (class 272) that the code makes after the egg. If it is −1, the game uses angle 2 of the moby |
| 0x14 | s16 | sound | −1 in the file. Number of the sound that the egg plays, or −1 if there is none |
| 0x16 | s16 | any_angle | 1 if Spyro can open the egg from all sides, 0 if he must stand in front of it |

### Life container (S2 and S3, class 563)

The code makes the moby with the extra life (class 211). S2 has one field: 0x08, moby. −1, or a moby that adds an effect to
the extra life while its `state` is not 0.

### Prizes of Super Bonus Round (S3)

In entry 170, some mobys give gems that are not in a `content` field or a spawn point. The amount is in their moby data.

| Class | Moby | Offset of the number | Offset of the gems (s32) | Gems |
|---|---|---|---|---|
| 517 | Thief in a whirlwind | 0x30 | 0x34 | 5 × 150 |
| 224 | UFO | 0x30 | 0x34 | 7 × 175 |
| 40 | Submarine | 0x68 | 0x6C | 7 × 175 |
| 117 | Hunter, for the win of the race | | 0x1CC | 1250 |

The number (s32) is unique for each moby of the class. It selects the flag that saves that Spyro has the prize.

### Respawner

S1: class 323. S2: class 3. S3: class 1002. It brings back the small animals that give butterflies.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | class | Class of the animals, or −1 if there are none |
| 0x04 | s32 | timer | 0 in the file. Time until the next try, in 1/60 second |
| 0x08 | s32 | interval | Start value of `timer`: 300 (5 seconds), in one moby 200 |

When `timer` is 0, the game looks for animals of this class that are gone and whose start place is more than 0x6000 position units from Spyro.
In S1 all of them come back. In S2 and S3 only the first one comes back.

### Path

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | count | Number of points |
| 0x01 | u8 | current | The next point |
| 0x06 | s16 | direction | 1 or −1. The game adds it to `current` at each point |
| 0x08 | s32[4][count] | points | x, y, z and a value for the class. For the egg thief with `behavior` 3 or 4 the value is his speed, if it is more than 0 |

### Places

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | count | Number of points. It is 2 × the number of places |
| 0x02 | s16 | current | Index of the next point. The code sets it to 0 at the start and adds 2 at each place |
| 0x0C | u32 | points | S3 only: offset of the points |
| 0x0C, 0x10 | s32[4][count] | | S2, S3: x, y, z, 0 for each point. The first point of a place is for the moby, the second one is for the camera |

### Box

`s32 x, y, z, half_length, half_width, angle`. A point is inside if its distance along both axes of the box is less than the half size. 256 units of the angle
are one turn. The height does not matter.

### Shake table

32 pairs of s8: the change of the first two angles of the moby. Each pair is for 2/60 second. S1 has one table in the executable. The tables of all levels of
S2 and S3 are equal to it. The moby also moves up
by (|first| + |second|) × 6 position units. For the chests 174 and 401 of S1 the factor is 8.

### Tables in the executable

| Table | S1 | S2 | S3 |
|---|---|---|---|
| Gems of each level | 0x8006F438, u16 | 0x800647F4, u8, × 100 | 0x80066F54, u8, × 100 |
| Orbs of each level | | 0x80064834, u8 | |
| Eggs of each level | | | 0x80066F7C, u8 |
| Limits for each egg | | | 0x80066BDC, 6 records of 3 bytes for each level |

The order is that of the [entries of the levels](11-wad.md#entry-numbers), first the homeworld, without gaps.

Limits for an egg: `u8 kind_and_place, u8 low, u8 high`. The lower 4 bits are the number of the sublevel, or 0 for the main level.

## Values

### Support of a gem

| Value | Description |
|---|---|
| 0 | The gem does not follow the ground |
| 1 | The gem keeps its height above the ground below it |
| 2 | The gem stays at the center of one triangle of the ground |
| 3 | The game looks for the triangle below the gem, then it sets 2. In S1 a few gems have this value in the file |

### Hits

The game sets bits in the moby field `hits`, and the code of the class tests them.

| Bit | Attack |
|---|---|
| 10000 | Flame |
| 20000 | Charge |
| 40000 | S1: a hit from another moby, for example a shot (classes 104, 494) or the explosion of class 312. S2, S3: the fast charge, together with 20000 |
| 80000 | S1: explosion, superflame, fast charge. S2, S3: Spyro comes down on the moby |
| 100000 | S2, S3: a hit from another moby, for example the wave of an explosion (class 994 of S3) |
| 800000 to 10000000 | S2, S3: hits from the mobys of some classes. Only a few classes test these bits |

| Container | Breaks with |
|---|---|
| S1: 194, 329, 421 | Flame, charge, 80000 |
| S1: 195 | Charge, 80000 |
| S1: 401 | 80000 |
| S1: 174 | The key, 80000 |
| S1: 390 | Flames until the fan is fast enough, 80000 |
| S1: 312 | A flame lights it, then it explodes. With 40000 the time until then is shorter. Charge and 80000 break it at once |
| S2, S3: 200 | Any hit |
| S2, S3: 201 | Charge, 40000, 100000. S3 also: 800000, 2000000, 4000000, 10000000 |
| S2, S3: 202 | 80000, 40000, 100000. S3 also: 4000000 |
| S2, S3: 203 | 40000, 100000. S3 also: 4000000 |
| S3: 201, 203 | Also 80000 while the player is Sheila |
| S2, S3: 207 | A flame lights it, then it explodes. Charge and 80000 break it at once |
| S2: 209 | Charge, 80000. Flame: see `shield` |
| S3: 209 | Flame, charge, 80000, 100000, 10000000 |

### Behavior of the egg thief

All distances are in position units.

| Value | Description |
|---|---|
| 0 | He stands and turns to Spyro. When Spyro is closer than 0x1C00, he runs along the path |
| 1 | He runs around the first point of the path, 0x1800 from it, and stays on the other side when Spyro comes closer than 0x3000. If Spyro chases him for 30 steps, he runs across |
| 2 | He stands and turns to Spyro. When Spyro is closer than 0x1C00, he runs along the path. When Spyro is closer than 0x1800 to the seventh point of the path, the game puts the thief at the first point |
| 3 | He runs away along the path when Spyro is closer than `range` × 1024 and less than 0x708 higher or lower |
| 4 | He runs along the path when Spyro is in `area` |
| 5 | He runs around the current point of the path when Spyro is closer than 0x2000, and stays on the other side. The radius is his distance from the point at the start |
| 6 | He stands and turns to Spyro. He never runs |

### Kind of an egg

Upper 4 bits of `kind_and_place`.

| Value | Description |
|---|---|
| 1 | The counter is the time in this part of the level. The game adds 1 every 15 seconds. The time stops when the player has not used the controller for 10 seconds |
| 2 | The counter is the number of tries. The code of the level adds 1 at an event that it selects: the start of the task, or a failure |
| 3 | No counter |

The game compares the counter with `low` and `high` and changes a score from −40 to 30, which starts at 0. The score gives the
[difficulty](55-mobys.md#difficulty): −20 and below = hard, −19 to 10 = normal, 11 and above = easy.

| Counter | When | Score |
|---|---|---|
| Below `low` | Spyro gets the egg | −10 |
| `low` to `high` | Spyro gets the egg | 5 closer to 0. Not for egg 0 |
| Above `high` | At once | +10, and the difficulty is easy until he gets the egg |

## Rules

- The gems of a level are the values of all loose gems, all `content` fields and all spawn points. In S3 the sublevels count for the level.
  In entry 170 of S3, the [prizes](#prizes-of-super-bonus-round-s3) are added: 550 + 4450 = 5000.
  The sum is equal to the table of the game in all levels with gems.
- A prize falls out as gems of 25, 10, 5, 2 and 1. The game adds the full prize to the total when the last gem falls out,
  or at the end of the explosion. The gems of a prize do not count when Spyro takes them.
- In S1, a loose gem can have a gem in its `content` field. It does not count.
- Class 206 does not break until the last place. Before that, each hit moves it to the next place.
- The speedways have no gem mobys.
- The table of eggs gives 5 for entry 152 of S3, but the level has 6 [characters](27-characters.md). In all other levels both are equal.
- The number of an egg is unique in its level. Not all eggs are mobys in the file: the code of other mobys makes the others.

## Example

S1, entry 13: chest 174 has `key` = 0x1A. Moby 26 is the key, class 173. The gems of the entry are 192, and 8 in spawn points: 200.
