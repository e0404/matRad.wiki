## This is the quick setup guide for matRad

To get matRad running you have two options:

### 1. Source Code for people with Matlab installation: 
If you have MATLAB you can just [get a local copy of the matRad source code](How-to-get-a-local-copy). Then you have to choose whether you want to [use the matRad GUI](How-to-execute-matRadGUI) or [execute the matRad script](How-to-execute-matRad).

### 2. Standalone installation: 
If you do not have MATLAB installed on your PC you are restricted to use matRad's standalone application. For this option a MATLAB installation is not required. The installer is available for Windows, Mac and Linux [with the latest matRad release](https://github.com/e0404/matRad/releases/latest). 

Steps for installation:
1.  Download the matRad installer for your system )[Win64](https://github.com/e0404/matRad/releases/download/2.10.0/matRad_installerWin64_v2.10.0.exe), [Mac64](https://github.com/e0404/matRad/releases/download/2.10.0/matRad_installerMac64_v2.10.0.dmg), [Linux64][https://github.com/e0404/matRad/releases/download/2.10.0/matRad_installerLinux64_v2.10.0.install])

### 3. Patient/Phantom files
The patient files should be included with the installer and will be installed into the desired location. For windows, for example, they can be found within the "application" folder of the chosen installation directory. Moreover, we also provide extra links to the open source patient files stored in matRad's native *.mat format for a [head and neck case](https://github.com/e0404/matRad/blob/master/phantoms/HEAD_AND_NECK.mat), a [liver case](https://github.com/e0404/matRad/blob/master/phantoms/LIVER.mat), a [prostate case](https://github.com/e0404/matRad/blob/master/phantoms/PROSTATE.mat), a [box phantom](https://github.com/e0404/matRad/blob/master/phantoms/BOXPHANTOM.mat), and AAPM's [TG119 phantom](https://github.com/e0404/matRad/blob/master/phantoms/TG119.mat). Otherwise you need to start with a [DICOM import of your own patient data](The-dicom-import).

***

An overview of the functions of the matRad GUI can be found [here](The-matRad-GUI).

If you want to import patient data, check out [the dicom import functionality](The-dicom-import).