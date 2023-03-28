# Modelling the motion

For our next trick, we will spin the rotor and compute the magnetostatic problem for multiple rotation angles. There are several methods in the literature that we can choose from to achieve this behavior, such as

* The **lock-step** method [5,6]

* The **moving band**/**sliding surface** method [4,8]

* **Lagrange multipliers** [3,7]

* (Nitsche-type) **Mortar** methods [2,9] <span style="color:blue">Josef, Felix, Michael W, Eva</span>.

* **DG** methods [1]

## Workflow

Adapt your code from last week and compute the magnetostatic solution for multiple angles. For simplicity, set the current $j=0$ for now. Also remember to rotate the orientation of the magnets as well, as you are rotating the... rotor.

## Bibliography



[1] - [2001 - AlottoBertoniPerugia - Discontinuous FEM for the simulation of rotating EMs](https://www.emerald.com/insight/content/doi/10.1108/03321640110383320/full/html?skipTracking=true)

[2] - [2001 - BuffaMadayRapetti - A sliding mesh-mortar method for a two dimensional eddy currents model of electric engines](https://www.esaim-m2an.org/articles/m2an/abs/2001/02/m2an0037/m2an0037.html)

[3] - [2010 - LangeHenrotteHameyer - A variational formulation for nonconforming sliding interfaces in FE analysis of EMs](https://ieeexplore.ieee.org/document/5512932?tp=&arnumber=5512932&contentType=Journals%20%26%20Magazines)

[4] - [1995 - Tsukerman - Accurate computation of 'ripple solutions' on moving FE meshes](https://ieeexplore.ieee.org/document/376307)

[5] - [1998 - Emson - Modelling eddy currents induced by rotating systems](https://ieeexplore.ieee.org/document/717599)

[6] - [1988 - PrestonReeceSangha - Induction motor analysis by time-stepping techniques](https://ieeexplore.ieee.org/document/43959)

[7] - [1990 - RodgerLaiLeonard - Coupled elements for problems involving movement](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=106375)

[8] - [1992 - Sadowski - Finite element torque calculation in electrical machines while considering the movement](https://ieeexplore.ieee.org/document/123957)

[9] - [2012 - Schöberl - Nitsche-type Mortaring for Maxwell’s Equations (talk)](https://www.asc.tuwien.ac.at/~schoeberl/wiki/talks/talk_maxwell_nitsche.pdf)