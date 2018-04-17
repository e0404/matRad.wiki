### How one can generate a custom HLUT table in matRad?

matRad has the following procedure for reading HU lookup tables via [matRad_loadHLUT.m](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_loadHLUT.m) :
*  matRad first checks if there is any `.hlut` file provided by the user under [hlutlibrary](https://github.com/e0404/matRad/tree/master/dicomImport/hlutLibrary) directory, with the following naming convention: MANUFACTURER-MODEL-ConvolutionKernel_CONVOLUTIONKERNEL_RADIATIONMODALITY.hlut (e.g. Philips-AcQSimCT-ConvolutionKernel-000000_protons.hlut). 

*  If there weren't any such file available, matRad would use it's own default lookup table with the following naming convention: matRad_default_RADIATIONMODALITY.hlut (e.g. [matRad_default_protons.hlut](https://github.com/e0404/matRad/blob/master/dicomImport/hlutLibrary/matRad_default_protons.hlut)). This file basically comprises of two columns, first is the HU units and second is the corresponding electron density/stopping power(comments will be omitted).

Therefore generating your own custom HLUT table can be done in two ways, either making a custom file with the mentioned naming convention or changing the default tables that matRad has provided (not recommended).

