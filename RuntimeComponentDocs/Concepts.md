# Concepts

## What a hit does

A hit selects the vertices inside a cut volume (the shape, size and depth passed to **Apply Cut**) and hides them through the material mask. The mesh asset is never modified. A cap, a dome by default, is built from the hole's rim and follows the animation every frame.

Hits close together on the same bone merge into one hole and one cap (**Merge Proximity Radius**). A hole won't grow into a long strip along a limb, and a new hole starts instead.

If no usable cap can be built, the hit is undone and only a stain is left (**Rollback When Cap Fails**).

## The cut volume

| Shape | Notes |
|---|---|
| Sphere | Radius is half of the X bound. Ignores depth. |
| Circle | Radius is half of the X bound. Reaches Depth either side of the surface. |
| Ellipse, Capsule, Polygon | Same reach as Circle, with their own outline. |
| Box | From minus Tolerance to plus Depth along the shot. |

Bounds are full sizes, so a Circle with bounds 10 has a radius of 5. **Tolerance** is the band around the cut plane used to find the hole's rim.

## Burrowing

A hit that lands inside an existing hole dents that hole's cap instead of cutting. With **Force Tunnel** on, a dent deep enough breaks through into a tunnel.

## Tunnels

With **Force Tunnel** on for a hit, the shot line is traced through the body. It can pass through several solids, including a part the shot enters after leaving the first, such as an arm in front of a torso. Each solid gets an entry hole, an exit hole and a tube between them. Holes that merge share one tube, so repeated shots through the same area become one wider tunnel. If the shot has no exit, the hit is a normal hole.

## Thin checks, ragdoll and severing

After each hit the component measures how much of the hit part's cross-section is still visible at the hit, across the part's whole width.

- Below **Critical Thin Survival Percent** (60), the bone is flagged: **On Limb Critically Thin** fires and, with **Auto Ragdoll On Critically Thin**, the bone chain starts simulating.
- Below **Critical Thin Sever Percent** (40), or when nothing survives, the hit severs the part.
- A hit on a surface thinner than the dome height also severs when **Auto Sever On Thin** is on.
- **Force Sever** on Apply Cut severs regardless.

On a sever, everything below the severed bone detaches, along with the far side of that bone itself. The stump gets its own cap and **On Limb Severed** fires. Turn **Use Critical Thin Check** off for props and vehicles that have a single root influence.

## Material section modes

Each material slot can carry a scalar parameter, `SMS_SectionMode`:

| Value | Mode | Behaviour |
|---|---|---|
| 1 | Damage | Cut and capped |
| 0 | Hide | Masked only, no cap |
| Missing | Passive | Not taken once any slot has the parameter |

Once any slot has the parameter, only Damage sections get holes and caps. A shot passes through Hide sections and hides vertices in the same shape, without caps. A hair layer over a body is a typical Hide section. If you change materials at runtime, call **Refresh Slot Modes**.

## Punch-through

For vehicles and other non-character meshes. With **Is Human** off, every hit masks a cylinder along the shot through all Damage and Hide sections. There is no hole group, cap or tunnel, and **On Object Part Hit** fires.

## Performance

The first character with a given mesh builds shared topology data at BeginPlay, and every other character with that mesh reuses it. Call **Prewarm Mesh Data** (static) at level load to move that cost out of gameplay.
