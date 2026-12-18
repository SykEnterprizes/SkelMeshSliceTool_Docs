# Severed Pieces

## How a piece is chosen

When a limb is severed, **On Limb Severed** fires with the vertices that came off. **Spawn Severed Piece** turns them into a ragdoll actor:

1. The component looks for the smallest [generated limb](LimbGeneration.md) that covers the detached vertices. If none does, it uses a masked copy of the whole mesh.
2. The piece spawns in the source mesh's exact pose, and shows only the detached part.
3. Caps are built over the cut ends, and they follow the piece as it moves.
4. The piece's physics asset (generated, or the source's for a full copy) simulates, with an impulse and the source's velocity.

## Spawn Severed Piece

| Pin | Meaning |
|---|---|
| Detached Vertices | The vertices from **On Limb Severed** |
| Impulse | Pushes the piece from the sever bone |
| Life Span Seconds | The piece deletes itself after this long. 0 = never |
| Piece Actor Class | The actor to spawn. Defaults to **Ragdoll Body Part Actor** |
| Blood Splat Material, Blood Pool Material | Decals for blood. Leave empty to keep the class's own |

It returns the spawned actor, so you can configure it straight after the call.

## Customizing a piece

Create a Blueprint whose parent is **Ragdoll Body Part Actor** and pass it as **Piece Actor Class**. The Blueprint inherits the mesh, pose matching, caps, physics and blood, and you can add to it:

- Components (extra collision spheres, particle systems, audio)
- Hit logic: select **Body Part Mesh** and add its **On Component Hit** event
- **On Piece Ready**, called once the piece is fully set up

The blood settings are on the actor: **Blood Splat Material**, **Blood Pool Material**, **Blood Spawn Threshold**, **Rolling Blood Interval**, **Blood Pool Growth Rate**. Untick **Enable Blood Effects** to turn the built-in blood off and do your own.

## Pickups and throwables

Add a sphere to a Blueprint piece class for picking up. When a piece is picked up:

1. Call **Set Life Span** with 0, or the piece will delete itself in the player's hand.
2. Turn the Body Part Mesh's physics off before attaching it.

## Player interaction

Light pieces can be kicked a long way by the player's Character Movement Component, because its push and touch forces don't scale with mass. If pieces fly off or throw the player around, adjust **Push Force Factor**, **Touch Force Factor** and **Initial Push Force Factor**, or untick **Enable Physics Interaction** on the movement component.
