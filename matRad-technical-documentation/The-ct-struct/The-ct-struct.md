The ct structure contains, among others, the 3D-CT-cube ([cube](#ct-cube)), obtained from the planning-CT, and the voxel resolution ([resolution](#resolution)).

_Screenshot of the ct-struct:_  
[[/images/ctDataScreenshot.png]]

<a name="ct-cube"/>

## ct.cube

The cube is a N<sub>x</sub> &times; N<sub>y</sub> &times; N<sub>z</sub> -matrix (_N<sub>x,y,z</sub> = number of voxels in x-, y- and z-direction_) containing the water equivalent thickness of each voxel. We already translate HU to water equivalent electron density according to a look up table upon patient data import. The cube(s) is/are stored within a cell array to support multiple CT phases for 4D data.

<a name="resolution"/>

## ct.resolution

The resolution specifies the size of each voxel in x-, y-, and z-direction in [mm].

<a name="cubeDim"/>

## ct.cubeDim

Number of voxels in x-, y- and z-direction (N<sub>x</sub>, N<sub>y</sub> and N<sub>z</sub>).

<a name="numOfCtScen"/>

## ct.numOfCtScen

The number of considered CT scenarios. Usually, this corresponds to one but in a special research mode, it is also possible to handle multiple CTs.