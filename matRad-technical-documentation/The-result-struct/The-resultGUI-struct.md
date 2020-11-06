The optimization output is declared as _resultGUI_ and contains at least two fields. The first field _w_ contains the optimized weights and the second field specified as _physicalDose_ holds the physical dose cube in ct dimensions N<sub>x</sub> &times; N<sub>y</sub> &times; N<sub>z</sub> (_N<sub>x, y and z</sub> = number of voxels in x-, y- and z-direction_).
Each field in the _resultGUI_ struct can be easily accessed via MATLAB's dot-operator. For instance, _resultGUI.w_ outputs the fluence weight vector.

In case of performing a biological optimization using carbon ions, the _resultGUI_ struct holds several additional cubes as fields:
* _resultGUI.effect_ - represents the biological effect cube
* _resultGUI.RBExDose_ - contains the biological effective dose = RBE x physical dose
* _resultGUI.RBE_ - holds the relative biological effectiveness cube
* _resultGUI.alpha_ - represents the radiosensitivity parameter &#945;<sub>Particle</sub> cube stemming from the linear quadratic model 
* _resultGUI.beta_  - represents the radiosensitivity parameter &#946;<sub>Particle</sub> cube stemming from the linear quadratic model

Executing _matRadGUI_ in MATLAB's command window will start the GUI and will display all available data of _resultGUI_.
