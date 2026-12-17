RuntimeCutComponent Mesh generation
---


![UI Overview](../Images/BatchGeneration.jpg)

The UI consists of two Data Asset pickers, a text box to name the desired save folder, and the Generation activation

Typically, naming the save folder would consist of - /Game/YourLimbFolder/IndividualCharacterMeshLimbs.  
If no text is typed, /Game/Limbs is used as a default.

Getting Started 
---

Two data assets are required for the UI's inputs - 

The SMSBodyPartPresetAsset - 
This consists of adding elements to give the part a name, which bone it is in the mesh's skeleton,
and any bones in the extracted bone chain that are to be excluded
![UI Overview](../Images/BodyPartPresetAsset.jpg)

And the SMSLimbSetAsset - 
This is the asset that all of the source mesh, and extracted pieces references are held and used
by the URuntimeCutComponent
![UI Overview](../Images/LimbSetDataAsset.jpg)

Use is as simple as firstly picking a Source Mesh in the main UI, filling in the required Batch Generation UI, and pressing Generate Presets.
If a skeleton naming convention is shared, the same preset Data Asset may be used for multiple characters
![UI Overview](../Images/BatchGeneration_Filled.jpg)

The generated limbs and physics assets should then be checked to make sure they perform as expected in persona during simulation.

