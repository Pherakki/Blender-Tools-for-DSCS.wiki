# Materials
## Background
The DSCS models handle materials and shaders thusly:
* Each material refers to a shader file, given in the _shaders_ directory of an unpacked MVGL.
* Each material contains a list of arguments that must be passed to that shader file in order for it to work properly.

The shaders are written in the Cg language and thus not able to be directly previewed in Blender. The ability to interact with these shaders from Blender is therefore highly limited. There are plans to write an [external tool](https://github.com/Pherakki/DSCSModelDataEditor) to allow these shaders to be assigned in a more visual manner, but such a tool has not yet left the planning stage.

By default, the tools will assign the shader `088100c1_00880111_00000000_00058000` to any material with a diffuse texture (more on that in the next section), plus the toon texture `pc001ah01s.img`. This is enough to get the model to display, but does not provide any of the advanced features that can be accessed _via_ the shader files.

## Assigning textures
Each material can refer to a maximum of eight different textures:
* DiffuseTextureID (the "base" texture)
* NormalMapTextureID (a normal map)
* CubeMapTextureID (a cube map, used for reflections)
* UnknownTextureSlot1
* OverlayTextureID (a second "base" texture overlaid on the first "base" texture)
* UnknownTextureSlot2
* ToonTextureID (a texture used for toon-shading shadows)
* UnknownTextureSlot3

The role played by three of these textures is currently unknown. To ensure that the exported model will use a texture for one of these purposes, there must be an **Image Texture Node** in the node tree for the material.

<p align="center">
  <img src="https://github.com/Pherakki/Blender-Tools-for-DSCS/wiki/images/add_tex_node.PNG?raw=true" alt="Add Image Texture Node"/>
</p>
<p align="center">
  <b>Image Texture Nodes can be added <i>via</i> these menus.</b>
</p>

It doesn't matter what it is attached to, if anything; it just needs to exist with the **name of the relevant Texture Slot it should be placed in**.


## Exporting UV maps

## Changing the shader