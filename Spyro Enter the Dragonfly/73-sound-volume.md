# Volume of sounds

The game calculates a left and a right volume for each sound, and sends them to the sound hardware. 16383 is full volume.

## Values

Volume of one channel, for a sound that is not at a position:

```
volume = 16383 × list × play × setting × duck × fade
```

| Factor | Range | Description |
|---|---|---|
| list | 0 to 1 | `volume` in the [sound list](71-sound-lists.md) |
| play | 0 to 1 | Volume from the code that plays the sound. Usually 1. |
| setting | 0 to 1 | Volume that the player selects in the menu: 0 to 5, divided by 5. Default: 5. The music setting is for sounds with the `music` flag. The effects setting is for all others, also for the voices. |
| duck | 0.75 or 1 | 0.75 while a sound with the `voice` flag plays |
| fade | 0 to 1 | Used only if the code asks for a fade. Else 1. |

The volume is linear: 0.5 is half of the amplitude. For stereo music, the left channel of the file has this volume on the left and 0 on the
right. The right channel is the opposite.

## Rules

- **Voices do not make the music quieter.** Only sounds with the `voice` flag do this, and the voices do not have it. The only sound with
  this flag is the ambient sound under water, ID 204. Thus the other sounds have 75% of their volume while the player is under water.
- **Reverb:** the game does not use it. The sound driver has settings for a room and a hall, but the game never selects one. No file has a
  value for it.

### Sound at a position

For a sound at a position, the two channels replace the number 16383. The listener is the camera, not the player.

```
d      = distance from the camera to the sound
D      = range of the sound, usually 5600
x      = part of the direction (camera to sound, length 1) on the X axis of the camera, −1 to 1

base   = 16383 × (1 − d / D)        0 if d > D or d > 5600
pan    = 0.5 + asin(x) / π
left   = base × (1 − pan)
right  = base × pan
```

- The volume decreases in a straight line. It is 0 at 5600 [units](01-conventions.md). No sound at a position is audible at a larger distance.
- In front of or behind the camera, each channel has half of `base`. Thus the same sound is quieter than without a position.
- The game calculates the volume again in each update, so it follows the camera and the entity.
- A sound that is too far away is silent, but it continues to play.
- For a [sound trigger](72-sound-users.md#sound-trigger), `D` is `ActivationDistance`, but not less than 5600. A small `ActivationDistance`
  does not make the sound quieter: it starts at the volume for that distance.

## Example

A sound has the volume 0.75 in the list. It is at a distance of 1400 units, to the side, with `x` = 0.5. All settings have their defaults.

| Step | Result |
|---|---|
| `base` = 16383 × (1 − 1400 / 5600) | 12287 |
| `pan` = 0.5 + asin(0.5) / π | 0.667 |
| left = 12287 × 0.333 × 0.75 | 3072 |
| right = 12287 × 0.667 × 0.75 | 6143 |
