The goal of the fluence optimization is to find a set of bixel/spot weights which yield the best possible dose distribution according to the clinical objectives and constraints underlying the radiation treatment.

For mathematical optimization, these clinical objectives and constraints have to be translated into mathematical objectives and constraints. matRad supports the mathematical optimization of a weighted sum of objetives to help finding an optimal trade-off between adequate target coverage and normal tissue sparing for an individual patent as well as the formulation of constraints. The individual objectives and constraints are defined per structure and can be chosen by the user and include, among others:

* squared overdosage objective,
* squared underdosage objective,
* squared dose deviation objective,
* mean dose objective,
* equivalent uniform dose objective,
* min/max dose constraints, 
* DVH point objectives and constraints.

The overall fluence optimization process is coordinated by the matRad function [matRad_fluenceOptimization.m](https://github.com/e0404/matRad/blob/master/matRad_fluenceOptimization.m). 

### Since Version 3.0.0
_Since version 3.0.0 objectives and constraints are implemented with an object oriented approach. For the old format, see further down below._
At the moment, matRad allows for Objectives and Constraints based on Dose. Each objective and constraint is defined in a class, found in the optimization/+DoseObjectives & optimization/+DoseConstraints. This enables the easy implementation of new (dose-based) constraints & objectives by writing your own class, inheriting from ``matRad_DoseObjective`` or ``matRad_DoseConstraint``, and implementing the therein declared interface, i.e. the parameter definition, and respective objective/constraint function and its gradient/jacobian.
New objectives/constraints are then automatically recognized also in the GUI.

This is extended to the implementation of Optimization Problems and optimizers. An optimization problem combines the single objectives into an objective function and organizes the constraint structure to give a standard optimization problem to the optimizer. matRad defaults to the [IPOPT](https://www.coin-or.org/Ipopt/) package for large scale non-linear optimization which is included via a MEX file and interfaced in ``matRad_OptimizerIPOPT``. Matlab's proprietary fFmincon support ist added in ``matRad_OptimizerFmincon``, other optimizers may be added as well. So far, only non-linear constrained optimization is supported by matRad_OptimizationProblem and for optimizers. 
Optimizers can be changed by setting ``pln.propOpt.Optimizer``.
The ``matRad_OptimizationProblem`` class also enables to implement advanced planning problems, like direct aperture optimization as implemented in ``matRad_OptimizationProblemDAO``.

### Before Version 3.0.0
The objectives and constraints are stored as an [dose objective struct](https://github.com/e0404/matRad/wiki/The-cst-cell#DoseParam) within the [cst cell array](https://github.com/e0404/matRad/wiki/The-cst-cell). The objectives and constraints can be set including all necessary parameters via the [matRad GUI](https://github.com/e0404/matRad/wiki/How-to-execute-matRadGUI#set-optimization-parameters). All functions involved in the optimization process are located in a subfolder "optimization" within the matRad root folder. matRad relies on the [IPOPT](https://www.coin-or.org/Ipopt/) package for large scale non-linear optimization which is included via a MEX file. IPOPT requires call back functions for objective function, gradient, constraint, and jacobian evaluation. We use the wrapper functions [matRad_objFuncWrapper.m](https://github.com/e0404/matRad/blob/master/optimization/matRad_objFuncWrapper.m), [matRad_gradFuncWrapper.m](https://github.com/e0404/matRad/blob/master/optimization/matRad_gradFuncWrapper.m), [matRad_constFuncWrapper.m](https://github.com/e0404/matRad/blob/master/optimization/matRad_constFuncWrapper.m), and [matRad_jacobFuncWrapper.m](https://github.com/e0404/matRad/blob/master/optimization/matRad_jacobFuncWrapper.m) to coordinate the evaluation of all defined objectives and constraints.

## Optimization based on dose, effect, and RBE weighted dose

All optimization functionalities work equally for optimization processes based on physical dose as well as biological effect [Wilkens & Oelfke (2006)](http://iopscience.iop.org/0031-9155/51/12/009) and RBE-weighted dose dose according to [Krämer & Scholz (2006)](http://iopscience.iop.org/0031-9155/51/8/001). The biological effect and the RBE-weighted dose are calculated with &#945; and &#946; base data that has been calculated according to the local effect model IV. &#945; and &#946; tables are available as part of the base data set [carbon_Generic.mat](https://github.com/e0404/matRad/blob/master/carbon_Generic.mat) which is provided with the matRad release.

## Direct aperture optimization

For photons, matRad also features an experimental direct aperture optimization that largely follows the implementation described in [Wild et al. (2015)](http://scitation.aip.org/content/aapm/journal/medphys/42/5/10.1118/1.4914863) which is based on [Bzdusek et al. (2009)](http://www.ncbi.nlm.nih.gov/pubmed/19610322) and (with some modification) [Unkelbach & Cassioli (2012)](http://iopscience.iop.org/article/10.1088/0031-9155/58/2/301/meta;jsessionid=B918D167B0BD2950E5A559F03F6CC517.c2.iopscience.cld.iop.org).

## Volumetric arc therapy

