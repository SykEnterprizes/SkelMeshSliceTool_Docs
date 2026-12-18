

## 1. Open the Limb Extractor Tool

Open the UI via the menu - select LimbExtractor

![Open Via Menu](../Images/OpenUI.jpg)

Or Open via the file - Navigate to WBP_LimbExtractorTool - Right Click and select 'Run Editor Utility Widget'

![Open Via BP file](../Images/WidgetLocation.jpg)

The tool runs editor-only and DOES NOT modify the source mesh

## 2. Choose an Extraction Method

You can extract a limb in one of two ways:

![Choose Extraction Method](../Images/PickMethod.jpg)

Bone Chain Selection
Select a root bone (e.g. upperarm_l, spine_03) to extract a continuous chain

Cut Plane Tool (Optional) - 
Use the Cut Plane Gizmo to manually define a separation point

Bone-chain extraction is recommended for first use.

## 3. Select a Skeletal Mesh

Assign a Skeletal Mesh in the picker

![Assign a Mesh](../Images/PickMesh.jpg)

Once selected, the skeleton hierarchy will be available for bone-chain selection

## 4. Choose a Bone

Choose a Bone from the hierachy

![Bone Selection](../Images/BoneSelection.jpg)

Set BoneChain to true to extract the selected bone and its child hierachy

![SetMeshOptions](../Images/OptionSelect1.jpg)

## 5. Set the Weight Threshold

Start with a value between 125 – 255 (recommended default)

![Pick Vertice Weight Strength](../Images/PickWeight.jpg)

Higher values include more vertices and produce a more complete mesh

Lower values are more restrictive and may introduce holes

If no vertices meet the threshold, mesh generation will fail.

## 6. Generate the Mesh

Click Generate Mesh

A new skeletal mesh asset will be created with:

- Preserved bind pose alignment
- Filtered and renormalized skin weights
- Optional procedural capping

![Generate Mesh](../Images/GenerateMesh.jpg)

## 7. Merge / View Result

Use Merge / View to preview the extracted limb

![Merge And View](../Images/MergeAndView.jpg)

Important Note:
- if Use Masterpose is set to false, dialog will pop-up asking to regenerate the skeleton.
  This is normal behaviour, select Yes to let Unreal rebuild animation
  
Generated meshes are compatible with:

- Props
- Modular characters
- Master Pose setups

Important Note:
The example mesh shown is a partial skeleton used for props, and is not masterpose compatible
Setting Use Master Pose to true will make the mesh compatible for Master Pose

## Recommended First-Time Settings

- Weight Threshold: 255
- BoneChain: true
- Auto Skin Weighting: Enabled

## Common First-Time Issues

- Mesh missing sections → Increase Weight Threshold
- Holes near joints → Increase Weight Threshold or adjust bone chain
- No mesh generated → Threshold too restrictive or invalid bone chain
- Weights pulling towards origin -> Extraction results vary depending on prior skinweights. Set Auto-Skinweight to true
