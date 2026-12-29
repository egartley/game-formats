# Particles

A `c6ParticleShape` holds a particle system with its initial particles. A `c6Emitter` creates particles, and a
`c6Field` moves them. See
[Scene graph](20-scene-graph.md) and [Transforms](22-transforms.md).

In each table, offsets are from the end of the fields of the parent class.

## Layout

### c6ParticleShape (c6Shape)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | RenderType | See [Render types](#render-types) |
| 0x04 | f32 | BaseLifeSpan | Life of a particle in seconds. 2147483648 is a life without an end. See [Creation](#creation). |
| 0x08 | f32 | Randomness | Random part of the life. See [Creation](#creation). |
| 0x0C | f32 | Mass | 1.0 in all files. See [Movement](#movement). |
| 0x10 | bool | IsDynamic | If false, the particles never move or age. See [Movement](#movement). |
| 0x11 | u32 | PerParticle | See [Per-particle flags](#per-particle-flags) |
| 0x15 | enum | CollisionType | 0 in all files. See [Collision types](#collision-types). |
| 0x19 | u32 | nMaxCollisionObjects | 0 in all files |
| 0x1D | u32 | nCollisionObjects | 0 in all files |
| 0x21 | ref[nCollisionObjects] | CollisionObjects | Objects that the particles hit |
| | f32[nCollisionObjects] | CollisionResilience | One value for each object |
| | f32[nCollisionObjects] | CollisionFriction | One value for each object |
| | f32 | DynamicsWeight | Not used |
| | f32 | Conserve | Not used |
| | ref | Shader | [Shader](47-shaders.md) of the particles |
| | f32 | LevelOfDetail | Not used |
| | bool | ColorAccum | Not used |
| | bool | UseLighting | The lights change the color of sprites |
| | bool | EmissionInWorld | If true, the game converts the position of a new particle from world space to the space of the particle shape |
| | f32 | InheritFactor | Part of the velocity of the emitter that a new particle gets |
| | f32 | LineWidth | Size of points, width of streaks |
| | f32 | TailFade | Only for streaks. The alpha of the tail is `TailFade` × the alpha of the particle. |
| | f32 | TailSize | Only for streaks. The tail is at position − velocity × `TailSize`. |
| | u32 | MultiCount | Only for multi-points and multi-streaks. 10 in all files. |
| | f32 | MultiRadius | Only for multi-points and multi-streaks. 0.3 in all files. |
| | u32 | Count | Number of particles, `N` |
| | u32 | MaxCount | No particle is created while `Count` has this value |
| | bool | SaveInitialState | At a restart, the particles in the file come back. If false, a restart removes all particles. |
| | ColorRampMapper | ColorRamp | Color for each age. See [Ramps](#ramps). |
| | RampMapper | TransparencyRamp | Alpha for each age. See [Ramps](#ramps). |
| | RampMapper | WidthRamp | Width for each age. See [Ramps](#ramps). |
| | RampMapper | HeightRamp | Height for each age. See [Ramps](#ramps). |
| | RampMapper | TwistRamp | Twist for each age. See [Ramps](#ramps). |
| | vec3[N] | Positions | Positions of the particles |
| | argb[N] | Colors | Only if flag 1 is in `PerParticle` |
| | vec3[N] | Velocitys | Velocities, in units per second |
| | vec3[N] | Accelerations | 0 in all files |
| | f32[N] | Widths | Only if flag 2 is in `PerParticle` |
| | f32[N] | Heights | Only if flag 4 is in `PerParticle` |
| | f32[N] | Twists | Only if flag 8 is in `PerParticle` |
| | f32[N] | Ages | Age as a part of the life, from 0 (new) to 1 (end) |
| | f32[N] | AgeRates | 1 / life in seconds |
| | ref | Emitter | 0 in all files. The emitter names its particle shape. |
| | u32 | FieldConnections | Number of fields |
| | ref[FieldConnections] | Fields | The `c6Field` nodes that move the particles |
| | u32 | nSprings | Number of springs between particles. 0 in all files. |
| | s32[nSprings] | SpringPoint0 | First particle of each spring |
| | s32[nSprings] | SpringPoint1 | Second particle of each spring |
| | f32[nSprings] | SpringRestLengths | Length of each spring at rest |
| | f32 | SpringDamping | 0 in all files |
| | f32 | SpringStiffness | 0 in all files |
| | s32 | SolverOversampling | 1 in all files |
| | bool | HasGoal | False in all files |
| | ref | GoalMesh | Only if `HasGoal` |
| | u32 | NumberWeights | Only if `HasGoal` |
| | f32[NumberWeights] | GoalWeights | Only if `HasGoal` |
| | u32 | NumberIndexMapEntries | Only if `HasGoal` |
| | u16[NumberIndexMapEntries] | IndexMap | Only if `HasGoal` |

### ColorRampMapper (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[3] | Values | See [Ramps](#ramps) |
| 0x0C | ref | ramp | A `c6ColorRamp`. See [Animation](50-animation.md). |

### RampMapper (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[2] | Values | See [Ramps](#ramps) |
| 0x08 | ref | ramp | A `c6Ramp` |

### c6Emitter (c6Transform + 72 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | EmitterType | See [Emitter types](#emitter-types) |
| 0x04 | f32 | Rate | Particles per second |
| 0x08 | vec3 | Direction | Only for type Directional |
| 0x14 | f32 | MinDistance | Smallest distance of a new particle from the emitter |
| 0x18 | f32 | MaxDistance | Largest distance |
| 0x1C | f32 | Spread | Only for type Directional. 0 is one direction, 1 is a half sphere. |
| 0x20 | f32 | Speed | Units per second |
| 0x24 | f32 | SpeedRandom | Not used |
| 0x28 | argb | Color | Not used |
| 0x38 | f32 | Size | Not used |
| 0x3C | f32 | LifeSpan | 1.0 in all files. The emitter creates no particles in a frame that is longer than this time in seconds. |
| 0x40 | ref | ParticleShape | The `c6ParticleShape` that gets the new particles. 0 in some emitters. |
| 0x44 | ref | EmissionObject | 0 in all files |

### c6Field (c6Transform + 68 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | FieldType | See [Field types](#field-types) |
| 0x04 | f32 | Magnitude | Strength |
| 0x08 | f32 | Attenuation | Exponent of the falloff |
| 0x0C | vec3 | Direction | Direction of the acceleration or of the air |
| 0x18 | f32 | Speed | Only for type Air. 1.0 in all files. |
| 0x1C | f32 | Inherit | Not used |
| 0x20 | f32 | Spread | Only for type Air. 1.0 in all files. |
| 0x24 | f32 | MinDistance | Only for type Newton. 0 in all files. |
| 0x28 | f32 | MaxDistance | See [Field types](#field-types) |
| 0x2C | f32 | Frequency | Only for type Turbulence. 1.0 in all files. |
| 0x30 | f32 | Phase | Only for type Turbulence. 0 in all files. |
| 0x34 | f32 | Type | Only for type Radial. 0 in all files. |
| 0x38 | bool | UseAttenuation | Not used |
| 0x39 | bool | UseDirection | Only for type Drag. False in all files. |
| 0x3A | bool | UseSpeed | Not used |
| 0x3B | bool | UseInherit | Not used |
| 0x3C | bool | UseSpread | Only for type Air. False in all files. |
| 0x3D | bool | UseMinDistance | Not used |
| 0x3E | bool | UseMaxDistance | The field has no effect on particles that are farther than `MaxDistance` |
| 0x3F | bool | UseFrequency | Not used |
| 0x40 | bool | UsePhase | Not used |
| 0x41 | bool | InheritVelocity | Only for type Air. False in all files. |
| 0x42 | bool | InheritRotation | Not used |
| 0x43 | bool | UseComponentOnly | Only for type Air. False in all files. |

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

### Collision types

| Value | Name |
|---|---|
| 0 | None |
| 1 | Die |
| 2 | Reflect |
| 3 | Split |

### Emitter types

| Value | Name | Direction of the new particles |
|---|---|---|
| 0 | Directional | In a cone around `Direction` |
| 1 | Omni | All directions |

### Field types

`d` is the distance from the field to the particle. `att` is `Attenuation`. Each field adds an acceleration.

| Value | Name | Acceleration |
|---|---|---|
| 0 | Air | `(Direction × Magnitude − velocity) × Speed × (1 − d / MaxDistance)^att`, with `Speed` limited to 1. No effect if `MaxDistance` is less than 0. |
| 1 | Drag | No file uses it. |
| 2 | Gravity | `unit(Direction) × Magnitude`. With `UseMaxDistance`, the game divides it by `(1 + d)^att`. |
| 3 | Newton | No file uses it. |
| 4 | Radial | `Magnitude × falloff`, away from the field. The falloff is `(1 − d / MaxDistance)^att` for `Type` 0 and `1 / (1 + d)^att` for `Type` 1. The game blends the two for values between 0 and 1. |
| 5 | Turbulence | `noise(p × Frequency) × Magnitude / (1 + d)^att`. `p` is the position of the particle from the field. The game adds `Phase` to z. |
| 6 | Uniform | No file uses it. |
| 7 | Vortex | No file uses it. |

## Rules

### Creation

- An emitter creates `Rate` × time particles. It keeps the fraction for the next frame. The new particles of a frame are
  spread over the time of the frame.
- Omni: the direction is a random vector in a cube, normalized. Directional: a random direction in a cone around
  `Direction`. The angle is at most `Spread` × 90 degrees.
- The position is direction × a random distance from `MinDistance` to `MaxDistance`. The velocity is direction × `Speed`.
  The world matrix of the emitter transforms both. If the emitter moves, the new particles are spread over its path.
- The life is `BaseLifeSpan × (1 + Randomness × r)`. `r` is a random number from −1 to 1.
- In most emitters, a clip or a curve drives `Rate`. Some emitters have `Rate` 0 and nothing that drives it. They probably create
  no particles (guess).

### Movement

- If `IsDynamic` is true, the positions are in world space. If it is false, the matrix of the parent transforms them.
- In each frame, the game adds `acceleration × time / Mass` to the velocity. Then it adds `velocity × time` to the position.
- The age goes up by time / life. A particle with an age of more than 1 is removed.

### Ramps

- A ramp mapper gives `Values[0] + (Values[1] − Values[0]) × ramp(age)`. Without a ramp, it gives `Values[0]`.
- A color ramp mapper uses `Values[0]` and `Values[1]` in the same way for all channels. Without a ramp, `Values` is the
  color.
- Color, alpha, width, height and twist change with the age only if the flag in `PerParticle` is set. Without the flag, all
  particles use the value at age 0 (color, alpha) or `Values[0]` (width, height, twist).

### Sprites

- A sprite faces the camera. The engine adds ±`Width` and ±`Height` to the position in clip space, before the division by
  `w`. The half size in the world is `Width` × tan(horizontal field of view / 2) and `Height` × tan(vertical field of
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
