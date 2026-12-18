# Quick Start

A damaged character in a few minutes. Everything beyond this page is optional.

## 1. Set up the material

The component hides vertices through the material, so every slot that can be cut needs the cut mask material.

1. Create a Material Instance of `M_Master_CutMask` for each material slot on the mesh and fill in your textures.
2. Assign the instances to the slots on the Skeletal Mesh Component.
3. If caps show slivers or gaps along their edges, raise the **Opacity Mask Clip Value** on the material.

For layered meshes (a hair or clothing layer over a body, vehicle panels over an interior), set the **SMS_SectionMode** scalar on each slot: 1 for the layer that is cut and capped, 0 for a layer that is only hidden. See [Material section modes](Concepts.md#material-section-modes).

## 2. Add the component

1. Add an **SMS Runtime Cut Component** to the character Blueprint.
2. Set **Cap Material** to the material for the inside of holes (flesh, gore, metal).

At BeginPlay the component finds the actor's Skeletal Mesh Component, so the mesh must be assigned by then. If you assign it later, call **Refresh For Mesh** before the first hit.

## 3. Make a hit

Do a line trace against the character from a weapon, camera or projectile. The trace has to hit the character's physics body, because the component uses the hit bone and the trace's start and end to work out the shot direction.

On a hit, call **Apply Cut** on the component:

| Input | Start with |
|---|---|
| In Mesh Comp | The character's Skeletal Mesh Component |
| Hit Result | The trace result |
| In Plane Bounds | 10 x 10 (full size of the hole, in the mesh's units) |
| In Tolerance | 2 |
| In Depth | 5 |
| Is Human Target | True for characters |
| In Shape | Circle |
| Force Sever | False |

These are starting points. Scale the bounds and depth to your mesh. Hits close together merge into one hole.

## 4. Sever limbs (optional)

1. [Generate limbs](LimbGeneration.md) for the character once.
2. Bind **On Limb Severed** on the component and call **Spawn Severed Piece** with the vertices from the event. See [Severed Pieces](SeveredPieces.md).

Without generated limbs, severed pieces still spawn, using a masked copy of the whole mesh.
