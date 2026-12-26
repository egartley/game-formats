# Shaders

A `c6PS2Shader` node gives the render passes of the meshes that use it. Each pass draws the mesh once, with one
texture and one framebuffer blend. See [Meshes](40-meshes.md) and
[Texture node](45-texture-node.md).

## Layout

### c6Shader (c6Base + 92 bytes + passes + 10 bytes)

`c6PS2Shader` has the same fields.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | argb | AmbientColor | |
| 0x10 | argb | Color | |
| 0x20 | argb | SpecularColor | |
| 0x30 | argb | IncandescenceColor | |
| 0x40 | f32 | Transparency | |
| 0x44 | f32 | Reflectivity | |
| 0x48 | f32 | Eccentricity | |
| 0x4C | f32 | SpecularRollOff | |
| 0x50 | f32 | GlowIntensity | |
| 0x54 | f32 | RefractionIndex | |
| 0x58 | s32 | NumberRenderPasses | 0 to 4 |
| 0x5C | RenderPass[NumberRenderPasses] | RenderPasses | |
| | ref | HighlightTexture | |
| | bool | Reflective | |
| | bool | ReflectsLights | |
| | bool | ReflectsEnvironment | |
| | bool | Refractive | See Screen copy |
| | bool | HasGlow | |
| | bool | HasTransparency | |

Offsets are from the end of the `c6Base` fields.

### RenderPass (14 + 116 × NumberBlendStages bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | NumberBlendStages | 1 in all files |
| 0x04 | Stage[NumberBlendStages] | Stages | |
| | enum | BlendOperation | Framebuffer blend. See Blend operations. |
| | bool[4] | PixelWriteMask | Write red, green, blue, alpha |
| | bool | FogEnabled | See [Lighting and fog](48-lighting.md#fog) |
| | bool | LightPass | Not used |

### Stage (116 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | ref | Texture | A `c6Texture`. Not 0 in all files. |
| 0x04 | Op | ColorOp | |
| 0x12 | Op | AlphaOp | |
| 0x20 | enum | TexCoordGenFunction | See Texture coordinate generators |
| 0x24 | mat4 | TexCoordTransform | Identity in all files |
| 0x64 | argb | ConstantColor | |

### Op (14 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | Arg1 | See Blend arguments |
| 0x04 | bool | Invert1 | False in all files |
| 0x05 | enum | BlendOp | See Blend operations |
| 0x09 | enum | Arg2 | |
| 0x0D | bool | Invert2 | False in all files |

### c6SpecularEnvNode (c6Transform + 5 + 8 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | NumberSpecularShaders | |
| 0x04 | ref[NumberSpecularShaders] | SpecularShaders | |
| | ref[NumberSpecularShaders] | SpecularHighlightTextures | |
| | bool | Default | |

## Values

### Blend arguments

| Value | Name |
|---|---|
| 0 | None |
| 1 | PreviousStage |
| 2 | ConstantColor |
| 3 | IteratedDiffuseColor: the vertex color after lighting |
| 4 | IteratedSpecularColor |
| 5 | TextureColor |
| 6 | ConstantAlpha |
| 7 | IteratedAlpha |
| 8 | TextureAlpha |

### Stage operations

The stage operations in the files, as (`Arg1`, `BlendOp`, `Arg2`):

| Op | Value |
|---|---|
| ColorOp | (TextureColor, Modulate, IteratedDiffuseColor) |
| ColorOp | (TextureColor, UseArg1, None) |
| AlphaOp | (TextureAlpha, Modulate, IteratedAlpha) |
| AlphaOp | (TextureAlpha, UseArg1, None) |
| AlphaOp | (IteratedAlpha, UseArg1, None) |

### Blend operations

The same enumeration is used by `BlendOp` in a stage and by `BlendOperation` in a pass. For a pass, the game sets the
GS ALPHA register: `out = (A − B) × C + D`. `Cs` and `As` are the color and alpha of the pass, and `Cd` and `Ad` are
the color and alpha in the framebuffer. Alpha 0x80 = 1.0.

| Value | Name | Pass result |
|---|---|---|
| 1 | UseArg1 | `Cs` |
| 3 | Add | `Cs + Cd` |
| 5 | SignedAdd2x | `(Cd − Cs) × 255 / 128`. No file uses it. |
| 6 | Subtract | `Cd − Cs`. No file uses it. |
| 8 | Modulate | `Cs × Ad`. No file uses it. |
| 9 | Modulate2x | `Cs`. See Rules. |
| 12 | BlendOnTextureAlpha | `(Cs − Cd) × As + Cd`. No file uses it. |
| 15 | BlendOnSourceAlpha | `(Cs − Cd) × As + Cd` |
| 28 | SrcPlusDstXSrcAlpha | `Cd × As + Cs`. No file uses it. |
| 29 | SrcXDstAlphaPlusDst | `Cs × Ad + Cd` |
| 30 | SrcXSrcAlphaPlusDst | `Cs × As + Cd` |
| 31 | DstXDstAlpha | `Cd × Ad`. No file uses it. |
| 32 | No name | `Cd × As`. No file uses it. |

The other names of the enumeration are 0 None, 2 UseArg2, 4 SignedAdd, 7 AddSmooth, 10 Modulate4x,
11 BlendOnIteratedAlpha, 13 BlendOnFactorAlpha, 14 BlendOnTextureAlphaPm, 16 BlendOnPreviousAlpha,
17 BlendOnLodFactor, 18 PreModulate, 19 ModulateAlphaAddColor, 20 ModulateColorAddAlpha, 21 ModulateInvAlphaAddColor,
22 ModulateInvColorAddalpha, 23 BumpEnvMap, 24 BumpEnvMapLuminance, 25 DotProduct, 26 EmbossMap1, 27 EmbossMap2.

### Texture coordinate generators

`VU mode` is the mode that the game gives to the VU1 program.

| Value | Name | VU mode |
|---|---|---|
| 0 | None. No file uses it. | 0 |
| 1 | UseTexCoord0: the texture coordinates of the mesh | 1 |
| 2 | UseTexCoord1. No file uses it. | 5 |
| 19 | PerspectiveProjection. No file uses it. | 3 |
| 20 | SphereReflectionMap | 2 |
| 27 | SpecularLightMap. No file uses it. | 2 |
| 28 | EmbossBumpOffset. No file uses it. | 4 |
| 30 | No name. Heat haze. | 7 |
| 31 | No name. No file uses it, but the game sets it for `Refractive` shaders. | 4 |
| 32 | No name. No file uses it. | 6 |

All other values give VU mode 0. Their names are in the executable table `c6TexCoordGenFnName`.

## Rules

### Passes

- The game draws the passes of a shader in order. Each pass sets its texture, texture matrix, coordinate generator,
  stage operations, blend, constant color, fog, lighting and write mask.
- A pass with `PixelWriteMask` (false, false, false, true) writes only alpha. Such a pass has
  `FogEnabled` and `LightPass` false. All other passes write all four channels.
- The GS writes the alpha of each pass to the framebuffer. Thus a pass with `SrcXDstAlphaPlusDst` uses the alpha of
  the earlier passes as a mask. This is why many opaque textures have alpha: it masks a later reflection pass.
- A blend operation that has no entry in the GS table of the game, such as Modulate2x, gives ALPHA 0. The result is
  `Cs`.
- A typical shader has a base pass with `UseArg1`, then a reflection pass with `SphereReflectionMap` and
  `SrcXDstAlphaPlusDst` or `Add`. Sometimes an alpha-only pass is between them.

### Generated coordinates

`N` is the normal in view space, with length 1. X points right, Y up and Z to the camera. `sx` and `sy` are the position of
the vertex on the screen, from −1 (left, bottom) to 1 (right, top).

| VU mode | u | v |
|---|---|---|
| 2 (sphere map) | `(Nx + 1) / 2` | `(Ny + 1) / 2` |
| 4 (bump offset) | `0.5 + sx / 2 + 0.03 · Nx` | `0.5 − sy / 2 + 0.03 · Nz` |
| 6 (sphere map XZ) | `(Nx + 1) / 2` | `(Nz + 1) / 2` |
| 7 (heat haze) | `0.4775 + sx / 2 + 0.015 · r` | `0.4775 − sy / 2 + 0.015 · r` |

- `r` is a new random number from 1 to 2 for each coordinate of each vertex.
- These modes do not use the texture coordinates of the mesh. They do not use the texture matrix, so UV transforms and UV
  animation have no effect.

### Screen copy

- The game has one texture of 256 × 256 pixels with a copy of the full screen.
- For a shader whose first pass has generator 30, the game replaces the texture of the pass with the screen copy, and sets
  the blend operation to 15 (BlendOnSourceAlpha). The texture in the file is a placeholder with one color. Portal
  windows, bubbles, torches and electric spheres use this.
- For a shader with `Refractive` true, the game does the same, and sets the generator of the first pass to 31. The water of
  some levels uses this. The effect is a refraction that depends on the normal.
- The game copies the screen while it draws the scene: after the first phases, and again before the phase for 0x100.

### Main pass

A renderer that draws only one pass can use this rule (guess: it is not a rule of the game). The main pass is the
first pass with `TexCoordGenFunction` 0 or 1 and with at least one of red, green and blue in `PixelWriteMask`.

### Draw order

- `c6SceneGraph::Render` draws the shaders in phases. Each phase sets a render mask. A shader takes part in a phase if
  the OR of the `RenderMask` values of its meshes has a bit in common with that mask.
- The first phase includes bit 4. It draws with depth write on and alpha test ALWAYS.
- The phase for bit 0x40 uses alpha test GEQUAL 0x40, writes only the framebuffer when the test fails, and writes
  depth.
- The phases for 0x8A and 0x10 draw with depth write off. The phases for 0x100 and 0x20 come later.
- The game sorts the shader list once, by the texture of the first pass. It does not sort by depth.
- All visible level meshes have `RenderMask` 4. Thus all level shaders draw in the first phase, with depth write on and
  no alpha test, also when they blend.

## Example

The shader `test_lambert3` in `logos.mrb` (`LOGO.CNK`). Offsets are from the start of the file.

```
039E  ed 46 ba 47                 NodeType            47BA46ED   c6PS2Shader
03A2  a0 80 6c 4a                 NodeID              0x4A6C80A0
03A6  0d 00 00 00 74 65 73 74 ... NodeName            "test_lambert3"
03B7  00 00 80 41 44 44 80 41     StartTime, EndTime  16.0, 16.0333
03BF  00 ... 00                   AmbientColor        (0, 0, 0, 0)
03CF  00 00 80 3f ...             Color               (1, 1, 1, 1)
03DF  00 ... 00                   SpecularColor, IncandescenceColor, Transparency ... GlowIntensity: 0
0413  00 00 80 3f                 RefractionIndex     1.0
0417  02 00 00 00                 NumberRenderPasses  2
041B  01 00 00 00                 Pass 0: NumberBlendStages 1
041F  07 26 b0 bf                   Texture           0xBFB02607 "logos_test_lambert3_Logostest_file2_AlphaFactor127"
0423  05 00 00 00 00 08 00 00 00
      03 00 00 00 00                ColorOp           (TextureColor, Modulate, IteratedDiffuseColor)
0431  08 00 00 00 00 08 00 00 00
      07 00 00 00 00                AlphaOp           (TextureAlpha, Modulate, IteratedAlpha)
043F  01 00 00 00                   TexCoordGenFunction  1 (UseTexCoord0)
0443  00 00 80 3f ...               TexCoordTransform identity
0483  00 ... 00                     ConstantColor     (0, 0, 0, 0)
0493  01 00 00 00                   BlendOperation    1 (UseArg1)
0497  01 01 01 01                   PixelWriteMask    all
049B  01 01                         FogEnabled, LightPass   true, true
049D  01 00 00 00                 Pass 1: NumberBlendStages 1
04A1  8c 02 b9 3f                   Texture           0x3FB9028C "logos_test_lambert3_Logostest_file2"
04A5  ...                           ColorOp (TextureColor, UseArg1), AlphaOp (TextureAlpha, UseArg1)
04C1  01 00 00 00                   TexCoordGenFunction  1
0515  03 00 00 00                   BlendOperation    3 (Add)
0519  01 01 01 01 01 00             PixelWriteMask all; FogEnabled true; LightPass false
051F  00 00 00 00                 HighlightTexture    0
0523  00 00 00 00 00 00           Reflective ... HasTransparency: false
```

Both textures name the same PXT file, `E6583DCC.PXT`.

## Unknown

See [Appendix D](D-unknown.md#shaders).
