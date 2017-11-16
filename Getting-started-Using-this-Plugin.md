This is the instructions for getting basic node trees working after the plugin has been installed. 
Open a node editor change to the UMOG Node Tree view.
[[/images/GettingStarted/UmogNodeView.png|ALT TEXT]]

Create a new node tree. All menus will be disabled/not visible until you have created a node tree.
[[/images/GettingStarted/UmogCreateNodeTree.png|ALT TEXT]]

After the above steps have been taken you should be able to open/expand the left hand panel in the node view and switch to the UMOG tab.(you may need to expand the UMOG view) You should a panel like the image below.
 
Bake Meshes, will execute the current node tree the number of times displayed by Length. The StartFrame and EndFrame adjust the number of frames that the the node tree will be executed for. We are planning on having integration with Blender's animation timeline. TextureResolution specifies the dimensions of a side that images will be sampled to at the beginning of node tree execution. TextureResolution also determines the size of Texture3/Voxel Nodes.

[[/images/GettingStarted/UmogNodeExecutionPanel.png|ALT TEXT]]