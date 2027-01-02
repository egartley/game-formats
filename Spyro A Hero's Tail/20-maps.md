# Maps

A map is a level, or a screen with a three-dimensional scene. It is a record in the table of maps of an [EDB](12-edb.md), and its class is 0x500.
It divides the space into zones, and places entities, sounds, paths and triggers in them. The axes are left-handed, see [Conventions](01-conventions.md#axes).

| Subpage | Subject |
|---|---|
| [Map objects](21-map-objects.md) | Placements, color sequences, paths, sounds |

## Layout

All offsets in a map are [relative](01-conventions.md#offsets). The arrays can have zeros before them, because some of them start at a multiple of 4 or 16.

### Map (136 + 132 × zone_count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | class | 0x500 |
| 0x04 | s32 | tree | Relative offset of the first TreeNode |
| 0x08 | s16 | path_count | |
| 0x0A | s16 | path_hash_count | Number of paths with a hashcode other than 0xFFFFFFFF. They are first in the array. |
| 0x0C | s32 | paths | Relative offset of the [paths](21-map-objects.md#path-80-bytes) |
| 0x10 | s16[2] | light_count | The first value is the number of lights. 0, except in `test_dp.edb`. |
| 0x14 | s32 | lights | Relative offset of the lights |
| 0x18 | s32 | count_18 | 0, except in `test_sj2.edb` and `titles.edb` |
| 0x1C | s32 | unknown_1C | Relative offset of `count_18` structures of 44 bytes |
| 0x20 | s32 | count_20 | 0, except in `hogwarts.edb` and `test_nb.edb` |
| 0x24 | s32 | unknown_24 | Relative offset of `count_20` structures of 76 bytes |
| 0x28 | s32 | count_28 | 0 in all files |
| 0x2C | s32 | unknown_2C | Relative offset of an empty array |
| 0x30 | s16 | sound_count | |
| 0x32 | s16 | zero | 0 |
| 0x34 | s32 | sounds | Relative offset of the [sounds](21-map-objects.md#sound-44-bytes) |
| 0x38 | s32 | portal_count | |
| 0x3C | s32 | portals | Relative offset of the portals |
| 0x40 | s32 | sky_count | |
| 0x44 | s32 | skies | Relative offset of a u32 array: local hashcodes of entities or [scripts](30-scripts.md) |
| 0x48 | s32 | placement_count | |
| 0x4C | s32 | placements | Relative offset of the [placements](21-map-objects.md#placement-60-bytes) |
| 0x50 | s32 | group_count | |
| 0x54 | s32 | groups | Relative offset of the color groups |
| 0x58 | s32 | triggers | Relative offset of the [trigger header](22-triggers.md#triggerheader-20-bytes) |
| 0x5C | u32 | mask | All bits that are set in the `mask` of a zone |
| 0x60 | u32[3] | zero | 0 |
| 0x6C | f32[3] | box_min | Lowest corner of the map |
| 0x78 | f32[3] | box_max | Highest corner of the map. In some files, zones are partly outside the box. |
| 0x84 | u32 | zone_count | 255 or less |
| 0x88 | Zone[zone_count] | | |

### Zone (132 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | reference | Index of the [reference](13-edb-records.md#zones) to the zone entity. It has the visible geometry of the zone. |
| 0x04 | s32 | settings | Relative offset of the ZoneSettings |
| 0x08 | s32 | light_count | 0, except in `test_dp.edb` |
| 0x0C | s32 | lights | Relative offset of a u16 array: indexes of lights |
| 0x10 | s32 | sound_count | |
| 0x14 | s32 | sounds | Relative offset of a u16 array: indexes of the sounds without flag 1 |
| 0x18 | s32 | portal_count | |
| 0x1C | s32 | portals | Relative offset of the PortalRef array |
| 0x20 | s32 | placements | Relative offset of a ZoneList |
| 0x24 | s32 | empty_list | Relative offset of a ZoneList that is empty in all files |
| 0x28 | s32 | unknown_28 | −1 in all files |
| 0x2C | u32 | section | Hashcode of the section with the zone entity, or 0 for the base part. The game replaces the hashcode with the index of the section. |
| 0x30 | u32 | mask | Bits for this zone. See `mask` in Map. |
| 0x34 | u32[3] | zero | 0 |
| 0x40 | u32[8] | hidden | One bit for each zone: bit `i & 31` of element `i >> 5`. The game does not look into zone `i` from this zone if the bit is 1. |
| 0x60 | f32[3] | box_min | Lowest corner of the zone. All portals of the zone are in the box. |
| 0x6C | f32[3] | box_max | Highest corner of the zone |
| 0x78 | u32 | channels | One bit for each `channel` in the ChannelSound array |
| 0x7C | s32 | channel_count | |
| 0x80 | s32 | channel_sounds | Relative offset of the ChannelSound array |

### TreeNode (32 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[4] | plane | Normal and distance |
| 0x10 | s16 | front | Index of the next node, or a zone. See Zone tree. |
| 0x12 | s16 | back | Index of the next node, or a zone |
| 0x14 | u32[3] | zero | 0 |

### Portal (68 bytes)

A portal is an opening between two zones. It is a flat shape with four corners.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[2] | zones | The two zones. The second one is −1 if the portal leads to a different map. |
| 0x04 | u16 | flags | 0 in all files. If flag 1 is set, channel sounds do not go through the portal. |
| 0x06 | u16 | zero | 0 |
| 0x08 | u32 | zero | 0 |
| 0x0C | f32 | distance | If the value is 1 or more, the game closes the portal at this distance, and fades in the picture on the last 3 units before it. 0 in all files. |
| 0x10 | s32 | picture | Relative offset of a PortalPicture, or 0 if there is none |
| 0x14 | f32[3][4] | corners | |

### PortalPicture (144 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | unknown_00 | 0x800 in all files |
| 0x04 | u32 | texture | Index of the texture |
| 0x08 | u32 | count | Number of vertices. 4 in all files. |
| 0x0C | u32 | render_flags | Values that look like [render flags](40-textures.md#render-flags) (guess) |
| 0x10 | PictureVertex[count] | | The corners of the portal, in any order |

### PictureVertex (32 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[4] | position | The fourth value is 1.0 |
| 0x10 | f32[2] | uv | Texture coordinates |
| 0x18 | u32 | zero | 0 |
| 0x1C | u8[4] | color | R, G, B, alpha |

### PortalRef (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | zone | The zone that has this list |
| 0x02 | s16 | other | The zone on the other side, or −1 for a different map |
| 0x04 | s16 | portal | Index of the portal |
| 0x06 | u8 | more | Number of entries after this one that lead to the same zone |
| 0x07 | u8 | side | See Portals |

### ZoneList (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | count | |
| 0x04 | s32 | placements | Relative offset of a u16 array: indexes of placements |
| 0x08 | s32 | box_tree | Relative offset of the first BoxNode. Its leaves have the same placements. |

### BoxNode (4 + 28 × child_count bytes, or 4 + 4 × item_count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | child_count | 0 if the node is a leaf |
| 0x01 | u8 | flags | All flags of the placements below this node |
| 0x02 | u16 | item_count | Leaf: number of placements. Other nodes: 0. |
| 0x04 | BoxChild[child_count] | | Nodes that are not leaves |
| 0x04 | BoxItem[item_count] | | Leaves |

| Structure | Offset | Type | Name | Description |
|---|---|---|---|---|
| BoxChild | 0x00 | s32 | node | Relative offset of a BoxNode |
| BoxChild | 0x04 | f32[3] | box_min | The game calculates the box again from the placements when it loads the zone |
| BoxChild | 0x10 | f32[3] | box_max | |
| BoxItem | 0x00 | u16 | placement | Index of the placement |
| BoxItem | 0x02 | u16 | flags | `flags` of the placement |

### ChannelSound (4 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | channel | 0 to 31 |
| 0x02 | u16 | sound | Index of a sound with flag 1 |

### ZoneSettings (72 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32 | fog_near | Distance where the fog starts |
| 0x04 | f32 | fog_far | Distance where the fog has its full amount |
| 0x08 | f32 | fog_far_amount | Amount of fog at `fog_far`: 0.0 is no fog, 1.0 is only fog |
| 0x0C | f32 | fog_near_amount | Amount of fog at `fog_near` |
| 0x10 | u32 | fog_method | The zone has fog if the value is not 0. 0 to 3 in all files. |
| 0x14 | f32 | unknown_14 | 0.0 or 1.0 |
| 0x18 | f32[2] | zero | 0.0 |
| 0x20 | u32 | flags | See Zone flags |
| 0x24 | u32 | zero | 0 |
| 0x28 | u8[4] | background_color | R, G, B, 0 |
| 0x2C | u8[4] | fog_color | R, G, B, 0 |
| 0x30 | u8[4] | unknown_30 | A color, FF FF FF 00 in nearly all zones |
| 0x34 | u8[4] | unknown_34 | A color, 80 80 FF 00 in nearly all zones |
| 0x38 | s32 | sky | Index of the sky, or −1 if the zone has none |
| 0x3C | u32 | unknown_3C | 0 in nearly all zones |
| 0x40 | s32 | color_group | Index of the color group for the geometry of the zone, or −1 |
| 0x44 | u32 | zero | 0 |

### ColorGroup (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | count | |
| 0x04 | s32 | placements | Relative offset of a u16 array: the indexes of all placements with this color group |

### Light (48 bytes)

Only `test_dp.edb` has a light. The names are guesses from its values.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | 0xFFFFFFFF |
| 0x04 | f32[3] | position | |
| 0x10 | u32 | unknown_10 | 0x40000001 |
| 0x14 | f32[3] | direction | 0.0, 0.0, 1.0 (guess) |
| 0x20 | u32 | unknown_20 | 0x00B40001 |
| 0x24 | u8[4] | color | R, G, B, alpha (guess) |
| 0x28 | f32 | radius | 10.0 (guess) |
| 0x2C | u32 | zero | 0 |

## Values

### Zone flags

| Flag | Description |
|---|---|
| 1 | The sky moves with the camera (guess) |
| 10000 | The game fills the screen with `background_color` |

## Rules

### Zone tree

The tree finds the zone of a position `p`. Start at node 0:

1. Calculate `d = normal · p + distance`.
2. Take `back` if `d` is less than 0, else `front`.
3. If the value is more than 0, it is the index of the next node. If not, it is the zone `−value`. Node 0 can never be a next node.

In some maps, the array also has nodes that no other node points to. The array has no count.

### Portals

- A zone has a PortalRef for each of its portals. A portal between two zones is in the lists of both zones.
- `side` gives the direction of the corners: calculate `n = (c1 − c0) × (c2 − c0)`, with the usual formula for a cross product.
  If `side` is 1, the vector `n` points into the zone that has the list. If it is 0, `n` points into the other zone.
- The game starts with the zone of the camera, and continues through each portal that is on the screen. It does not continue into a zone with a bit in `hidden`.
- For a portal with the zone −1, the game searches the other loaded maps for the nearest portal that also has −1.

### Zones without geometry

Zone 22 of the first map in `realm1a.edb` is empty. Its portal list has portals of other zones.

### Channel sounds

- The sounds of the zone with the camera have their own position, or none.
- The game also plays the channel sounds of zones that are up to four portals away, if no nearer zone has a sound for the same channel.
  They come from the nearest point of the portal.

## Example

`maptest.edb`, the only map. Offsets are from the start of the map.

```
0000  00 05 00 00      class            0x500
0004  0C 01 00 00      tree             0x04 + 0x10C = 0x110
0008  00 00 00 00      path_count 0, path_hash_count 0
      ...
0048  29 00 00 00      placement_count  41
004C  E4 03 00 00      placements       0x4C + 0x3E4 = 0x430
      ...
0084  01 00 00 00      zone_count       1
0088  01 00 00 00      zone 0: reference 1
008C  A4 00 00 00      settings         0x8C + 0xA4 = 0x130
      ...
0110  00 00 80 3F 00 00 00 00 00 00 00 00 00 00 00 00      plane 1.0, 0.0, 0.0, 0.0
0120  00 00 00 00      front 0 and back 0: zone 0 on both sides
```

## Unknown

See [Appendix D](D-unknown.md#maps).
