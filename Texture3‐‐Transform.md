The transform node transforms the input voxel coordinates. The voxel coordinates in each dimension(x,y,z)are from 0 to 1. The texture is set to repeat if the coordinates go out of bounds. 

[[/images/Voxels/VoxelTransform/Translation.png|ALT TEXT]]

Translation translates the coordinates in the given direction. Note how the sphere wraps around.

[[/images/Voxels/VoxelTransform/Scale.png|ALT TEXT]]

Scale scales the voxel coordinates about the point. Note how the texture repeats.

[[/images/Voxels/VoxelTransform/Rotation.png|ALT TEXT]]

Rotation rotates the coordinates about a origin and axis by the number of degrees given.