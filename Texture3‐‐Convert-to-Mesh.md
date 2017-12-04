This node converts a Texture3 object to a mesh that is editable by Blender.
A marching cubes algorithm is used by this node to convert the voxel data to a mesh. 
This node has a single parameter Iso Level. Iso Level controls which portions of the voxel data will be turned into a surface in the mesh. By adjusting the Iso Level you can chose which features will be meshed.
A node tree where the Iso Level can determine the mesh returned is shown below, Texture is a distorted noise texture.
[[/images/Voxels/ConvertToMesh/All.png|ALT TEXT]]

[[/images/Voxels/ConvertToMesh/iso50.png|ALT TEXT]]

 