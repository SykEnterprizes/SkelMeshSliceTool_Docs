# Settings Reference

## Runtime Cut Component

### Material and caps

| Setting | Default | What it does |
|---|---|---|
| Cap Material | None | Material for caps, tunnel walls and severed-piece caps |
| Cap Params | | Dome height and variance, ring count, noise amount and variance |
| Merge Proximity Radius | 15 | Hits closer than this, on the same bone, merge into one hole |
| Animate Cap Edges | On | Caps follow the animated mesh. Off leaves them where they were built |
| Rollback When Cap Fails | On | If no usable cap can be built, the hit is undone and only a stain remains |
| Section Mode Parameter Name | `SMS_SectionMode` | The material scalar that picks Damage, Hide or Passive per slot |
| Show Debug | Off | Draws debug points, lines and slice cylinders |

### Through shots

| Setting | Default | What it does |
|---|---|---|
| Force Tunnel | Off | Makes hits tunnel shots. Set it before the hit and clear it afterwards |
| Max Thickness Probe Distance | 60 | How far the probe looks for the far surface |
| Min Valid Through Hole Thickness | 1 | Exit candidates closer than this are ignored |

### Thin checks and severing

| Setting | Default | What it does |
|---|---|---|
| Use Critical Thin Check | On | Turn off for props and vehicles with a single root influence |
| Critical Thin Survival Percent | 60 | Below this share of the cross-section surviving, the bone is flagged |
| Critical Thin Sever Percent | 40 | Below this share, the hit severs |
| Auto Ragdoll On Critically Thin | On | Also simulates the bone chain when flagged |
| Auto Sever On Thin | On | A hit on a surface thinner than the dome height severs, and the dome is flattened |
| Sever Uses Skin Bone | On | Sever at the bone the skin under the hole belongs to. Off uses the physics hit bone |
| Sever Axis From Skeleton | Off | Takes the slice direction from the skeleton's child bones instead of parent to bone |
| Sever Limb Props | Empty | Premade limbs for severed pieces. When empty, the limb set matching the mesh is loaded |

### Target type

| Setting | Default | What it does |
|---|---|---|
| Is Human | On | On: holes, caps, tunnels (with Force Tunnel) and severing, for characters. Off: caps, hits punch a cylinder through all layers (with Force Tunnel), for props and vehicles, with no tunnels |

### Punch-through

| Setting | Default | What it does |
|---|---|---|
| Punch Through | Off | Masks a cylinder through every layer instead of building a cap or tunnel |
| Punch Length | 120 | How far the cylinder runs along the shot |
| Punch Radius Scale | 1 | Scales the cut footprint to get the cylinder radius |
| Punch Start Margin | 6 | Starts the cylinder this far before the entry surface |

## Functions

| Function | Notes |
|---|---|
| Apply Cut | The main call. Inputs are described in the [Quick Start](QuickStart.md) |
| Spawn Severed Piece | See [Severed Pieces](SeveredPieces.md) |
| Prepare Sever Limb Props | Builds the limb maps in advance |
| Prewarm Mesh Data | Static. Builds shared mesh data before the first hit |
| Refresh For Mesh | For meshes assigned after BeginPlay |
| Refresh Slot Modes | Re-reads material modes after a runtime material change |
| Has Active Cut | True if any cut is active |
| Get Edge Loop For Cut | The boundary points of a cut |

Cut shapes: Sphere, Circle, Ellipse, Capsule, Polygon, Box.

## Events

| Event | Carries | Fires |
|---|---|---|
| On Limb Severed | Mesh component, detached vertex indices | After the stump cap exists |
| On Limb Critically Thin | Mesh component, bone, severity (0 to 1) | When a bone is first flagged |
| On Object Part Hit | Mesh component, bone, point | A non-human target is hit in punch-through mode |
| On Hit Succeeded | A world point | After a kept hit. The point is the exit point of the shot, zero if there was none |

## Ragdoll Body Part Actor

| Setting | Default | What it does |
|---|---|---|
| Body Part Mesh | | The piece's Skeletal Mesh Component |
| Enable Blood Effects | On | Turns the built-in blood off when unticked |
| Blood Splat Material | None | Decal for splats on hard impacts |
| Blood Pool Material | None | Decal for the pool once the piece is still |
| Blood Spawn Threshold | 500 | Impact force needed for a splat |
| Rolling Blood Interval | 0.15 | Seconds between trail updates |
| Blood Pool Growth Rate | 10 | How fast the pool decal grows per second |
