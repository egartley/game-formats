# Copy protection

S3 has two protections. One looks for a modified console. The other finds changes in the code of the game, as in a cracked copy.
S1 and S2 have neither.

A tool that changes the executable or an [overlay](12-overlay.md) of S3 must also correct the check values, or the game damages the progress of the player.

## Console check

The game does this once after the start, while the title runs. It sends commands directly to the CD drive.

The byte at 0xBFC7FF52 of the BIOS has the region of the console:

| Region | Does the game check? | Text if the check fails |
|---|---|---|
| `E` | No | |
| `A` | Yes | English |
| All others | Yes | Japanese |

If a command fails, the game starts again at step 1, except where the table says something else.

| Step | Command | Purpose |
|---|---|---|
| 1 | GetTN, Init, GetTD | Number of tracks. End of the disc, or start of track 2 if there is one |
| 2 | ReadTOC | Read the table of contents again. If the drive is old and does not know this command, go to step 4. |
| 3 | GetID | If this command fails, the drive does not accept the disc. Stop the game. |
| 4 | Setloc, Setmode 1, SeekP, Mute, Play | Play without sound at half of the time from step 1 |
| 5 | Test 4 | The drive starts to count the region strings (`SCEx`) |
| 6 | Test 5, after 200 frames | The second byte of the result is the number of region strings. If it is not 0, stop the game. |
| 7 | Pause, 10 frames after step 6 | End of the check |

An original disc has the region string only at its start. A modchip sends it all the time, so step 6 finds it.

The game stops with the text "SOFTWARE TERMINATED / CONSOLE MAY HAVE BEEN MODIFIED / CALL 1-888-780-7690".

## Checksum

All checks of the code use the same checksum: CRC-16 with the polynomial 0x8005, start value 0, highest bit first.

- **Order of bytes:** "all" reads each byte. "Jumps" goes `(checksum AND 3) + 1` bytes forward after each byte.
- **Check value:** the last bytes of a range make the checksum of the range 0.
- **Executable:** from 0x8001200C to 0x80064F9C, the code without the tables.

| Check | When | Range | Correct |
|---|---|---|---|
| Start | Start of the game, two times | Title, entry 2, 0x80074DEC to 0x8007EC9C (jumps), then the executable (all) | 0 |
| Start | Start of the game, two times | The same range of entry 2 (all) | 0 |
| Title | Each time that the title opens | The same two checks | 0 |
| Loader | Each time that a level loads | Executable from 0x8001200D (jumps), then entry 70, 0x8007494C to 0x8007B6E4 (all) | 0 |
| Level | While the player is in the level | Executable from 0x8001200E plus the [level index](11-wad.md#entry-numbers) (jumps), then the overlay of the level (all) | 0 |
| Part | While the player is in the level | A function of the protection (all) | Value in the overlay |

"Correct" is the checksum in an original game. If a check of the first four rows is wrong, the game writes 0 over a random instruction of one of its own functions.

### Level check

A moby of the level does the check. It reads 64 bytes in each frame.

| Entry | Level | Class | First address | End | If the checksum is wrong |
|---|---|---|---|---|---|
| 101 | Sunny Villa | 249 | 0x800751C0 | 0x80091ED4 | Zoe says that this is a hacked version. See below. |
| 101 | Sunny Villa | 313 | 0x800751C0 | 0x80091ED4 | All mobys of one class get the state 6 |
| 103 | Cloud Spires | 222 | 0x80074F50 | 0x8008BD18 | Random mobys are collected, not in Sunrise Spring and its levels |
| 105 | Molten Crater | 229 | 0x8007507C | 0x8008C5CC | [Lowest height](60-collision.md#lowest-height-s3) 13800 for Sunrise Spring: Spyro loses a life when he goes below it |
| 107 | Seashell Shore | 298 | 0x80075454 | 0x800996EC | First egg of Sheila's Alp is lost, one payment to Moneybags is lost |
| 111 | Sheila's Alp | 126 | 0x80074AB4 | 0x800866F8 | First egg of Sheila's Alp is lost |
| 113 | Buzz's Dungeon | 401 | 0x80074CF8 | 0x80083EEC | No more mobys of class 543 come. They leave the butterflies that help Spyro in the fight |
| 119 | Icy Peak | 336 | 0x80075060 | 0x8008F6A0 | Spyro flies slower: in each frame in which the cannon waits, the flying speeds 0x4440 (down) and 0x3780 (level) decrease by 16, until they are 0x2AC0, the speed up |
| 121 | Enchanted Towers | 573 | 0x8007574C | 0x8009B090 | The menus do not open. Class 575 does this. |
| 123 | Spooky Swamp | 22 | 0x80075578 | 0x800963E4 | Language 0. A saved game no longer subtracts the payments to Moneybags. |
| 125 | Bamboo Terrace | 11 | 0x8007572C | 0x80096B68 | Random mobys are collected, not in Midday Garden and its levels |
| 129 | Sgt. Byrd's Base | 167 | 0x80074DC8 | 0x8008ADD8 | First eggs of Sheila's Alp and Sgt. Byrd's Base are lost |
| 131 | Spike's Arena | 351 | 0x80074DEC | 0x80089BE0 | Sparx can take 1 hit |
| 137 | Frozen Altars | 119 | 0x800757BC | 0x8008FAF8 | Language 0, and the same height as in Molten Crater |
| 139 | Lost Fleet | 270 | 0x80075B98 | 0x8009D030 | A saved game no longer subtracts the payments to Moneybags |
| 141 | Fireworks Factory | 690 | 0x80075D1C | 0x8009F264 | All eggs of Sheila's Alp are lost |
| 143 | Charmed Ridge | 497 | 0x80075618 | 0x8009886C | The levels of Midnight Mountain (numbers 41 to 47) get the level numbers and level indexes of 11 to 17, the levels of Sunrise Spring |
| 147 | Bentley's Outpost | 135 | 0x80074AD0 | 0x800867F4 | First eggs of Sheila's Alp, Sgt. Byrd's Base and Bentley's Outpost are lost |
| 149 | Scorch's Pit | 415 | 0x80074D90 | 0x8008BA38 | Sparx can take 0 hits |
| 155 | Crystal Islands | 540 | 0x80075544 | 0x80096324 | All eggs of Spike's Arena and Scorch's Pit are lost |
| 157 | Desert Ruins | 529 | 0x80074F78 | 0x8008FEBC | All eggs of the three boss levels before the Sorceress, of Sgt. Byrd's Base, Bentley's Outpost, Agent 9's Lab and Sorceress' Lair are lost |
| 159 | Haunted Tomb | 583 | 0x8007584C | 0x80096464 | Sparx can take 1 hit, or all eggs of the levels of the four other characters are lost |
| 161 | Dino Mines | 594 | 0x800755AC | 0x80093E5C | All eggs of the first three homeworlds and their levels are lost |
| 165 | Agent 9's Lab | 185 | 0x80074E40 | 0x80091B40 | All eggs of the levels of the four other characters are lost |
| 167 | Sorceress' Lair | 753 | 0x80074D7C | 0x8008DF5C | Sparx can take 0 hits |

The homeworlds, the speedways, the levels of Sparx, Bugbot Factory and Super Bonus Round have no check.

**Zoe:** moby 61 of Sunrise Spring (entry 98) is only there after a wrong checksum in Sunny Villa. Its [text](57-dialogue.md) is: "I'm sorry, Spyro, but you seem to be playing
a hacked version of this game. This may be an illegal copy. Since this copy has been modified, you may experience problems that would not occur on a
legal copy."

### Part check

These checks protect the functions that do the other checks. The moby reads one byte in each frame.

The correct checksum is in the table of addresses at the start of the overlay. It looks like an address: `0x80000000 + checksum × 16`.

| Entry | Level | Class | Range | Value at | If the checksum is wrong |
|---|---|---|---|---|---|
| 111 | Sheila's Alp | 154 | 0x8002CA50 to 0x8002D044 | 0x800743B8 | All eggs of Buzz's Dungeon are lost |
| 113 | Buzz's Dungeon | 488 | 0x8003A40C to 0x8003A584 | 0x80074438 | Midday Garden is no longer in the travel menu. The first eggs of the first four levels of Sunrise Spring change: got to lost, lost to got. |
| 129 | Sgt. Byrd's Base | 55 | 0x8002CA51 to 0x8002D045 | 0x800743C8 | First egg of Buzz's Dungeon is lost |
| 131 | Spike's Arena | 536 | 0x8003A40C to 0x8003A584 | 0x80074448 | Midday Garden and Evening Lake are no longer in the travel menu. Seven first eggs change as above. |
| 147 | Bentley's Outpost | 75, 79 | 0x8002CA52 to 0x8002D046 | 0x80074358 | First egg of Spike's Arena is lost |
| 149 | Scorch's Pit | 699 | 0x8002AB38 to 0x8002AE00 | 0x80074454 | Midday Garden and Evening Lake are no longer in the travel menu. The first eggs of 14 levels are lost. |
| 165 | Agent 9's Lab | 227 | 0x8002CA53 to 0x8002D047 | 0x8007439C | All eggs of the four boss levels are lost |
| 167 | Sorceress' Lair | 745 | 0x8002AB38 to 0x8002AE00 | 0x80074460 | All progress is erased: eggs, gems, collected mobys, payments, times and powers |

### Second level check

The game has the remains of another check of the levels. It never acts in an original game.

- When a level loads, the game sets a pointer to `0x8001200E + level index` and a checksum to 0. No code changes them after that.
- 15 classes test if the pointer is behind the end of the overlay and the checksum is not 0. This is never true.
- 16 classes test if the pointer is 0. This is only true if the code that sets it was removed.

### Payments to Moneybags

A saved game has the sum of all gems that Spyro took. When the game loads it, it subtracts each payment to Moneybags, except if a flag is 1.
Only the protection sets this flag: the level checks of Spooky Swamp and Lost Fleet, and the second level check in Dino Mines.
A new game sets it to 0, and it is part of the saved game. In an original game it is always 0.
