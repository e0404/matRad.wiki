# Intensity modulated radiation therapy (IMRT)

1. Open matRad’s graphical user interface (GUI) by executing 'matRadGUI' in the command prompt. In the upper left box click on the button ‘**Load  .mat**’ and select the TG119.mat file to load the TG119 phantom dataset into matRad. You can find it in the subfolder _phantoms_.

[[/images/PracticalTreatmentPlanning_01.png | width=750px]]

2. Next, lets define the following treatment plan parameters:

[[/images/PracticalTreatmentPlanning_02.png | width=750px]]

Now the plan denotes an IMRT photon treatment plan comprised of five photon beams impinging in 75 degree gantry angle steps. The corresponding couch angles are set to 0 degree. In addition, the bixel spacing is set to 5mm.

3. Next, define the following objectives for optimization in the table below:

[[/images/PracticalTreatmentPlanning_03.png | width=750px]]

By this means, we are penalizing a dose greater than 20 Gy to the core structure and a dose greater than 30 Gy to the BODY structure. In contrast, we prescribed a dose of 50 Gy to the target structure and penalized its under- and over-dosage equally. Please note that we have additionally defined a maximum dose constraint of 25 Gy for the core structure. This means that no single voxel in the core structure is allowed to exceed a dose value of 25 Gy. 

4. In the next step, calculate the dose influence matrix by clicking ‘**Calc. influence Mx**’. The dose deposition of each beamlet for unit intensity is now being calculated.

[[/images/PracticalTreatmentPlanning_04.png | width=750px]]

5. After a successful dose calculation, we now want to optimize the dose distribution with respect to the objectives and the constraint we have previously defined in the table. Click the button ‘**Optimize**’.

[[/images/PracticalTreatmentPlanning_05.png | width=750px]]

6. After the optimization converges, the final dose distribution is displayed in the graphical user interface.
Use the display options on the right hand side of the GUI to exploit the optimized dose distribution.

[[/images/PracticalTreatmentPlanning_06.png | width=750px]]

7. Hit the ‘**Save to GUI**’ button to store the current result in the GUI. This allows you to create new treatment plans without losing existing results. In this case, we are labeling the result '5_beams' and save it. 

[[/images/PracticalTreatmentPlanning_07.png | width=750px]]

8. By clicking on the ‘**Show DVH/QI**’ button, the dose volume histogram is rendered along with quality indicators in a separate figure window. Since matRad is always optimizing the fraction-dose, you now have to check if the maximum dose constraint to the core structure is not violated. Check in the DVH and in the quality indicators if the dose to the core structure does not exceed 25 Gy / 30 fractions = 0.833 Gy per fraction.
Explore the trade-off between target coverage and OAR sparing by (i) changing penalty and dose values and (ii) performing a re-optimization.

[[/images/PracticalTreatmentPlanning_08.png | width=750px]]

9. Now let's define a new treatment plan with a finer gantry angle spacing. Instead of a 75 degree spacing we define a 55 degree spacing which results in 7 beams in total. Please also adapt the number of couch angles accordingly.

[[/images/PracticalTreatmentPlanning_09.png | width=750px]]

10. As we have changed the treatment plan geometry we have to calculate a new dose influence matrix and have to optimize the dose distribution again. Thus click ‘**Calc. influence Mx**’ and then ‘**Optimize**’ (steps 4 and 5). Finally, visualize again the DVH and compare it to the previous DVH. The dose fall-off should now be steeper in the target compared to the 5 beam treatment plan. Now save again the current dose distribution as '7_beams_unseqeuenced' by clicking on the **Save to GUI** button. Next, assess the D95% (Target) of the current treatment plan.

[[/images/PracticalTreatmentPlanning_10.png | width=750px]]

11. In the drop-down menu **Display option** you can now switch back to the dose distribution of the 5 beam treatment plan and compare it to the 7 beam treatment plan.

[[/images/PracticalTreatmentPlanning_11.png | width=750px]]

12. Now turn on **Run Sequencing** with 3 stratification levels in the Plan Parameters section and **Optimize** again. 


[[/images/PracticalTreatmentPlanning_12.png | width=250px]]

Next, determine the 
*  D95% (Target) to the sequenced treatment plan
*  Change the number of stratification levels to 9.
*  What happens to the D95% (Target)?
	
When hitting the camera icon on the upper left corner of the GUI you can save a screenshot of the current visualization.

# IMRT treatment planning for a more realistic patient case

Load a new patient by clicking on **Load *.mat** data and choose HEAD_AND_NECK.mat to load the head and neck patient case. You can find it in the subfolder _phantoms_. Next, inspect the geometry of the patient by scrolling through the axial slices. With **Open 3D-View** you get a 3 dimensional illustration of the patient.

Make sure the radiation mode is set to **photons**. 
You are free to choose the number of beams, the gantry and couch angles as well as penalties and dose objectives/constraints.
The aim is to assess a treatment plan that fulfils the following criteria:
*	D95% to PTV 63/70 at least 63/70 Gy   	
*	Mean dose to parotid glands < 20 Gy  		
*	Max dose to spinal cord < 50 Gy		
*	No dose hot spots in normal tissue

Next, set the radiation mode to protons and try to comply with the criteria above.
You are free to choose the number of beams, the gantry angles, the couch angles, the penalty and the dose objectives.

# Intensity modulated protontherapy (IMPT)

1. Open matRad’s graphical user interface (GUI) by executing 'matRadGUI' in the command prompt. In the upper right box click on the button ‘**Load *.mat**’ and select the TG119.mat file to load the TG119 phantom dataset into matRad. You can find it in the subfolder _phantoms_. 

[[/images/PracticalTreatmentPlanning_01.png | width=750px]]

2. Next, let's define the following treatment plan parameters:

[[/images/PracticalTreatmentPlanning_13.png | width=750px]]

Calculate the dose distribution for protons and then optimize it. Hit the **Calc. influence Mx.** and then the  **Optimize** button.

[[/images/PracticalTreatmentPlanning_14.png | width=750px]]

* Compare the dose distribution to the photon treatment plan – what are the most striking differences?
* Compare the single beam proton treatment plan to the single beam photon treatment plan.
* Switch to carbon ions and select 'none' as type of optimization.  Next, hit the **Calc. influence Mx** and then the  **Optimize** button. What are the differences compared to the proton treatment plan, in particular when focusing on the core structure?