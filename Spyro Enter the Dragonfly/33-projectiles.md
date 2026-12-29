# Projectiles and shrapnel

[EDF files](26-edf.md) also define projectiles (things that are shot, thrown or picked up) and shrapnel (pieces of a broken
object). An entity names these files, for example in [`Projectile_Control`](32-ai-actions.md) and `Shrapnel_Control`.

## Projectiles

A projectile file has one or more `ProjectileInfo` sections and no `Type`.

### Model

| Entry | Values | Description |
|---|---|---|
| `Name` | string | Name of the projectile. It must be unique in the level. |
| `MRB` | string | Model |
| `Shadow` | string | Model of the shadow |
| `MaxOnScreen` | number | Number of copies that the game creates. No more can exist at a time. |
| `DUPLICATE_GRAPH` | | Each copy has its own model. Animated models need this. |

### Flight

| Entry | Values | Description |
|---|---|---|
| `SpeedRange` | 2 numbers | Minimum and maximum speed in units per second. Default 500, 500. |
| `ArcRange` | 2 numbers | Angle in degrees that is added to the elevation |
| `SpreadRange` | 2 numbers | Angle in degrees that is added to the heading |
| `Gravity` | number | Change of the vertical speed in units per second². Negative is down. Default 200. |
| `FlightTime` | number | Seconds until the projectile explodes. Default 15. |
| `Interval` | number | Seconds between two shots. Default 1. |
| `AIM_AT_PLAYER` | | Flies to a point 120 units above the position of the player |
| `RADIAL` | | Launches all free copies at equal angles about the vertical axis |
| `TRACK_TARGET` | 0 to 3 numbers | Follows a target: full angle of the search cone in degrees, distance in meters, time in seconds. Defaults 90, 50, 10000. |
| `TrackNode` | string | Flies to this node of the level. The string has the names of two nodes: `parent/child`. |
| `ALWAYS_ON` | | The projectile is visible at every distance. Without it, a projectile that is more than about 14,142 units from the player is not visible. |

The game selects a random value from each range. `ArcRange` and `SpreadRange` apply only to a launch with a direction, not to a launch from
the node of a vehicle. A projectile that follows a target has no gravity.

A projectile of an enemy follows the player: only the time of `TRACK_TARGET` applies. A projectile of the player follows the target in
the cone.

### Contact

| Entry | Values | Description |
|---|---|---|
| `CollisionRadius` | number | Radius in units. Default 30. Below 1, the projectile does not hit entities. |
| `Bounces` | number | Number of bounces before it explodes. Default 0. |
| `NO_DAMPEN_ON_BOUNCE` | | Keeps 80% of its speed in a bounce and does not come to rest |
| `EXPLODE_ON_GROUND` | | Explodes on the ground, but bounces from walls |
| `Damage` | word | Attack keyword for the entities that it hits. Default `Flame`. |
| `DamageAmount` | number | Health that the player loses. Default 1. |
| `Poof` | string | Effect MRB of the explosion |
| `Shrapnel` | string | Shrapnel file of the explosion |
| `LaunchSound`, `ExplodeSound` | number | [Sound](72-sound-users.md) IDs |
| `Life` | number | Seconds that the projectile stays after it comes to rest. Default 100000. |

On the ground, a projectile keeps half of its speed in a bounce and comes to rest when it is slow. Ground is a surface with a normal y of more
than 0.6. A projectile with no `Poof`, `Shrapnel` or `Damage` does not count its bounces.

If the shield of the player is on, the projectile bounces off. Then it is a projectile of the player.

### Pickups

A projectile that is at rest can be a pickup. The player collects it at `CollisionRadius` plus the radius of the player.

| Entry | Values | Description |
|---|---|---|
| `SpitName`, `Count` | string, number | The player can spit the projectile with this `Name`, `Count` times |
| `CollectType` | word | What the player gets. See the table below. |
| `Value` | number | See the table below |
| `TargetValue` | number | Only for `Ladybug`. When the player has this number of points, the game sets `TargetWorldFlag`. No file uses it. |
| `TargetWorldFlag` | 2 numbers | [World flag](30-ai-states.md#world-flag). The game does not create an `Inventory` pickup if the flag is set. |
| `IconName` | string | EDF file of the inventory item |
| `ADD_TO_COLLECTABLE_LIST` | | The game keeps the copies in a separate list, probably the list that [`Ladybug_Collectable`](30-ai-states.md#movement) searches (guess). No file uses it. |

| `CollectType` | Value | What the player gets | `Value` entry |
|---|---|---|---|
| `Ladybug` | 5 | Points. No file uses it. | Number of points |
| `Inventory` | 10 | The item in `IconName` | Not used |
| `Countable` | 11 | 1 in a [counter of the level](14-world-definition.md#counters). `MaxOnScreen` is added to the total of the counter. | Number of the counter, 0 to 2 |

### Example

The pickup from `speedwayrocket.edf`. The second section of the file defines the projectile that the player spits.

```
ProjectileInfo
{
    MRB:         "idle_rocket.mrb"
    Name:        "SPEEDWAYROCKET"
    SpitName:    "SPEEDWAYROCKETPROJECTILE"
    Count:       1
    DUPLICATE_GRAPH
    MaxOnScreen: 8
    Life:        10000.0
}
```

## Shrapnel

A shrapnel file has `Type: Shrapnel`, optionally `Shadow_Name`, and one `IndvShrapDef` section for each kind of piece.

| Entry | Values | Description |
|---|---|---|
| `ShrapnelGraph` | string | Model of the piece |
| `MaxOnScreen` | number | Number of copies that the game creates |
| `NumRange` | 2 numbers | Number of pieces |
| `Origin_Offset` | 3 numbers | Start position relative to the object, in units |
| `SpeedRange` | 2 numbers | Speed in units per second. The horizontal part is divided by 3.5. |
| `VertRange` | 2 numbers | Elevation in degrees. The heading is random. |
| `LifeRange` | 2 numbers | Life in seconds |
| `Gravity` | number | The vertical speed decreases by 2 × `Gravity` units per second². Must not be negative. |
| `Bounce` | number | Part of the speed that stays after a bounce, 0 to 1. If it is 0, the piece ends at the first contact. |
| `Rotate_Axis_X`, `Rotate_Axis_Y`, `Rotate_Axis_Z` | 2 numbers | Rotation in degrees per second |
| `UseRadiusCollision` | number | 1 if the piece collides as the sphere of the node `csph_1`, else 0. Without the sphere, the game tests a line. |
| `ImpactMomentum` | number | Adds this value × 2.5 × the velocity of the player |
| `Poof` | string | Effect MRB when the piece ends |
| `Direction` | number | Not used |

The first value of a range must not be larger than the second. If `Bounce` or `Gravity` is not valid, there are no pieces.

`State_Definition` is a section of the file, outside of `IndvShrapDef`. It gives the sounds of the pieces. Each state is a block in `{` and `}`:
`DEFSTATE_ONCREATE`, `DEFSTATE_IDLE`, `DEFSTATE_BOUNCE` or `DEFSTATE_ONDIE`, optionally with `SoundFX` and a [sound](72-sound-users.md) ID.

## Unknown

See [Appendix D](D-unknown.md#edf-files).
