# Troubleshooting

## A hit does nothing

- The mesh must be assigned before BeginPlay, or **Refresh For Mesh** called before the first hit.
- The slot materials must be instances of the cut mask material.
- The line trace must hit the character's physics body. Check that the physics asset has bodies on the part you're shooting.
- The cut volume may hold no vertices. Try bigger **In Plane Bounds** and **In Depth**.
- Turn on **Show Debug** to see which vertices a hit selects.

## Caps show slivers or gaps at their edges

Raise the **Opacity Mask Clip Value** on the cut mask material.

## Severed pieces are a copy of the whole mesh

No generated limb covers the cut-off vertices, or the component can't find a limb set for its mesh. Generate the limbs ([Batch Limb Generation](LimbGeneration.md)). The set must be made from the same source mesh the character uses.

## A piece doesn't ragdoll properly

Open the limb's `PA_` physics asset and simulate it in the Physics Asset editor. Bodies should sit only on the part's own bones, and joints should bend the natural way. If a source physics asset body is badly shaped, fix it there and regenerate.

## Pieces fly off or throw the player around

Tune the player's Character Movement Component. See [Player interaction](SeveredPieces.md#player-interaction).

## No blood

- **Blood Splat Material** (and **Blood Pool Material**) must be set, on the piece class or on **Spawn Severed Piece**.
- **Enable Blood Effects** must be on.
- Splats need an impact stronger than **Blood Spawn Threshold**. Try 0 to test.
- The piece's physics asset bodies need **Simulation Generates Hit Events** ticked. Generated assets have it on.

## Turning on logging

The component logs to `LogSMSPerf` and `LogSMSDecision` by default. For more detail, use the console command `Log LogSMSTrace Log` (or `LogSMSDrill`).
