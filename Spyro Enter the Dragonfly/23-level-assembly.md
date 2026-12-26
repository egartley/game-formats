# Level assembly

A level is a tree of graphs. The root graph includes other graphs with `c6GraphLoader` nodes, and these can include
more graphs. Each graph has one MSH file with the geometry of its meshes. See [Scene graph](20-scene-graph.md) and
[CNK archive](10-cnk.md).

## Layout

### c6GraphLoader (c6Base + 4 + length bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | string | Filename | The MRB file to load, for example `DDOJO_ENVI.mrb` |

Offsets are from the end of the `c6Base` fields.

## Values

### Root graphs

The `File` line of the [world definition](14-world-definition.md) names the root graph.
The root graph of a level is the graph that no other graph includes and that has the largest tree of includes. This table gives the root graphs of the levels, demos and minigames.

| CNK | Root graph |
|---|---|
| `THE_HUB` | `the_hub.mrb` |
| `L_1_DD` | `ddojo.mrb` |
| `L_2_CC` | `ccc2.mrb` |
| `L_3_LI` | `lisland.mrb` |
| `L_4_C9` | `c9_main.mrb` |
| `L_5_MM` | `mm.mrb` |
| `L_6_HM` | `hmarsh.mrb` |
| `L_7_TD` | `td.mrb` |
| `L_8_JJ` | `jjungle.mrb` |
| `BOSS` | `boss_arena_main.mrb` |
| `DEMO1` | `dd_speedway.mrb` |
| `DEMO2` | `cufo.mrb` |
| `DEMO3` | `ccc_platform_main.mrb` |
| `DEMO4` | `mmball.mrb` |
| `MG_C9_S` | `cloud_spitfire_main.mrb` |
| `MG_C9_W` | `c9_speedway.mrb` |
| `MG_CC_C` | `cufo.mrb` |
| `MG_CC_P` | `ccc_platform_main.mrb` |
| `MG_DD_T` | `ddtg.mrb` |
| `MG_DD_W` | `dd_speedway.mrb` |
| `MG_HM_L` | `hm_slide_main.mrb` |
| `MG_HM_T` | `hm_tankmg.mrb` |
| `MG_JJ_C` | `jj_climbing_mg_main.mrb` |
| `MG_JJ_L` | `jj_slide_main.mrb` |
| `MG_LI_D` | `drum_mg_main.mrb` |
| `MG_LI_M` | `la_manta_mg_main.mrb` |
| `MG_MM_L` | `mm_slide_mg.mrb` |
| `MG_MM_S` | `mmball.mrb` |
| `MG_TD_P` | `td_platform2_main.mrb` |
| `MG_TD_W` | `td_speedway.mrb` |

The other graphs that no graph includes are characters, collectables and effects. Entities load them. See
[Entities](24-entities.md).

## Rules

### Includes

- A `c6GraphLoader` loads the graph `Filename` from the same CNK. Lowercase the name, then find its hash in the CNK
  TOC. All includes resolve in the same CNK.
- The game creates each `c6GraphLoader` as a `SpyroNodeLoader`.
- The included graph is placed under the `c6GraphLoader`. Its world matrices are relative to the world matrix of the
  `c6GraphLoader` node. A `c6GraphLoader` has no local matrix, so this is the world matrix of its parent.
- The same graph can be included many times, for example a lantern or a tree. Each include makes a new instance.
- No file has a cycle of includes.

### Lights

The [world definition](14-world-definition.md) text names the light files of the level. See [Light kits](48-lighting.md#light-kits).

### Collision

- A `c6GraphLoader` in the main graph of the level loads the graph with the `c6CollisionBSP`. The game finds the BSP by its
  class, not by a name. See [Level collision](60-collision.md#level-collision).
- The `VariableSurface` line of the world definition text sets surfaces that change during the game. See
  [Variable surfaces](60-collision.md#variable-surfaces).

### MSH file of a graph

- The MSH file of a graph has the file id `hash("%08x.msh" % graph_id)`. `graph_id` is the CNK id of the MRB file.
- All graphs have an MSH member in the same CNK. A graph with no meshes has an MSH member of size 0.
- The mesh nodes of a graph point into its MSH file with `MeshOffset`. See [Meshes](40-meshes.md).

## Example

The `c6GraphLoader` node `DDOJO_ENVIGraphDDOJO_ENVI` in `ddojo.mrb` (`L_1_DD.CNK`). Offsets are from the start of
the file.

```
7AB8  4e 5d 9c f8              NodeType     F89C5D4E   c6GraphLoader
7ABC  77 a2 46 f5              NodeID       0xF546A277
7AC0  19 00 00 00 44 44 ...    NodeName     "DDOJO_ENVIGraphDDOJO_ENVI"
7ADD  00 00 00 00              StartTime    0.0
7AE1  00 00 00 00              EndTime      0.0
7AE5  0e 00 00 00 44 44 4f 4a
      4f 5f 45 4e 56 49 2e 6d
      72 62                    Filename     "DDOJO_ENVI.mrb"
```

The game loads `ddojo_envi.mrb` from `L_1_DD.CNK`, and its MSH file `hash("%08x.msh" % hash("ddojo_envi.mrb"))`.
