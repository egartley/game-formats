# Movement and states of the player

How objects move in each step, and the states of the player characters with their [animation modes](52-animation-modes.md).
All of this is in the code of the game: no file has the speeds, the gravity or the states of the players.

| Subpage | Subject |
|---|---|
| [Cameras](62-cameras.md) | Kinds of cameras, and the game data that selects them |

## Movement of an object

The game moves objects in steps of 1/60 second. Speeds are in units per second.
An object with the normal movement has a speed upward and a gravity. In each step:

1. In the air: `speed = speed − gravity`. A gravity of 0.35 is 21 units per second².
2. On the ground there is no gravity. If a normal object has a negative speed there, its speed becomes −4.0.
3. When an object leaves the ground with a negative speed, the speed starts at 0.
4. The game limits the speed. Players: −20 to +20, only for the movement and not for the stored speed. Normal objects: a limit of the object, or none.
5. `height = height + speed / 60`.

| Object | Gravity in each step |
|---|---|
| Normal object | 0.163 |
| Spyro, Ember, Flame | 0.35 |
| Hunter, Sparx | 0.5 |
| Blinky, Sgt. Byrd | 0.45 |

These are the values at the start. The code of a state can move the player in a different way, for example in a glide.

## States of the players

A player has one state at a time. The code of the state reads the buttons, moves the player, and changes the animation mode.
Ember and Flame have the states of Spyro. Sparx and the ball gadget have no states of this type.

- **Modes:** the last digits of the animation modes that the state uses: `5D` is 0900005D. The files `spyro.edb`, `hunter.edb`, `blinky.edb` and `sgtbird.edb` have the modes.
  A state can use more modes than the table shows. States that are not in the tables are in [Appendix D](D-unknown.md#movement-and-cameras).
- **Next:** states that can follow, without those that are possible nearly always: 1, 5, 8, 15 and 16.
- **(guess)** marks a state that is only known from its animations and from the states before and after it.

### States of all characters

| State | Description |
|---|---|
| 1 | Stands |
| 5 | Falls (guess) |
| 6, 7, 10 | Lands after a fall or a jump (guess) |
| 8, 9, 105 | Jumps (guess) |
| 11 | Second jump in the air (guess) |
| 12 | Climbs up onto a ledge. Not if the surface has the [triangle flag](60-collision.md#triangle-flags) 2. |
| 15 | The player looks around with the camera 2. The character does not move. |
| 16 | Walks and runs (guess) |
| 24, 38 | Bounces back after an attack hits something (guess) |
| 32 | View of the character: camera 3 |
| 34 | Is hurt (guess) |
| 35 | Dies (guess) |
| 44, 45 | Spyro and Blinky: [wall kick](#walls-with-triangle-flag-8), and the landing after it |
| 59 | Appears again or goes to another place (guess) |
| 61 | Walks to a place: [instructions](26-trigger-instructions.md#player-and-camera) 67 and 70 |
| 63 | Follows a path: instruction 72 |
| 67 | Lies on the ground after a hit (guess) |
| 74 | View of the character at the pad of a shop |

### Spyro

| State | Modes | Next | Description |
|---|---|---|---|
| 5 | 5, 20 | 19, 28, 30, 58 | Falls (guess) |
| 6 | 1F | 65 | Lands (guess) |
| 7 | 21 | 49 | Lands after a long fall (guess) |
| 8 | 6, 32, 33, 34, 35 | 10, 11, 12, 28, 30, 58 | Jumps (guess) |
| 10 | 1F, 3F | 22, 65 | Lands (guess) |
| 11 | 3D, 3E, 40, 41, 44, 4C | 10, 12, 13, 21, 28, 30, 58 | Double Jump (guess) |
| 12 | 4B | 29 | Climbs up onto a ledge |
| 13 | 45, 47, 71, 8D | 14, 24, 38, 49 | Horn Dive, in the air |
| 14 | 46 | 24, 38 | Horn Dive, on the ground. The ability 20000 makes it stronger. |
| 16 | 3, 18D, 192 | 22, 23, 37, 65 | Walks and runs (guess) |
| 17 | 3, 152 | 24, 38, 58 | Charge (guess) |
| 18 | 3, 115, 152 | 24, 38, 58 | Supercharge (guess) |
| 19, 20, 21 | 8, 1E | 12, 26, 28, 30, 48, 58 | End of a glide: upright in the air, and the landing (guess) |
| 22, 23 | 22 | 32 | Stops or turns (guess) |
| 24 | 23, 65, 66 | 29 | Bounces back from a wall (guess) |
| 25 | D9 | 49 | Leaves the water (guess) |
| 26 | 2C, 6B, 6C, 1AB, 1AC, 1AD | 29 | Breath (guess) |
| 28 | 4F, 152 | 17, 24, 49 | Charge from the air (guess) |
| 29 | 2, 51, 52, 53 | 17, 24, 38, 65 | Charge in place (guess) |
| 30, 31 | 56 to 5A, 5C, 5D, D7 | 19 | Pole Spin, and the end of it. Needs the ability 10. |
| 33 | 8F | 49 | View of the character in the water: camera 3 |
| 34 | 5E | 53 | Is hurt (guess) |
| 35 | 5F | 54, 59 | Dies (guess) |
| 37, 43 | 2, 64, 6F, 7A, 13F | 32 | Stands for some time and moves (guess) |
| 39 | 182, 183, 184 | 26, 29 | Lies down and gets up (guess) |
| 41, 42 | 2 | | After the shop or the status screen |
| 44 | 7C, 7D, 7E, 7F, 82 | 10, 45 | Wall kick. Needs the ability 10000. |
| 45 | 80, 81 | | Lands after a wall kick |
| 48, 49, 51, 62 | 83, 8A to 8C, 8E, 8F, 90, D4, D5 | 11, 25, 28, 33, 36, 54 | In the water (guess) |
| 52, 53, 54 | 93, 94, 95 | 48, 49 | Hurt or dead in the water (guess) |
| 55, 56, 57 | 2, B0 | | In a cannon: camera 10 |
| 58 | B1 | 5, 8 | Glide (guess) |
| 65 | F3, F4, F5 | | Wing Shield (guess) |
| 67 | 113, 124 | | Lies on the ground (guess) |

### Hunter

| State | Modes | Next | Description |
|---|---|---|---|
| 0, 78, 97 | 70, 98, 99, 9A, 9B, 9C | 32, 92 | Shoots an arrow (guess) |
| 5 | 5 | 7, 87 | Falls (guess) |
| 8 | 6, 32, 33, 34 | 10, 11, 83, 87 | Jumps (guess) |
| 11 | 3D, 3E, A0 | 10, 12, 83, 87 | Second jump (guess) |
| 12 | 48, A4, A5, A6 | 11 | Climbs up onto a ledge |
| 16 | 3, 18D, 192 | 23, 82, 87, 91 | Walks and runs (guess) |
| 22, 23 | B5, B6, B7 | 32, 81, 91 | Runs fast and stops (guess) |
| 32, 99 | 98, 9A, 9B, 9E | 78, 82, 92, 98 | Aims an arrow: camera 3 |
| 34, 35 | 5F, BC | | Is hurt, dies (guess) |
| 80, 81 | A1, A2, A3, B3, B4, E2, E5, E6, E8 | 23, 24, 38, 78 | Attacks with a jump (guess) |
| 82, 98 | D8, DC, DD | 92 | Draws a special arrow (guess) |
| 83 | BD, BE, BF, C0 | 24, 32, 38 | Hangs with one arm (guess) |
| 87 | C1 to CD, CF | 5 | Climbs on a wall with triangle flag 8 |
| 88 | CE | 10 | Jumps from the wall (guess) |
| 89, 90 | 46, 47, 71, D0 | 24, 32, 38, 81 | Attack from the air to the ground (guess) |
| 91 | 151 | 87 | Climbs down over the upper edge of a wall, at the path 0B000116 |
| 92 to 96 | 156, 157, 158, 15A, B3, B4 | 92, 94, 98, 99 | Stands and walks with an arrow on the bow (guess) |
| 101 | 16B, 16C, 16D | 87 | Holds a wall (guess) |

### Blinky

| State | Modes | Next | Description |
|---|---|---|---|
| 0, 89 | 45, 46, 47, 71 | 24, 32, 38 | Attack from the air to the ground (guess) |
| 5 | 5, 20E | 7 | Falls (guess) |
| 8 | 6, 32, 33, 34 | 10, 11, 12 | Jumps (guess) |
| 11 | 3D, 41, A0 | 10, 12 | Second jump (guess) |
| 12 | 3A | | Climbs up onto a ledge |
| 16 | 3, 153, 18D, 192 | 17, 23 | Walks and runs (guess) |
| 17 | 123 | 24, 32, 38 | Attack with the hands (guess) |
| 32 | 1EF, 1F0, 1F1 | 66 | View of the character: camera 3 |
| 44 | 7C, 7D, 118, 11F, 120, 121 | 10, 45 | Wall kick |
| 45 | 80 | | Lands after a wall kick |
| 66 | F8, FA to 100, 103 to 109, 1CE, 1D9 to 1DD | 32, 89 | Holds to a surface with triangle flag 40, and moves along it (guess) |
| 68, 69 | 12A, 12B, 1AF, 1B0, 1B1 | 32 | Lies flat and gets up (guess) |
| 70, 71, 72 | 15E to 166 | 32 | Attack forward, and bends down (guess) |
| 73 | 169, 16A | | Walks with something in the hands (guess) |
| 101 | 16E | 44 | Holds a wall (guess) |

### Sgt. Byrd

| State | Modes | Next | Description |
|---|---|---|---|
| 1 | 2 | 5, 8, 16, 23 | Stands |
| 5, 76 | 5, 25, F0 | 5, 76 | Flies (guess) |
| 8 | 6 | 5 | Starts to fly (guess) |
| 16 | D, 10D, 10E | 49 | Walks (guess) |
| 24, 25, 34, 49 | F6, F7, 110 | 26, 46, 49 | Bends forward (guess: after a hit) |
| 40 | 5 | | |
| 46 | E3 | 16, 26, 49 | Is dizzy (guess) |

## Walls with triangle flag 8

The game tests these conditions. Hunter can also start from the ground.

- The player touches a triangle with flag 8, and it is nearly vertical: y of its normal is from −0.1 to 0.1.
- The player looks at the wall. The cosine of the angle between the view and the opposite of the normal is 0.8 or more.
- The stick points to the wall, with a difference of 45 degrees or less. Spyro and Blinky: at least halfway. Hunter: at least 0.8 of the way, for 13 steps.
- Hunter and Blinky: a line from the character to the wall finds a triangle with flag 8 at the height of the body.

| Character | Effect |
|---|---|
| Spyro, Ember, Flame | Wall kick, only with the ability 10000. The [objective](24-trigger-values.md#objectives-and-tasks) 4400009C gives it. If the wall also has flag 20, the player is hurt and does not kick. |
| Hunter | Climbs on the wall until he jumps or falls |
| Blinky | Wall kick. No ability is necessary. |

## Unknown

See [Appendix D](D-unknown.md#movement-and-cameras).
