The stf struct holds all geometric information about the irradiation. The individual fields contain the following information. 

_Screenshot of the stf structure:_  
[[/images/stfStructScreenshot.png]]

| Field				| Description   	|
|:---:				|---		|
| **gantry angle**			| specification of the gantry angle for each beam in °. Range: 0° - 359° |
| **couch angle**  			| specification of the couch angle for each beam in °. Range: 0°- 359° |
| **bixel width**  			| _Photons_: lateral width of each bixel. _Particles_: lateral spot spacing. |
| **radiation mode**		| specification of the radiation mode. Options are: 'photons', 'protons' or 'carbon'. |
| **number of Rays**		| number of rays for each beam |
| **ray**				| the [ray substructure](#ray) contains the information about the position and orientation of each ray / bixel for a single beam.  		|
| **source point**			| position of the virtual radiation source in [LPS coordinates.](The-matRad-coordinate-system)	|
| **number of bixels per ray**	| _Photons_: each ray is a single bixel. _Particles_: [number of bixels / dose spots along each ray](#numOfBixels) |
| **total number of bixels**	| total number of bixels for each beam.	|


<a name="ray" \a>
## stf.ray substructure
The _stf.ray_ substructure contains the information about the position and orientation of each ray / bixel for a single beam.


_Screenshot of the stf.ray substructure:_  
[[/images/stfStructRayScreenshot.png]]

| Field  	| Description  	|
|:---:	| ---	|
|  **ray position** _(beam's eye view)_	| source point of the ray from the beam's eye view.  	|
|  **target point** _(beam's eye view)_	| target point of the ray from the beam's eye view.  	|
|  **ray position** _(LPS-coordinates)_ | source point of the ray in the [LPS coordinate system.](The-matRad-coordinate-system)  	|
|  **target point** _(LPS-coordinates)_ | target point of the ray in the [LPS coordinate system.](The-matRad-coordinate-system)  	|
|  [**energy**](#energy)| _Photons_: NaN. _Particles_: Energy values of the dose spots along the ray. The number of energies corresponds to the [number of bixels per ray](#nomOfBixels). 	|

<a name="energy" \a>
### stf.ray.energy substructure

The _stf.ray.energy_ substructure contains all energy values for the spots along the specified ray. If the radiation mode _'Photons'_ was selected, it will be set to _NaN_.


_Screenshot of the stf.ray.energy substructure:_  
[[/images/stfStructRayEnergyScreenshot.png]]

<a name="numOfBixels" \a>
## stf.numOfBixels substructure

The _stf.numOfBixels_ substructure contains the number of bixels / dose spots for every ray of the specified beam. This corresponds to the number of energy values per ray in the [_stf.ray_](#ray) substructure.

_Screenshot of the stf.numOfBixels substructure:_  
[[/images/stfStructNumOfBixelsScreenshot.png]]