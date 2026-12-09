---
layout: project
title: Materials Final Project
description: CAD and Ansys
technologies: [MATLAB, CAD, Ansys]
image: /assets/images/3270_final_coverpic.jpeg
---

1) The Baseline Design

1.1) Results
a) Results from hand calculation of base design showing maximum normal stress (anywhere) and deflection of the load point.

![Photo of MATLAB]({{ "assets/images/3270_baseline_matlab_revised.jpeg" | relative_url }}){: .result-image }


b) Results from FEM calculation of base design. From the FEM find the maximum normal stress (anywhere) and deflection of the load point.

![Photo of FEM]({{ "assets/images/3270_baseline_ansys.jpeg" | relative_url }}){: style="display: block; width: 100%; max-width: 600px; height: auto; margin: 1rem auto;" }

![Photo of FEM Part 2]({{ "assets/images/3270_baseline_ansyspart2.jpeg" | relative_url }}){: .result-image }

1.2) Questions
a) How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

The FEM max normal stress is higher than the hand calculated max normal stress. The two values are different because the hand calculation uses σ = Mc/I which gives the nominal bending stress assuming a smooth and linear stress distribution. The FEM solves the full 3D elasticity problem and reports the largest stress at any node in the model. Therefore, the two values differ and the FEM maximum normal stress is more likely to be higher.

b) How do the FEM and hand calculated displacements compare? If they differ, why?

The FEM and hand calculated displacements are pretty similar. The hand-calculated deflection is 0.4214 in and the FEM value is 0.424 in. The small difference exists because beam theory assumes a perfectly rigid clamp and ignores shear deformation while the FEM models the entire 3D part. Therefore, the clamped region can flex a little bit and the shear adds a little more deflection. This makes the FEM more flexible and provides a slightly larger deflection.




2) Your Design

2.1) Results
a) Image(s) of CAD model. Must show all key dimensions.
![Photo of CAD]({{ "assets/images/3270_cad.jpeg" | relative_url }}){: style="display: block; width: 100%; max-width: 600px; height: auto; margin: 1rem auto;" }

b) Describe material used and its relevant mechanical properties.

c) Diagram communicating how loads and boundary conditions were applied to your FEM model.

d) Contour plot of maximum normal stress from FEM
![Photo of FEM]({{ "assets/images/materials_FEM.webp" | relative_url }}){: style="display: block; width: 100%; max-width: 600px; height: auto; margin: 1rem auto;" }

e) Summarize results from FEM calculation showing maximum normal stress (anywhere) and load point deflection

f) Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion resistance of your design.



2.2) Reflection
a) What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

b) What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

c) Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

d) As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?


