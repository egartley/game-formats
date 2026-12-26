# Spyro: Enter the Dragonfly (PS2, SLUS-20315)

This reference describes the level data of the game: the archives, scene graphs, geometry, textures, shaders,
lighting, entities, animation, collision and sound. It also describes the behavior that the data defines: state machines,
mechanisms, minigames, projectiles, conversations, and what plays each sound. It does not describe other behavior of the
game.

Review the [Conventions](01-conventions.md) and [Glossary](02-glossary.md) pages first.

## Data map

```
SLUS_203.15                          executable (SLUS_2~1.MAP: its link map)
SPYRODAT/CHUNKS*/<NAME>.CNK          CNK archive: one level, minigame, transition, cutscene or screen
├── TOC                              file id → offset, size
├── <name>.mrb                       scene graph
│   ├── nodes                        transforms, meshes, shaders, textures, lights, curves, custom nodes, ...
│   ├── hierarchy links              parent → child
│   └── connections                  curve → driven attribute
├── <graph id>.msh                   geometry of one scene graph: VIF batches
│   └── batch                        positions, normals, colors, texture coordinates, strips
├── <key>.ani                        external animation of a clip
├── <CNK>.txt                        world definition: root graph, lights, lists, effects (text)
├── <CNK>_msh.hdl + .sec             preload cache: copies of .msh members
├── <CNK>_ani.hdl + .sec             preload cache: copies of .ani members
├── <name>.vag                       sound effect or voice (mono)
├── <name>.ilv                       music (stereo)
├── <CNK>.spi + <CNK>.spu            index and data of all sound effects
├── <name>.scr                       conversation script (text)
├── sound and dialog lists           text: sound ID → file, volume, rate, flags
├── pxttoccoag.zzz + pxtcoag.zzz     texture bundle
│   └── <NAME>.PXT                   GS upload packet: palette, mipmap levels
├── mrbtoccoag.zzz + mrbcoag.zzz     scene graph bundle: copies of the .mrb members
├── agrtoccoag.zzz + agrcoag.zzz     AGR bundle: text files
└── edftoccoag.zzz + edfcoag.zzz     EDF bundle: entity definitions (text)
```

A level loads like this: the world definition names the root `.mrb` file. The root `.mrb` file
includes other `.mrb` files. Each mesh node points into the `.msh` file of its graph, and names its shaders. Each shader
names textures. Each texture node names `.PXT` files in the texture bundle.

## Pages

| Page | Subject | Subpages |
|---|---|---|
| [Conventions](01-conventions.md) | Notation, types, scales, axes | |
| [Glossary](02-glossary.md) | Terms | |
| [CNK archive](10-cnk.md) | The archive format and its table of contents | Filename hash, Bundles, Preload cache, World definition |
| [Scene graph](20-scene-graph.md) | MRB files: nodes, links, connections, classes | Base classes, Transforms, Level assembly, Entities, EDF files, AGR files, Mechanisms and platforms, Minigames, Other nodes |
| [AI states](30-ai-states.md) | State machines of entities: states, flows, conditions, movement, actions | AI actions, Conversation scripts, Projectiles and shrapnel |
| [Meshes](40-meshes.md) | Mesh nodes and their geometry | MSH geometry, Skinning |
| [Textures](44-textures.md) | PXT files | Texture node |
| [Shaders](47-shaders.md) | Render passes, blending, draw order | |
| [Lighting and fog](48-lighting.md) | Lights, vertex lighting, fog | |
| [Particles](49-particles.md) | Particle shapes, emitters, fields | |
| [Animation](50-animation.md) | Curves, clips, connections, `.ani` names | |
| [Collision](60-collision.md) | Collision shapes, BSP tree, tests and surface types | Entity collision |
| [Sound files](70-sound.md) | VAG, ILV, SPI and SPU files, ADPCM blocks | Sound lists, Use of sounds, Volume of sounds |

## Appendices

| Page | Subject |
|---|---|
| [A: Archives](A-archives.md) | The CNK files and their contents |
| [B: Run-time structures](B-runtime.md) | Structures in memory, global addresses |
| [C: Evidence](C-evidence.md) | Code addresses and data checks |
| [D: Unknown](D-unknown.md) | Open questions |
