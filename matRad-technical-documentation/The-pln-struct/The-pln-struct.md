The pln struct holds the meta information about the radiation treatment plan in the following fields.

**pln.radiationMode**

Specifies the radiation modality. Can either be _photons_, _protons_, or _carbon_.

**pln.machine**

In order to load the appropriate base data, one can introduce the machine in which the treatment plan have incorporated and the code will look for the file under `{pln.radiationMode}_{pln.machine}.mat`. For example, setting `pln.machine` to 'Generic' for a photon treatment plan will load the already available `photons_Generic.mat` file.

**pln.numOfFractions**

Specifies the number of fractions. Note that this parameter only needs to be set for biological treatment planning for carbon ions, where the optimization process is based on the fraction dose and not based on the overall dose.


Starting from Version 3.0.0, the pln holds the meta information in two separate substructures, one for steering meta information under `pln.propStf` and the other for optimization meta information under `pln.propOpt`. There is also the possibility to opt for a different resolution grid for dose calculation by introducing it under `pln.propDoseCalc` substructure.

## pln.propStf

**pln.propStf.gantryAngles**

Specifies the gantry angles as MATLAB vector according to the [matRad coordinate system](The-matRad-coordinate-system). 

**pln.propStf.couchAngles**

Specifies the couch angles as MATLAB vector according to the [matRad coordinate system](The-matRad-coordinate-system). 

**pln.propStf.bixelWidth**

Specifies the width (and height) of quadratic photon bixels (i.e. discrete fluence elements). For particles, this parameter specifies the lateral spot distance.

**pln.propStf.numOfBeams**

Specifies the number of beam directions. During the matRad script, this parameter is automatically determined.

**pln.propStf.isocenter**

Specifies the isocenter of the treatment plan in voxel coordinates within the ct.cube. By default, the isocenter is calculated as the center of gravity of all voxels belonging to structures that have been modeled as target volume in the [cst cell](The-cst-cell).

## pln.propOpt

**pln.propOpt.bioOptimization**

Specifies the type of biological optimization. _none_ corresponds to a conventional optimization based on the physical dose. _effect_ corresponds to an effect based optimization according to [Wilkens & Oelfke](http://iopscience.iop.org/0031-9155/51/12/009). _RBExD_ corresponds to an optimization of the RBE weighted dose according to [Krämer & Scholz](http://iopscience.iop.org/0031-9155/51/8/001).

**pln.propOpt.runDAO**

Setting this value to `true` will enable Direct Aperture Optimization run allowing us to directly optimize aperture shapes and weights.

**pln.propOpt.runSequencing**

Setting this value to `true` will enable sequencing algorithms run.

## Additional adjustable properties 

The following properties of the pln struct can additionally be adjusted. If they are not explicitly set, default values are used. The default values are handled by the [MatRad_Config class](https://github.com/e0404/matRad/blob/master/MatRad_Config.m).

**pln.propStf.longitudinalSpotSpacing**

Specifies the longitudinal spot spacing. Default: _3_ mm.

**pln.propStf.addMargin**

If this property is set to _true_, the target is expanded for beamlet finding. Default: _true_.

**pln.propDoseCalc.doseGrid.resolution**

Specifies the resolution for the dose calculation. Default: x direction: _3_ mm, y direction: _3_ mm, z direction: _3_mm.

**pln.propDoseCalc.defaultLateralCutOff** 

Specifies the lateral cutoff. Default: _0.995_ rel..

**pln.propDoseCalc.defaultGeometricCutOff**

Specifies the geometric cutoff. Default: _50_ mm.

**pln.propDoseCalc.ssdDensityThreshold**

Specifies the ssd density threshold. Default: _0.05_ rel..

**pln.propOpt.defaultMaxIter** 

Specifies the number of maximum iterations. Default: _500_.

**pln.propMC.ompMC_defaultHistories**

Specifies the number of particles simulated per pencil beam photon Monte Carlo calculation ompMC. Default: _1e6_.

**pln.propMC.ompMC_outputVariance**

If it is set to _true_, variance scoring for MCsquare is not supported for the photon Monte Carlo calculation ompMC. Default: _false_.

**pln.propMC.MCsquare_defaultHistories**

Specifies the number of particles simulated per pencil beam for the proton Monte Carlo calculation MCsquare. Default: _1e6_.

**pln.propMC.direct_defaultHistories**

Specifies the number of particles simulated per pencil beam for the Monte Carlo calculation when bypassing the dij calculation. Default: _2e4_.

**pln.disableGUI**

If this value is set to _true_, matRadGUI is disabled. Default: _false_.


