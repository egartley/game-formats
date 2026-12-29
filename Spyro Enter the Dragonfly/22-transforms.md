# Transforms

Four classes give a node a local matrix: `c6Transform`, `c6FullTransform`, `c6Joint` and `c6StaticTransform`. The
world matrix of a node comes from the local matrices along the hierarchy links. See
[Scene graph](20-scene-graph.md#link-8-bytes) and [Base classes](21-base-classes.md).

## Layout

### c6Transform (c6HierarchyBase + 62 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | vec3 | Translate | Position |
| 0x0C | vec3 | Rotate | Euler angles, radians |
| 0x18 | vec3 | Scale | Scale factors |
| 0x24 | quat | Quaternion | x, y, z, w. (0, 0, 0, 1) on all nodes that are not joints. |
| 0x34 | enum | RotateType | See Rotate type. 0 in all files. |
| 0x38 | enum | RotateOrder | See Rotate order. 0 in all files. |
| 0x3C | bool | InheritsTransform | True in all files. See Rules. |
| 0x3D | bool | GenerateShadowMap | False in all files |

`c6Emitter`, `c6Field`, `c6SpecularEnvNode`, `c6EnvironmentFog` and `c6Constraint` also derive from `c6Transform`.

### c6FullTransform (c6Transform + 72 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | vec3 | Shear | (0, 0, 0) in most nodes |
| 0x0C | vec3 | RotatePivot | Center of the rotation |
| 0x18 | vec3 | RotatePivotTranslate | Translation after the rotation |
| 0x24 | vec3 | ScalePivot | Center of the scale |
| 0x30 | vec3 | ScalePivotTranslate | Translation after the scale |
| 0x3C | vec3 | RotateAxis | Rotation before `Rotate`. Euler angles, radians. (0, 0, 0) in most nodes. |

### c6Joint (c6Transform + 60 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | quat | RotateOrient | Rotation before `Rotate` |
| 0x10 | quat | JointOrient | Rotation after `Rotate` |
| 0x20 | vec3 | ParentScaleInverse | 1 / `Scale` of the parent joint. See Rules. |
| 0x2C | vec3 | PreferredAngle | Only the code of `c6IKHandle` uses it. No file has a node of this class. |
| 0x38 | f32 | MotionSelector | Not used. 0 in all files. |

### c6StaticTransform (c6HierarchyBase + 64 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | mat4 | Matrix | The local matrix, row by row. The translation is in row 3. |

## Values

### Rotate type

| Value | Description |
|---|---|
| 0 | Angle. The game uses `Rotate`. |
| 1 | Quaternion. The game uses `Quaternion`, and calculates `Rotate` from it. |

### Rotate order

The first axis in the name is applied first.

| Value | Order |
|---|---|
| 0 | XYZ |
| 1 | YZX |
| 2 | ZXY |
| 3 | XZY |
| 4 | YXZ |
| 5 | ZYX |

## Rules

### World matrix

- `world(node) = local(node) · world(parent)`. The parent is the `Parent` of the link whose `Child` is the node.
- If `InheritsTransform` is false, the game does not calculate the world matrix of the node. No file has this case.
- A node of a class with no local matrix, such as a mesh or a `c6GraphLoader`, has `local = identity`. It has the
  world matrix of its parent.
- Some mesh nodes have a world matrix with a negative determinant (a mirror). No `c6GraphLoader` has one.

### Local matrices

The axis rotations for row vectors, with `c = cos a` and `s = sin a`:

```
Rx = | 1  0  0 |    Ry = | c  0 −s |    Rz = |  c  s  0 |
     | 0  c  s |         | 0  1  0 |         | −s  c  0 |
     | 0 −s  c |         | s  0  c |         |  0  0  1 |
```

- `R` is the product of the three axis rotations in `RotateOrder`. For XYZ, `R = Rx · Ry · Rz`.
- `c6Transform`: `local = S · R · T`. `S` is the scale matrix of `Scale`, and `T` is the translation by `Translate`.
- `c6FullTransform`: `local = T(−SP) · S · Sh · T(SP) · T(SPT) · T(−RP) · RA · R · T(RP) · T(RPT) · T(Translate)`.
  - `SP` is `ScalePivot`, `SPT` is `ScalePivotTranslate`, `RP` is `RotatePivot`, `RPT` is `RotatePivotTranslate`.
  - `Sh` is the identity with `m[1][0] = Shear.x`, `m[2][0] = Shear.y`, `m[2][1] = Shear.z`.
  - `RA` is the rotation of `RotateAxis`, in order XYZ.
- `c6Joint`: `local = S · Q(RotateOrient) · R · Q(JointOrient) · PSI · T`.
  - `Q` is the rotation matrix of a quaternion.
  - `PSI` is the scale matrix of `ParentScaleInverse`. It removes the scale of the parent joint.
  - When the `Scale` of a joint changes, the engine writes `1 / Scale` to `ParentScaleInverse` of its child joints.
- `c6StaticTransform`: `local = Matrix`.
- The values of a joint in the file are one pose of the skeleton. Skinned meshes are stored in their bind pose. See
  [Skinning](42-skinning.md).

## Example

The `c6Transform` node `Fill` in `test_lights.mrb` (`LOGO.CNK`). Offsets are from the start of the file.

```
046E  bb a7 74 e8                            NodeType           E874A7BB   c6Transform
0472  33 64 fe 10                            NodeID             0x10FE6433
0476  04 00 00 00 46 69 6c 6c                NodeName           "Fill"
047E  00 00 00 00 00 00 00 00                StartTime, EndTime 0.0, 0.0
0486  cd cd cd cd ...                        BoundingBoxMin ... BoundingSphereRadius: fill bytes
04AE  ff ff ff ff                            RenderMask         FFFFFFFF
04B2  01 00 00 00                            Visible            1
04B6  c6 42 02 c3 16 30 09 46 af 43 2c 42    Translate          (−130.261, 8780.02, 43.0661)
04C2  e1 51 96 3f bf d0 b3 bf 4a a6 64 bf    Rotate             (1.17437, −1.40481, −0.893162)
04CE  00 00 c8 42 00 00 c8 42 00 00 c8 42    Scale              (100, 100, 100)
04DA  00 00 00 00 00 00 00 00 00 00 00 00
      00 00 80 3f                            Quaternion         (0, 0, 0, 1)
04EA  00 00 00 00                            RotateType         0 (Angle)
04EE  00 00 00 00                            RotateOrder        0 (XYZ)
04F2  01                                     InheritsTransform  true
04F3  00                                     GenerateShadowMap  false
```

## Unknown

See [Appendix D](D-unknown.md#transforms).
