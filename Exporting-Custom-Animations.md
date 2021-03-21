Animations are exported from the non-linear animation tracks assigned to the armature of the exported model.
To add a non-linear animation track, first go to the Dope Sheet:

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/action_menu.PNG?raw=true" alt="Dope Sheet Location"/>
</p>
<p align="center">
  <b>Fig 1.</b> The Dope Sheet can be accessed like any other Blender widget.
</p>

and from the Dope Sheet sub-menu, go to the Action Editor:

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/action_editor.PNG?raw=true" alt="Action Editor Location"/>
</p>
<p align="center">
  <b>Fig 2.</b> The Action Editor can be accessed from a sub-menu of the Dope Sheet.
</p>

From this screen you can either create a new animation (which is beyond the scope of this tutorial), or select a new active action for the armature from the drop-down in the centre of the top toolbar of the Action Editor.

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/action_select.PNG?raw=true" alt="Action Select"/>
</p>
<p align="center">
  <b>Fig 3.</b> Selecting a pre-existing action.
</p>

Now that the armature has an active action, you can push it to a new NLA track. To do this, go to the Nonlinear Animation widget:

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/NLA_menu.PNG?raw=true" alt="NLA Widget"/>
</p>
<p align="center">
  <b>Fig 4.</b> Navigating to the NLA widget.
</p>

This will present you with a list of all the animations that the Blender Tools will export for this model. Each "row" in the NLA animation table is termed a "Track", and each track will be written to a separate game file. Each "Track" can contain multiple Actions (which we just looked at), which are termed "Strips" here.
To add a new track (equivalently, prepare a new animation for export), there is an appropriate option in the "Add" menu in the NLA widget:

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/add_track.PNG?raw=true" alt="New NLA Track"/>
</p>
<p align="center">
  <b>Fig 5.</b> Adding a new Track.
</p>

You can then press the "Push Down Action" button on the Dope Sheet track to push the active action on the armature onto the new, blank NLA track.

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/push_down_action.PNG?raw=true" alt="Push Down Action"/>
</p>
<p align="center">
  <b>Fig 6.</b> Click the button to push the active action into the blank NLA track.
</p>

To change the name of the exported file, rename the NLATrack by double-clicking its name:

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/rename_action.PNG?raw=true" alt="Rename NLA Track"/>
</p>
<p align="center">
  <b>Fig 7.</b> Renaming an NLA track.
</p>

Finally, you can adjust how quickly the animation is played by scaling the action. To do so, press 'S' whilst the mouse cursor is within the NLA Widget, and scale the track by dragging the mouse. You can re-align the start of the strip with frame 1 by pressing 'G' and dragging the mouse.

The animation will play in-game at `24 * (scale factor of the NLA strip)` frames per second, which should be the same speed Blender will run the animation with default settings and no bottleneck in the render speed.

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/move_and_scale.PNG?raw=true" alt="Scale NLA Strip"/>
</p>
<p align="center">
  <b>Fig 8.</b> Scaling an NLA strip.
</p>