# Resources

A resource gives an id and a kind to a model, an animation or a sprite. [Objects](23-objects.md) refer to resources by id.
Each group 22 of the [level script](20-script.md) is one resource.

## Layout

| Op | Operand | Description |
|---|---|---|
| 27 | u16 kind, u16 id | Each id occurs one time in an archive |
| 24 | u32 offset, u32 size | Model in member 4. [Object model](43-object-model.md), or [world model](42-world-model.md) for a [sky](46-sky.md). |
| 25 | u32 offset, u32 size | [Animation](50-animation.md) in member 4 |
| 3F | u32 offset, u32 size | [Sprite](44-sprites.md) in member 4 |
| 3E | u32 frame_count, u32 offset, u32 size | Sprite animation in member 4 |
| 0D | 12 bytes | No effect. No file uses it. |
| 26 | 4 bytes | The game stores the first u16 in the resource. No file uses it. |
| 4D to 60 | | [Behavior lists](30-behavior.md). They run in each frame of the animation. |

Each resource has op 27 and one of the ops 24, 25, 3F, 3E.

## Values

### Kinds

An object can have many resources. The game searches them for the first one of the necessary kind.

| Kind | Type | Contents |
|---|---|---|
| 01 | Animation | Skeleton of the main model |
| 02 to 05 | Animation | Skeletons of the alternative models |
| 0B | Animation | Animation of a sky. It sets the bounding box. |
| 0C | Model | Shadow |
| 0D | Model | Main model. In one resource of `WLCC01`: a sprite. |
| 0E to 11 | Model | Alternative models |
| 17 | Sprite | Pictures for sprite animations, sprite objects and [animated textures](40-textures.md#animated-textures) |
| 18 | Animation | Setup, played before the first state if object flag 8000 is set (`flags_1`) |
| 19 | Animation | Points of a [path](35-camera.md#paths) |
| All others | Animation or sprite animation | [States](24-states.md) refer to these numbers |

## Rules

- A skeleton animation only creates the nodes. All nodes are at the origin until another animation moves them.
- A model is a world model if the u32 at offset 0x20 is 0xFFFF0000. All other models are object models.

## Example

First resource of `WVDT01`:

```
2C 22                             group 22
24  B8 A0 02 00  5C 02 00 00      model at 0x2A0B8, 0x25C bytes
27  0D 00  38 02                  kind 0D (main model), id 0x238
2D                                end of the group
```
