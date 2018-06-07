### How can I model custom particle machines in matRad ###

Therefore you need to provide your own base data file according to our examples (proton_Generic.mat, carbon_Generic.mat). More information about the format is summarized in [this wiki page](https://github.com/e0404/matRad/wiki/Particle-Base-Data-File).

### What is the absolute calibration of the photon dose calculation

matRad's photon dose engine is calibrated such that a bixel intensity of all ones ,i.e., w = ones(stf.totalNumOfBixels,1), yields a dose of roughly 1Gy in 5cm depth for a 5cm by 5cm field at SSD = 9900mm. If you want to reproduce this, you can download a set of stf and pln structures that work with the TG119 phantom [here](https://raw.githubusercontent.com/wiki/e0404/matRad/resources/TG119absDosNorm.mat).

### How can I use a custom HLUT table in matRad?

matRad has the following procedure for reading HU lookup tables via [matRad_loadHLUT.m](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_loadHLUT.m) during the dose calculation:
*  matRad first checks if there is any `.hlut` file provided by the user in the [hlutlibrary](https://github.com/e0404/matRad/tree/master/dicomImport/hlutLibrary) directory, with the following naming convention: MANUFACTURER-MODEL-ConvolutionKernel_CONVOLUTIONKERNEL_RADIATIONMODALITY.hlut (e.g. Philips-AcQSimCT-ConvolutionKernel-000000_protons.hlut). 

*  If there is no file with this name available, matRad would use its own default lookup table with the following naming convention: matRad_default_RADIATIONMODALITY.hlut (e.g. [matRad_default_protons.hlut](https://github.com/e0404/matRad/blob/master/dicomImport/hlutLibrary/matRad_default_protons.hlut)). This file comprises two columns, first is the HU units and second is the corresponding electron density/stopping power (comments indicated by starting a line with "#" will be omitted).

Therefore generating your own custom HLUT table can be done in two ways, either making a custom file with the mentioned naming convention or changing the default tables provided by matRad (not recommended).

