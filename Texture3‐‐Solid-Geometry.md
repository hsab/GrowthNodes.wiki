The solid geometry node takes two inputs and performs a booleanesque operation on them.
Union takes the maximum of the candidate values for each voxel. Threshold is ignored.

[[/images/Voxels/SolidGeometry/Union.png|ALT TEXT]]

Difference takes A and sets any voxels where B is greater than threshold to zero.

[[/images/Voxels/SolidGeometry/Difference.png|ALT TEXT]]

Intersection if voxels from A and B are greater than threshold then the resulting voxel is the mixture A and B, otherwise the voxel is set to zero.

[[/images/Voxels/SolidGeometry/Intersect.png|ALT TEXT]]

Similar if the voxels from A and B are within threshold of each other then the pixel is set to 1, otherwise the pixel is set to zero.