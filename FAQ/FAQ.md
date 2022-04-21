### How can I model custom particle machines in matRad ###

You need to provide your own base data file according to our examples (*proton_Generic.mat*, *carbon_Generic.mat*). More information about the format is summarized in [this wiki page](https://github.com/e0404/matRad/wiki/Particle-Base-Data-File).


### How can I use a custom HLUT table in matRad?

matRad has the following procedure for reading HU lookup tables via [matRad_loadHLUT.m](https://github.com/e0404/matRad/blob/c22da7d2a593b7ae56277ce124074c55fe4d45dd/dicom/matRad_loadHLUT.m) during the dose calculation:
*  matRad first checks if there is any `.hlut` file provided by the user in the [hlutlibrary](https://github.com/e0404/matRad/tree/master/dicom/hlutLibrary) directory, with the following naming convention: MANUFACTURER-MODEL-ConvolutionKernel_CONVOLUTIONKERNEL_RADIATIONMODALITY.hlut (e.g. Philips-AcQSimCT-ConvolutionKernel-000000_protons.hlut). 

*  If there is no file with this name available, matRad would use its own default lookup table with the following naming convention: matRad_default_RADIATIONMODALITY.hlut (e.g. [matRad_default.hlut](https://github.com/e0404/matRad/blob/c22da7d2a593b7ae56277ce124074c55fe4d45dd/dicom/hlutLibrary/matRad_default.hlut)). This file comprises two columns, first is the HU units and second is the corresponding electron density/stopping power (comments indicated by starting a line with "#" will be omitted).

Generating your own custom HLUT table can therefore be done in two ways, either making a custom file with the mentioned naming convention or changing the default tables provided by matRad (not recommended).

### Why is the matRad GUI slow (macOS) ?
This issue may be caused by conflicts between MATLAB and window-snapping apps on macOS (Rectangle, BetterTouchTool, Magnet etc.). 
This can be remedied by quitting the app or disabling the "Window Snapping " feature then restarting MATLAB.

For further information refer to : 
* [matRad Issue #550](https://github.com/e0404/matRad/issues/550)
* [MATLAB Answers thread](https://de.mathworks.com/matlabcentral/answers/422244-why-do-buttons-apps-or-the-editor-in-matlab-respond-slowly-or-hang-on-macos)
 
