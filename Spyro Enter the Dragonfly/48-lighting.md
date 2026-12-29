# Lighting and fog

The VU1 programs of the game light each vertex. They add the vertex color, the ambient light and the lights, then
the GS multiplies the result with the texture. A `c6EnvironmentFog` node sets the distance fog.
See [MSH geometry](41-msh.md) and [Shaders](47-shaders.md).

## Layout

### c6Light (c6Shape + 92 + 4 × nLinkedNodes bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | LightType | See [Light types](#light-types) |
| 0x04 | argb | Color | Color of the light. Alpha is 0 in ambient lights. |
| 0x14 | f32 | Intensity | Factor for `Color` |
| 0x18 | enum | FalloffType | 0 (None) in all files |
| 0x1C | f32 | SpotConeAngle | Only for spot lights. 0 in all files. |
| 0x20 | f32 | SpotPenumbraAngle | Only for spot lights. 0 in all files. |
| 0x24 | f32 | SpotFalloff | Only for spot lights. 0 in all files. |
| 0x28 | bool | HasProjectionTexture | False in all files |
| 0x29 | ref | ProjectionTexture | 0 in all files |
| 0x2D | bool | HasGlow | The game draws a glow sprite at the light. False in all files. |
| 0x2E | ref | GlowTexture | 0 in all files |
| 0x32 | bool | HasFog | False in all files |
| 0x33 | ref | FogTexture | 0 in all files |
| 0x37 | f32 | FogRadius | 0 in all files |
| 0x3B | f32 | FogIntensity | 0 in all files |
| 0x3F | enum | FogFalloff | 0 (None) in all files. See [Falloff](#falloff). |
| 0x43 | argb | ShadowColor | Not used |
| 0x53 | s32 | nMaxLinkedNodes | Equal to `nLinkedNodes` in all files |
| 0x57 | s32 | nLinkedNodes | Number of linked nodes |
| 0x5B | ref[nLinkedNodes] | LinkedNodes | See [Linked lights](#linked-lights) |
| | bool | On | The light has an effect |

Offsets are from the end of the `c6Shape` fields.

### c6EnvironmentFog (c6Transform + 28 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | argb | Color | Fog color |
| 0x10 | f32 | saturationDistance | Maximum fog, from 0 to 255. See [Fog](#fog). |
| 0x14 | f32 | fogNearDistance | Start of the fog, in units of 100 scene units |
| 0x18 | f32 | fogFarDistance | End of the fog range, in units of 100 scene units |

Offsets are from the end of the `c6Transform` fields.

## Values

### Light types

| Value | Name | Description |
|---|---|---|
| 0 | None | No file uses it. |
| 1 | Ambient | Same light on all sides. See [Ambient light](#ambient-light). |
| 2 | Directional | Light from one direction. See [Directional lights](#directional-lights). |
| 3 | Point | Light from one position. See [Point lights](#point-lights). |
| 4 | Spot | No file uses it. |

### Falloff

All files use 0.

| Value | Name |
|---|---|
| 0 | None |
| 1 | Linear |
| 2 | Inverse |
| 3 | InverseSquared |
| 4 | InverseCubed |
| 5 | Exponential |
| 6 | Exponential2x |

### Fog node names

| Name | Hash | Use |
|---|---|---|
| `envFogMaterial` | `B6A99303` | Normal fog of the level |
| `underwaterFogMaterial` | `18E176AA` | Fog when underwater fog is on |

`triggerFogMaterial0` and other names also occur. The game finds the two names above by the hash of the node name.

## Rules

### Vertex color

- The VU program converts the vertex color with 0xFF = 1.0, and the normal with 0x8000 = 1.0.
- The lit programs calculate `light = color + ambient + Σ light_color × max(0, N · L)` for each color channel.
- `N` is the normal in view space. The game normalizes the rows of the model-view matrix, so the scale of a node does not
  change the light.
- The GS color is `min(255, 128 × light)`. The GS then multiplies it with the texture (TFX MODULATE), where 128 = 1.0.
  Thus `light` has a range from 0 to 2: a vertex can make the texture up to two times brighter.
- Many visible `c6PS2Mesh` and `c6PS2DeformedMesh` meshes have black color (red, green and blue 0) in all
  vertices. Only the lights color these meshes, for example props, trees and characters.
- In most meshes, the vertex alpha is 0xFF in all vertices.

### Light kits

- A light kit is an MRB file with lights. The world definition text of the CNK names the kits:

| Key | Default file | Lights |
|---|---|---|
| `WorldLightKit` | `worldlights.mrb` | The level and all its included graphs |
| `CharLightKit` | `charlights.mrb` | [Entities](24-entities.md), such as the player, enemies and gems |
| `UILightKit` | `uilights.mrb` | Menus, counters and 3D text |

- The text has one line for each kit, for example `WorldLightKit:  "dd_lights.mrb"`. The game uses the default file if
  the text has no such line. The file is in the same CNK.
- The keys `FreezeLight`, `ElectrifyLight` and `BurningLight` name kits that replace the kit of an entity while it has that
  damage effect.
- The game uses the first four lights of a kit. A kit replaces the directional lights of the kit before it.
- The lights of a kit have an effect on all meshes that the kit is for. There is no distance test.

### Linked lights

- A light with `LinkedNodes` lights the parent transform of each linked node, and all nodes below that transform. Its light
  is added to the light kit.
- A transform can have two linked lights at most.
- The game links the two nearest point lights to the player. All point lights of the loaded graphs are candidates.
- A light that is not in a light kit, has no `LinkedNodes` and is not a point light has no effect.
- One mesh can have four directional lights and four point lights at most.
- The game ignores a light if `On` is false or `Intensity` is 0.

### Directional lights

- The light shines along the negative z axis of the node. Thus `L` is the third row of the world matrix, normalized.
- `light_color = Color × Intensity`.

### Point lights

- `D` is the vector from the vertex to the light, in scene units.
- `light = Color × Intensity × 100 × max(0, N · D) / |D|²`. Thus the light decreases with `1 / distance`.
- The game does not use `FalloffType` for this.
- The breath weapons of Spyro have a point light in their own graph, for example `Fire_lightShape` in `s_fire.mrb`. When the
  weapon fires, the game sets this light before it draws the scene. Thus it lights the level and the entities.
  An animation curve sets its `Intensity`. The fire light goes from 0 to 10 and back to 0.

### Spot lights

- No file uses spot lights.

### Ambient light

- The ambient color is black in all levels.
- Each level has one light of type Ambient, named `envFogLight`. It is not in a light kit and has no `LinkedNodes`, so it
  has no effect.
- The game supports an ambient light in a light kit. It uses `Color`, not `Color × Intensity`. No file uses it.

### Fog

- The game finds the fog node of the scene by the hash of its name: `envFogMaterial`, or `underwaterFogMaterial` when
  underwater fog is on.
- Before it draws the scene, the game sets the fog color to `Color`. It sets the fog range with
  `near = fogNearDistance × 100` and `far = fogFarDistance × 100`, in scene units.
- The game does not set the fog if `near ≤ 100` or `far ≤ near`.
- The fog programs calculate `F = max(255 − saturationDistance, min(255, (far − z) × 255 / (far − near)))` for each
  vertex, rounded down to a whole number. The GS blends to the fog color with `1 − F / 255`.
- Thus the fog amount is `clamp((z − near) / (far − near), 0, saturationDistance / 255)`. `z` is the depth of the
  vertex in clip space, before the division by `w`. It is the depth in view space minus 20 units, because the near
  plane of the player camera is at 10 units. It is not the distance to the camera.
- The game sets or clears underwater fog when it moves the camera. The rules for the fog are the same.
- Only passes with `FogEnabled` true get fog. All passes that write color have it.

### Fog triggers

- A `FogTrigger` section names a fog node and an activation distance. See [EDF](26-edf.md#other-files).
- The trigger is active while the distance `d` from the camera to the trigger is not more than the activation distance `r`.
  Its weight is `w = 1 − d² / r²`.
- For each active trigger in turn, `value = value × (1 − w) + trigger value × w`. This applies to the color,
  `saturationDistance`, the near distance and the far distance.
- A trigger has no effect if the game does not find its fog node. This is true for all fog triggers in the files:
  `THE_HUB` and `L_8_JJ` have triggers, but these files do not have the fog nodes that the triggers name.

## Example

The light `directionalLightShape1` in `dd_lights.mrb` (`L_1_DD.CNK`), after the `c6Shape` fields. Offsets are from the start
of the file.

```
06E1  02 00 00 00                                      LightType    2 (Directional)
06E5  00 00 80 3f b8 ef 4c 3f 02 2b 27 3f 00 00 00 00  Color        (1, 0.8005, 0.653, 0)
06F5  00 00 80 3f                                      Intensity    1.0
06F9  00 00 00 00                                      FalloffType  0 (None)
```

The third row of its world matrix is (0.681, 0.431, −0.592). The light comes from this direction.

The ambient light `envFogLight` in `ddojo.mrb` (`L_1_DD.CNK`), after the `c6Shape` fields. Offsets are from the start
of the file.

```
6182  01 00 00 00                                   LightType     1 (Ambient)
6186  00 00 80 3f 00 00 80 3f 00 00 80 3f 00 00 00 00  Color      (1, 1, 1, 0)
6196  00 00 80 3f                                   Intensity     1.0
619A  00 00 00 00                                   FalloffType   0 (None)
...   00 ...                                        spot, projection, glow, fog fields: 0
61D5  00 00 00 00 00 00 00 00                       nMaxLinkedNodes, nLinkedNodes   0, 0
61DD  01                                            On            true
```

The fog node `envFogMaterial` in the same file, after the `c6Transform` fields:

```
03F5  fb 75 37 3f d5 78 09 3f 00 00 80 3f 00 00 80 3f  Color               (0.7166, 0.537, 1, 1)
0405  00 00 96 42                                   saturationDistance  75
0409  00 00 c8 41                                   fogNearDistance     25
040D  00 00 16 43                                   fogFarDistance      150
```

The fog starts at 2500 units. Its maximum is 75 / 255 = 29%, which it reaches at 2500 + 0.29 × 12500 ≈ 6180 units.
