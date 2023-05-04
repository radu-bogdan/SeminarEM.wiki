# Computing the torque

After computing the magnetostatic solution (for multiple rotation angles), the next step is to derive important physical quantities from the magnetic vector potential solutions. Our focus is on computing the (total) forces and the torque. We will implement the following methods:

* Magnetic **(co)energy derivation**
* Torque computation by using the **Maxwell stress tensor**
* **Arkkio's** method [3]
* Coulomb's **virtual work** [2]

For an overview of these methods, also see [1].

[1] - [1992 - Sadowski - Finite element torque calculation in electrical machines while considering the movement](https://ieeexplore.ieee.org/document/123957)

[2] - [1984 - CoulombMeunier - Finite element implementation of virtual work principle for magnetic or electric force and torque computation
](https://ieeexplore.ieee.org/document/1063232)

[3] - [1987 - Arkkio - Analysis of Induction Motors Based on the Numerical Solution of the Magnetic Field and Circuit Equations
](http://lib.tkk.fi/Diss/198X/isbn951226076X)

Eggshell-method:

[4] - [2004 - Henrotte - The Eggshell approach for the computation of electromagnetic forces in 2d and 3d](https://orbi.uliege.be/bitstream/2268/29071/1/pub_1132.pdf)

[5] - [2010 - Henrotte - Electromagnetic force computation with the Eggshell method](http://bib.iem.rwth-aachen.de/IEMpublications/AltesBib/2010FHEggshell.pdf)
