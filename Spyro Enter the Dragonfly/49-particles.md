# Particles

A `c6ParticleShape` holds a particle system with its initial particles. A `c6Emitter` creates particles, and a
`c6Field` moves them. See
[Scene graph](20-scene-graph.md) and [Transforms](22-transforms.md).

In each table, offsets are from the end of the fields of the parent class.

## Layout

### c6ParticleShape (c6Shape)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | RenderType | See Render types |
| 0x04 | f32 | BaseLifeSpan | Seconds. 2147483648 = no end |
| 0x08 | f32 | Randomness | See Rules |
| 0x0C | f32 | Mass | |
| 0x10 | bool | IsDynamic | 0 = the particles never move or age |
| 0x11 | u32 | PerParticle | See Per-particle flags |
| 0x15 | enum | CollisionType | 0 None, 1 Die, 2 Reflect, 3 Split. All files use 0. |
| 0x19 | u32 | nMaxCollisionObjects | |
| 0x1D | u32 | nCollisionObjects | |
| 0x21 | ref[nCollisionObjects] | CollisionObjects | |
| | f32[nCollisionObjects] | CollisionResilience | |
| | f32[nCollisionObjects] | CollisionFriction | |
| | f32 | DynamicsWeight | |
| | f32 | Conserve | |
| | ref | Shader | [Shaders](47-shaders.md) |
| | f32 | LevelOfDetail | |
| | bool | ColorAccum | |
| | bool | UseLighting | |
| | bool | EmissionInWorld | |
| | f32 | InheritFactor | Part of the velocity of the emitter that a new particle gets |
| | f32 | LineWidth | |
| | f32 | TailFade | Streaks: the alpha of the tail is `TailFade` × the alpha of the particle |
| | f32 | TailSize | Streaks: the tail is at position − velocity × `TailSize` |
| | u32 | MultiCount | |
| | f32 | MultiRadius | |
| | u32 | Count | Number of particles, `N` |
| | u32 | MaxCount | No particle is created while `Count` has this value |
| | bool | SaveInitialState | |
| | ColorRampMapper | ColorRamp | |
| | RampMapper | TransparencyRamp | |
| | RampMapper | WidthRamp | |
| | RampMapper | HeightRamp | |
| | RampMapper | TwistRamp | |
| | vec3[N] | Positions | |
| | argb[N] | Colors | Only if flag 1 is in `PerParticle` |
| | vec3[N] | Velocitys | |
| | vec3[N] | Accelerations | |
| | f32[N] | Widths | Only if flag 2 is in `PerParticle` |
| | f32[N] | Heights | Only if flag 4 is in `PerParticle` |
| | f32[N] | Twists | Only if flag 8 is in `PerParticle` |
| | f32[N] | Ages | 0 = new, 1 = end of the life |
| | f32[N] | AgeRates | 1 / life in seconds |
| | ref | Emitter | |
| | u32 | FieldConnections | |
| | ref[FieldConnections] | Fields | |
| | u32 | nSprings | |
| | s32[nSprings] | SpringPoint0 | |
| | s32[nSprings] | SpringPoint1 | |
| | f32[nSprings] | SpringRestLengths | |
| | f32 | SpringDamping | |
| | f32 | SpringStiffness | |
| | s32 | SolverOversampling | |
| | bool | HasGoal | |
| | ref | GoalMesh | Only if `HasGoal` |
| | u32 | NumberWeights | Only if `HasGoal` |
| | f32[NumberWeights] | GoalWeights | Only if `HasGoal` |
| | u32 | NumberIndexMapEntries | Only if `HasGoal` |
| | u16[NumberIndexMapEntries] | IndexMap | Only if `HasGoal` |

### ColorRampMapper (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[3] | Values | See Ramps |
| 0x0C | ref | ramp | A `c6ColorRamp`. See [Animation](50-animation.md). |

### RampMapper (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[2] | Values | See Ramps |
| 0x08 | ref | ramp | A `c6Ramp` |

### c6Emitter (c6Transform + 72 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | EmitterType | 0 Directional, 1 Omni |
| 0x04 | f32 | Rate | Particles per second |
| 0x08 | vec3 | Direction | Only Directional |
| 0x14 | f32 | MinDistance | Smallest distance of a new particle from the emitter |
| 0x18 | f32 | MaxDistance | Largest distance |
| 0x1C | f32 | Spread | Only Directional. 0 = one direction, 1 = half sphere |
| 0x20 | f32 | Speed | Units per second |
| 0x24 | f32 | SpeedRandom | The game does not use it. |
| 0x28 | argb | Color | |
| 0x38 | f32 | Size | |
| 0x3C | f32 | LifeSpan | |
| 0x40 | ref | ParticleShape | |
| 0x44 | ref | EmissionObject | |

### c6Field (c6Transform + 68 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | FieldType | See Field types |
| 0x04 | f32 | Magnitude | |
| 0x08 | f32 | Attenuation | Exponent of the falloff |
| 0x0C | vec3 | Direction | |
| 0x18 | f32 | Speed | |
| 0x1C | f32 | Inherit | |
| 0x20 | f32 | Spread | |
| 0x24 | f32 | MinDistance | |
| 0x28 | f32 | MaxDistance | |
| 0x2C | f32 | Frequency | |
| 0x30 | f32 | Phase | |
| 0x34 | f32 | Type | |
| 0x38 | bool[12] | | `UseAttenuation`, `UseDirection`, `UseSpeed`, `UseInherit`, `UseSpread`, `UseMinDistance`, `UseMaxDistance`, `UseFrequency`, `UsePhase`, `InheritVelocity`, `InheritRotation`, `UseComponentOnly` |

## Values

### Per-particle flags

| Flag | Description |
|---|---|
| 1 | `Colors` is present |
| 2 | `Widths` is present |
| 4 | `Heights` is present |
| 8 | `Twists` is present |

### Render types

| Value | Name | Files |
|---|---|---|
| 0 | Point | Yes |
| 1 | Multi-point | No |
| 2 | Streak | Yes |
| 3 | Multi-streak | No |
| 4 | Sprite | Yes |
| 5 | Sphere | No |
| 6 | StreakSprite | No |
| 7 | None | No |

### Field types

`d` = distance from the field to the particle, `att` = `Attenuation`. Each field adds an acceleration.

| Value | Name | Acceleration |
|---|---|---|
| 0 | Air | Pulls the velocity to `Direction` × `Magnitude`: difference × `Speed` (0 to 1) × (1 − d / `MaxDistance`)^att. No effect if `MaxDistance` is less than 0. |
| 1 | Drag | No file uses it. |
| 2 | Gravity | Unit vector of `Direction` × `Magnitude`. Only with `UseMaxDistance`: / (1 + d)^att |
| 3 | Newton | No file uses it. |
| 4 | Radial | Away from the field, `Magnitude` × falloff. `Type` blends the falloffs (1 − d / `MaxDistance`)^att (0) and 1 / (1 + d)^att (1). |
| 5 | Turbulence | Noise(position from the field × `Frequency`) × `Magnitude` / (1 + d)^att. `Phase` is added to z. |
| 6 | Uniform | No file uses it. |
| 7 | Vortex | No file uses it. |

With `UseMaxDistance`, particles farther than `MaxDistance` are not changed.

## Rules

### Creation

- An emitter creates `Rate` × time particles. It keeps the fraction for the next frame. The new particles of a frame are
  spread over the time of the frame.
- Omni: the direction is a random vector in a cube, normalized. Directional: a random direction in a cone around
  `Direction`. The angle is at most `Spread` × 90 degrees.
- The position is direction × a random distance from `MinDistance` to `MaxDistance`. The velocity is direction × `Speed`.
  The world matrix of the emitter transforms both. If the emitter moves, the new particles are spread over its path.
- The life is `BaseLifeSpan` × (1 + `Randomness` × r), with r random from −1 to 1.
- An emitter with `Rate` 0 and no curve or clip that drives `Rate` creates no particles, unless game code starts it (guess).

### Movement

- If `IsDynamic` is 1, the positions are in world space. If it is 0, the matrix of the parent transforms them.
- Each frame: velocity += acceleration × time / `Mass`, then position += velocity × time.
- The age goes up by time / life. A particle with an age of more than 1 is removed.

### Ramps

- A ramp mapper gives `Values[0]` + (`Values[1]` − `Values[0]`) × ramp(age). Without a ramp it gives `Values[0]`.
- A color ramp mapper uses `Values[0]` and `Values[1]` in the same way for all channels. Without a ramp, `Values` is the
  color.
- Color, alpha, width, height and twist change with the age only if the flag in `PerParticle` is set. Without the flag, all
  particles use the value at age 0 (color, alpha) or `Values[0]` (width, height, twist).

### Sprites

- A sprite faces the camera. The engine adds ±`Width` and ±`Height` to the position in clip space, before the division by
  w. The half size in the world is `Width` × tan(horizontal field of view / 2) and `Height` × tan(vertical field of
  view / 2). The scale of the parents does not change it.
- The player camera has a horizontal field of view of 70 degrees and an aspect ratio of 1.23. A sprite is thus
  1.40 × `Width` wide and 1.08 × `Height` high.
- `Twist` turns the sprite, in radians, counterclockwise on the screen.
- The texture coordinates are (0, 0) at the bottom left and (1, 1) at the top right. With a twist they are the opposite:
  (1, 1) at the bottom left.

### Drawing and animation

- The `RenderMask` of all particle shapes is 2.
- Animation curves drive `Rate`, `Speed` and `Translate` of emitters. See [Animation](50-animation.md#driven-attributes).

## Unknown

See [Appendix D](D-unknown.md#particles).
