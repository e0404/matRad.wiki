<a name="LPS" />

## LPS coordinates
matRad uses the LPS (Left, Posterior, Superior) coordinate system

[[/images/CoordinateSystem/LPScoordinates.png | width=400px]]

where the x-axis points towards the left patient-side, the y-axis towards the posterior direction and the z-axis towards the superior direction (see image below).

[[/images/CoordinateSystem/LPS2.png]]

3D points, e.g. the iso center in the plan struct or source and target points in the stf struct, directly follow the conventions of the LPS coordinate system: The first coordinate, e.g. pln.isoCenter(1) corresponds to the x coordinate, i.e. the coordinate in right-left direction. For the dose and ct cubes, however, which are stored as matlab 3D arrays, the second dimension corresponds to the x-coordinate, i.e. the coordinate in right-left direction, and the first dimension corresponds to the y-coordinate, i.e. the coordinate in anterior-posterior direction. We decided to make this permutation due to matlab's way to display two-dimensional matrices with the [image](http://de.mathworks.com/help/matlab/ref/image.html) command, which displays the first array dimension always along the vertical direction.

<a name="voxelCoords" />

## Coordinates of voxels

To enable fast access, we follow the convention that the center of the most right, anterior, inferior voxel in a cube has the coordinates (resolution.x|resolution.y|resolution.z). Consequently, the most right, anterior, inferior corner of the most right, anterior, inferior voxel is **not** located at (0|0|0) but at (resolution.x/2|resolution.y/2|resolution.z/2). Note that Matlab has the inconvenient convention to display values along the first dimension of a two-dimensional array (myArray = rand(numOfElements1,numOfElements2)) along the vertical direction in a two-dimensional plot (e.g. imagesc(myArray) will show numOfElements1 along the vertical direction, i.e. the y axis according to intuition). To account for that we have to make a permutation when accessing data in three-dimensional cubes (e.g. valueXYZ = my3dArray(yIxmxIxmzIx)).

<a name="rotation" />

## Gantry and couch rotation
The rotation of the gantry (&#934;) and the couch (&#952;) are defined in the following way:

- Gantry: Clockwise rotation around the z-axis
- Couch: Counter-clockwise rotation around the y-axis

simple gantry rotation:
[[/images/CoordinateSystem/RotatingGantry.gif]]

simple couch rotation:
[[/images/CoordinateSystem/RotatingCouch.gif]]

simultaneous couch and gantry rotation: 
[[/images/CoordinateSystem/RotatingCouch+Gantry.gif]]
