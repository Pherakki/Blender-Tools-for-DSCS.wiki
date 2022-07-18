# Exporting Custom Models
For models to be exported successfully, they must obey the following structure:
* A 'Plain Axes' object as the top-level parent
* An armature parented under the Plain Axes
* Meshes parented under the armature.

The images below show how to add these objects **in case your model does not already have them**, and show the hierarchy visually.

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/add_empty.PNG?raw=true" alt="Add Plain Axes" width=400/>
</p>
<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/add_armature.PNG?raw=true" alt="Add Armature" width=400/>
</p>
<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/add_mesh.PNG?raw=true" alt="Add Mesh" width=400/>
</p>

To parent objects, drag-and-drop one object over another in the Outliner, holding down shift as you release the mouse button.
<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/parenting_objects.PNG?raw=true" alt="Parent Objects" width=400/>
</p>
If you're parenting a mesh under a new armature, remember to tell the mesh to deform with the armature but selecting both the mesh and armature in the Outliner (`CRTL + Click`) and then pressing `CTRL + P` in the 3D Viewport, then selecting 'Armature Deform' from the drop-down.
<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/armature_deform.PNG?raw=true" alt="Deform Mesh" width=400/>
</p>
If you're transferring the mesh from a different armature, remember to remove the armature modifier from the old armature in the Modifiers tab on each mesh you've moved in this way. Alternatively, ignore the previous step and just re-assign the armature used by the armature modifier.
<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/armature_modifiers.PNG?raw=true" alt="Armature Modifiers" width=400/>
</p>

With the above information, you should be able to structure your model into the format described at the start of the page and shown below, at which point it is ready for export.

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/parenting_hierarchy.PNG?raw=true" alt="Export Hierarchy" width=400/>
</p>

Remember to be in **Object Mode** before you attempt to Export.

There are two restrictions on Meshes to bear in mind before exporting:
* Each mesh must have **less that 56 non-empty vertex groups**. The tools will help you by automatically ignoring any empty vertex groups.
* Each vertex must be weighted to **4 or less vertex groups**. The tools will help you by automatically ignoring any vertex groups with 0 weight. Additionally, an export option is provided to cut off vertex groups with an influence below a certain threshold, and the remaining weights will be automatically renormalised.
