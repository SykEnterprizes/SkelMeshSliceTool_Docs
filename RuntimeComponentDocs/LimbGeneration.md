# Batch Limb Generation

Generates every body-part limb for a character, with a physics asset for each, in one click. The Runtime Cut Component spawns these limbs as the severed pieces when a part is cut off.

![Batch generation window](Images/BatchGeneration.jpg)

The window has two Data Asset pickers, a save folder box and the **Generate Presets** button. The rest of the tool is described in the [Limb Extractor docs](../LimbExtractorDocs/Reference/User%20Interface%20Overview.md).

## Before you start

- The source mesh needs a physics asset. Each limb's joint limits, masses and body shapes are copied from it where the source has a body for the same bone, so check that it simulates well first. Bodies on the shoulders and neck help hits there register.
- Two data assets are used as inputs.

**SMSBodyPartPresetAsset** lists the parts to extract. Each element has a part name, the bone the part starts at, and any bones in that chain to leave out. For the UE mannequin, ArmL starts at `upperarm_l` with nothing excluded, and TorsoOnly starts at `spine_01` and excludes `clavicle_l`, `clavicle_r` and `neck_01`. If the asset has no elements, the built-in mannequin presets are used: ArmL, ArmR, LegL, LegR, TorsoWithArms, TorsoOnly and NeckHead.

![Body part preset asset](Images/BodyPartPresetAsset.jpg)

**SMSLimbSetAsset** records the source mesh and the limbs generated from it. The Runtime Cut Component finds the set for its mesh and uses it automatically.

![Limb set asset](Images/LimbSetDataAsset.jpg)

Characters that share a skeleton naming convention can share one preset asset.

## Generate

1. Pick the Source Mesh in the main window.
2. Pick the two data assets.
3. Type a save folder, for example `/Game/YourLimbFolder/CharacterName`. If it's empty, `/Game/Limbs` is used.
4. Press **Generate Presets**.

![Batch generation window, filled in](Images/BatchGeneration_Filled.jpg)

Each part is saved as `SK_<Mesh>_<Part>`, with its `PA_` physics asset beside it. Existing assets are never overwritten: a repeat run adds `_02`, `_03` copies, so delete the old ones first. A full run replaces the contents of the limb set.

## Which parts to generate

A severed piece uses the smallest generated limb that covers the cut-off vertices. If no limb covers them (for example, a spine cut with no torso part), the piece is a masked copy of the whole mesh. It works, but it carries the whole skeleton and physics asset. Generate the parts you expect to be cut off.

## Check the result

Open the generated limbs and physics assets and simulate them. Bodies should sit only on the part's own bones, joints should bend the natural way, and nothing should jitter. Adjust anything that doesn't in the Physics Asset editor.
