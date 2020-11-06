[[https://rawgit.com/wiki/e0404/matRad/images/matrad_blank.svg | height = 25px]] features a very modular and sequential design which is reflected in the [matRad script](How-to-execute-matRad). After [importing your own data](The-dicom-import) or [loading one of the provided cases](The-CORT-dataset), you can start working with matRad dose calculation and optimization modules. The four main parts of the matRad workflow are

[[/images/matRad_steps.png | height = 350px]]

Information about the individual modules is given in the following subsections:

**[Set treatment plan parameters](Set-treatment-plan-parameters)**

**[Dose influence matrix calculation](Dose-influence-matrix-calculation)**

**[Fluence optimization](Fluence-optimization)**

**[Visualization](Visualization)**

<a name="how2cite" />

## How to cite matRad

**[matRad publications](How-to-cite-matRad)**

<a name="variables" />

## [[https://rawgit.com/wiki/e0404/matRad/images/matrad_blank.svg | height = 25px]]'s most important MATLAB variables

**[pln-struct](The-pln\-struct)**
Treatment plan information 

**[ct-struct](The-ct\-struct)**
CT-data

**[cst-cell array](The-cst-cell)**
Structure sets, inverse planning objectives, and other meta-information

**[stf-struct](The-stf-struct)**
Steering information

**[dij-struct](The-dij-struct)**
Dose influence data

**[result-struct](The-resultGUI-struct)**
Resulting dose distribution, RBE cube etc..

<a name="addInfo" />

## Additional information

**[How to run matRad with Octave](How-to-run-matRad-with-Octave)**

**[matRad coordinate system](The-matRad-coordinate-system)**

**[The CORT dataset](The-CORT-dataset)**

**[DICOM import](The-dicom-import)**

**[Minimum system requirements](Minimum-System-Requirements)**
