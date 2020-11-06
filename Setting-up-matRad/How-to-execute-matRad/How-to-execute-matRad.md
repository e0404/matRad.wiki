To execute the matRad script using MATLAB you need to:

1. [Open matRad folder in MATLAB](#step1)
2. [Set patient-specific parameters](#step2)
3. [Execute inverse planning](#step3)
4. [Import additional patient data](#step4)

If you prefer to only use the GUI to execute matRad, check out the [matRadGUI tutorial](How-to-execute-matRadGUI).

<a name="step1" />

## Step 1: Open matRad folder in MATLAB

To use matRad you need to open the matRad folder in MATLAB.
Open MATLAB and navigate to the location of the files; if you have cloned the repository, it is most likely located in your local Github folder (e.g._'C:\Users\username\Documents\GitHub\matRad'_).

Inside the matRad folder there are several MATLAB functions used to run matRad, named _matRad_*.m_, and _*.mat_ files containing base data and exemplary patient data sets.
The main script to run matRad is called [matRad.m](https://github.com/e0404/matRad/blob/master/matRad.m). It can be executed section by section.

<a name="step2" />

## Step 2: Set patient-specific parameters
In the first section, the patient specific parameters have to be set ([see image below](#parametersScreenshot)):

1. [Which patient (data) should be loaded](#patientSelection)
2. [Which beam angles should be used](#angles)
3. [Which radiation mode should be used](#radMode)

<a name="patientSelection" /> 

__1. Selecting a patient__

Lines 20-24 in the [screenshot](#parametersScreenshot) show the patient data sets available by default. Un-comment the data set you wish to use. The dose parameters for the different volumes (min. dose, max. dose, penalties) are set within the patient data set [cst-cell](The-cst-cell). If you wish, you can adjust these parameters before executing matRad.

<a name="angles" />

__2. Selecting beam angles__

Lines 35-36 in the [screenshot](#parametersScreenshot) are used to set the gantry and couch angles. Here you can set any angles from 0-359°. Make sure that you always create pairs of gantry and couch angles; otherwise, you won't be able to execute the inverse planning!

<a name="radMode" />

__3. Selecting radiation mode__

The radiation mode can be set in line 28 in the [screenshot](#parametersScreenshot). You can choose between photons, protons and carbon. 

If you decide to use protons or carbon, it is possible to set the lateral spot spacing (line 34). When using carbon, you can also choose between a physical optimization (_'none'_), an optimization of the biological effect (_'effect'_) or an optimization of the RBE-weighted dose (_'RBExD'_) by adjusting the parameter _pln.propOpt.bioOptimization_ in line 47.

In case you choose photons, it is possible to run an additional MLC sequencing by setting _pln.propOpt.runSequencing_ (line 50) and direct aperture optimization is accessible through _pln.propOpt.runDAO_ (line 49). 

The desired number of fractions can be set in line 31 in the [screenshot](#parametersScreenshot).

The other parameters set in this section are generated automatically and should not be changed.

<a name="parametersScreenshot" />
Screenshot of the parameters section:
[[/images/parametersScreenshot.png]]

<a name="step3" />

## Step 3: Execute inverse planning
The [matRad.m](https://github.com/e0404/matRad/blob/master/matRad.m) script can now be executed step by step:

1. [Load settings](#Settings)
2. [Initial visualization](#initVis)
3. [Generate steering file](#STF)
4. [Dose calculation](#doseCalc)
5. [Inverse planning for IMRT](#invPlanning)
6. [Sequencing](#sequencing)
7. [Direct aperture optimization](#DAO)
8. [Visualization of the resulting treatment plan](#resultVis)
9. [Show DVH and quality indicators](#DVH)


To evaluate a single section, you have to "activate" it (_Left-click_ inside section) and then use _ctrl + enter_ or use _Right-click_ &#8594; _Evaluate Current Section_.

<a name="Settings" />

__1. Load settings__

Now you can execute the first section. You should see, among others, the variables _cst, ct_ and _pln_ in your Workspace.

[[/images/parametersLoadedScreenshot.png | width = 300px]]

<a name="initVis" />

__2. Initial visualization__

After the patient data is loaded, you can execute the second section to open the GUI:

[[/images/executeGUIScreenshot.png]]

In the GUI you can view the patient CT, change the plan parameters and adjust the optimization parameters.

[[/images/GUI-Guide_loadedGUIScreenshot.png | width = 650px]] 
 
The usage of the GUI is explained in more detail in the [matRadGUI tutorial](How-to-execute-matRadGUI). Here we will focus on the "manual" execution of the matRad script. To "manually" change the optimization parameters, you can adjust the _cst_-cell (see [cst-cell documentation](The-cst-cell) for more information).

<a name="STF" />

__3. Generate steering file__

In this section, the steering file _stf_ is created and the matRad steering information is stored as a struct (see [stf-struct](The-stf-struct) for more information).

[[/images/STFScreenshot.png]]

The Command Window should show the progress.

[[/images/calcSTFScreenshot.png]]

<a name="doseCalc" />

__4. Dose calculation__

In this section, the dose influence matrix _dij_ for the defined beam angles is calculated (see [dij-struct](The-dij-struct) for more information).

[[/images/doseCalcScreenshot.png]]

Again, the progress should be shown in the Command Window.

[[/images/doseCalcProgScreenshot.png]]

<a name="invPlanning" />

__5. Fluence optimization__

In this section, the fluence is optimized to find the bixel  (_photons_) or spot (_protons/carbon_) weights minimizing the objective function.

[[/images/invPlanningScreenshot.png]]

During this process, the current objective function value is displayed:

[[/images/invPlanningProgScreenshot.png]]

<a name="sequencing" />

__6. Sequencing__

For photon IMRT the application of a multileaf collimator is necessary. By sequencing, the applicable dose distribution can be simulated. The fourth input of _matRad_engelLeafSequencing(resultGUI,stf,dij,**7**)_ is the number of stratification levels. You can adjust this number to use the number of levels you want.

[[/images/sequencingScreenshot.png]]

When the sequencing is finished, the [result-struct](https://github.com/e0404/matRad/wiki/The-resultGUI-struct) is updated.

<a name="DAO" />

__7. Direct aperture optimization__

For photon therapy, the multileaf collimator sequencing can be further refined by using an experimental gradient-based direct aperture optimization algorithm, where leaf settings and aperture intensities are optimized simultaneously. Further information including references about the direct aperture optimization algorithm can be found directly in the source code or in the technical documentation about the [fluence optimization](Fluence-optimization).
[[/images/daoScreenshot.png]]

<a name="resultVis" />

__8. Visualization of the resulting treatment plan__

Now you can visualize the resulting treatment plan using the GUI.

[[/images/doseVisGUIScreenshot.png]]

In the GUI you can see the resulting dose distribution for the calculated treatment plan. You can choose which plane and slice should be displayed. You can also display a dose profile plot by changing _Type of plot_ from _intensity_ to _profile_.  
If you have chosen a biological optimization, then you have several parameters to be displayed (e.g. RBE-weighted dose, biological effect, &#945; or &#946; values). 

[[/images/GUI-Guide_optimizedGUIScreenshot.png | width = 650px]]

<a name="DVH" />

__9. Show DVH and quality indicators__

In this section, the dose-volume histograms (DVH) are calculated and visualized.

[[/images/DVHScreenshot.png]]

[[/images/DVHVisScreenshot.png | width = 650px]]

The  diagram shows the DVH and in the table, you see the mean, maximum and minimum dose for every VOI. Additionally, the dose and dose-volume coefficient for several confidence levels are displayed. 



<a name="step4" />

## Step 4: Import additional patient data

matRad supports the import of patient data stored in the DICOM format. A set of functions designed for this purpose can be found in the subfolder [dicom](https://github.com/e0404/matRad/tree/master/dicom). For more information about the usage of the import functions please check out the [dicom import wiki page](The-dicom-import).