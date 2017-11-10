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

Inside the matRad folder there are several MATLAB functions used to run matRad, named "matRad_*.m, and *.mat files containing base data and exemplary patient data sets.
The main script to run matRad is called "matRad.m". It can be executed section by section.

<a name="step2" />

## Step 2: Set patient-specific parameters
In the first section, the patient specific parameters have to be set ([see image below](#parametersScreenshot)).:

1. [Which patient (-data) should be loaded](#patientSelection)
2. [Which beam angles should be used](#angles)
3. [Which radiation mode should be used](#radMode)

<a name="patientSelection" />
**Selecting a patient**

Lines 24-28 in the [screenshot](#parametersScreenshot) show the patient data sets available by default. Un-comment the data set you wish to use. The dose parameters for the different volumes (min. dose, max. dose, penalties) are set within the patient data set [cst](The-cst-cell). If you wish, you can adjust these parameters before executing matRad.

<a name="angles" />
**Selecting beam angles**

Lines 32-33 in the [screenshot](#parametersScreenshot) are used to set the gantry and couch angles. Here you can set any angles from 0-359°. Make sure that you always create pairs of gantry and couch angles; otherwise, you won't be able to execute the inverse planning!

<a name="radMode" />
**Selecting radiation mode**

The Radiation mode can be set in line 38 in the [screenshot](#parametersScreenshot). You can choose between photons, protons and carbon. 

If you decide to use protons or carbon, it is possible to set the lateral spot spacing (line 31). When using carbon, you can also choose between a physical optimization (_'none'_), an optimization of the biological effect (_'effect'_) or an optimization of the RBE-weighted dose (_'RBExD'_) by adjusting the parameter _pln.bioOptimization_ in line 39.

In case you choose photons, it is possible to run an additional MLC sequencing by setting _pln.runSequencing_ and direct aperture optimization is accessible through _pln.runDAO_. 

The desired number of fractions can be set in line 41 in the [screenshot](#parametersScreenshot).

The other parameters set in this section are generated automatically and should not be changed.

<a name="parametersScreenshot" />
Screenshot of the parameters section:
[[/images/parametersScreenshot.png]]

<a name="step3" />

## Step 3: Execute inverse planning
The matRad.m script can now be executed step by step:

1. [Load settings](#Settings)
2. [Initial visualization](#initVis)
3. [Generate steering file](#STF)
4. [Dose calculation](#doseCalc)
5. [Inverse planning for IMRT](#invPlanning)
6. [Sequencing](#sequencing)
7. [Direct aperture optimization](#DAO)
8. [Visualization of the resulting treatment plan](#resultVis)
9. [Show DVH and quality indicators](#DVH)


To evaluate a single section, you have to "activate" it (_Left-click_ inside section) and then use "ctrl + enter" or use _Right-click_ &#8594; _Evaluate Current Section_.

<a name="Settings" />
**1. Load settings**

Now you can execute the first section. You should see the variables _cst, ct_ and _pln_ in your Workspace.

[[/images/parametersLoadedScreenshot.png | width = 300px]]

<a name="initVis" />
**2. Initial visualization**

After the patient data is loaded, you can execute the second section to open the GUI:

[[/images/executeGUIScreenshot.png]]

In the GUI you can view the patient CT, change the plan parameters and adjust the optimization parameters.

[[/images/GUI-Guide_loadedGUIScreenshot.png | width = 650px]] 
 
The usage of the GUI is explained in more detail in the [matRadGUI tutorial](How-to-execute-matRadGUI). Here we will focus on the "manual" execution of the matRad script. To "manually" change the optimization parameters, you can adjust the _cst_-cell (see [cst-cell documentation](https://github.com/e0404/matRad/wiki/The-cst-cell) for more information).

<a name="STF" />
**3. Generate steering file**

In this section the steering file [_stf_](The-stf-struct) is created and the matRad steering information is stored as a struct.

[[/images/STFScreenshot.png]]

The Command Window should show the progress:

[[/images/calcSTFScreenshot.png]]

<a name="doseCalc" />
**4. dose calculation**

In this section the dose influence matrix ([_dij-struct_](https://github.com/e0404/matRad/wiki/The-dij-struct)) for the defined beam angles is calculated.

[[/images/doseCalcScreenshot.png]]

Again the progress should be shown in the Command Window.

[[/images/doseCalcProgScreenshot.png]]

<a name="invPlanning" />
**5. Fluence optimization**

In this section the fluence is optimized to find the bixel  (_photons_) or spot (_protons/carbon_) weights minimizing the objective function.

[[/images/invPlanningScreenshot.png]]

During this process, the current objective function value is displayed:

[[/images/invPlanningProgScreenshot.png]]

<a name="sequencing" />
**6. sequencing**

For photon IMRT the application of a multileaf collimator is necessary. By sequencing the applicable dose distribution can be simulated. The fourth input of _matRad_engelLeafSequencing(resultGUI,stf,dij,**7**)_ is the number of stratification levels. You can adjust this number to use the number of levels you want.

[[/images/sequencingScreenshot.png]]

When the sequencing is finished, the [result-struct](https://github.com/e0404/matRad/wiki/The-result-struct) is updated.

<a name="DAO" />
**7. direct aperture optimization**

For photon therapy the multileaf collimator sequencing can be further refined by using an experimental gradient-based direct aperture optimization algorithm, where leaf settings and aperture intensities are optimized simultaneously. Further information inclduing references about the direct aperture optimization algorithm can be found directly in the source code or in the [technical documentation about the fluence optimization](https://github.com/e0404/matRad/wiki/Fluence-optimization).
[[/images/daoScreenshot.png]]

<a name="resultVis" />
**8. visualization of the resulting treatment plan**

Now you can visualize the resulting treatment plan using the GUI:

[[/images/doseVisGUIScreenshot.png]]

In the GUI you can see the resulting dose distribution for the calculated treatment plan. You can choose which plane and slice should be displayed. You can also display a dose profile plot by changing the plot type from _intensity_ to _profile_.  
If you have chosen a biological optimization, then you have several parameters you can choose to be displayed (e.g. RBE-weighted dose, biological effect, &#945; or &#946; values). 

[[/images/GUI-Guide_optimizedGUIScreenshot.png | width = 650px]]

<a name="DVH" />
**9. Show DVH and quality indicators**

In this section the Dose-Volume-Histograms are calculated and visualized.

[[/images/DVHScreenshot.png]]

[[/images/DVHVisScreenshot.png | width = 650px]]

The  diagram shows the DVH and in the table you will see the mean, maximum and minimum dose for every VOI. Additionally the dose and dose-volume coefficient for several confidence levels are displayed. 



<a name="step4" />

## Step 4: Import additional patient data

matRad supports the import of patient data stored in the DICOM format. A set of functions designed for this purpose can be found in the subfolder '_dicomImport_'. For more information about the usage of the import functions please check out [this wiki page](The-dicom-import).