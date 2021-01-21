![BRIEF INFO](https://github.com/SunilAnandatheertha/PXO/blob/main/Wiki_images/PXO-structure/Variable%20reference/PXO-structure-var.ref-01.jpg)
FIGURE-PXOStructure-Var.Ref.-01.v1.0: CAPTION [_@ WIKI IMAGE loc and name_]
The structure Lattice is declared a global variable and is shown in the above figure stores user primary and secondary information about the lattice. Its level 1 sub-structures include type, size, q, orientations, Zener, s__MATLAB_Indices, S__MATLAB_Indices__Bounds and ColourMatrix_RGB_UnitNorm.
	 “type” indicates the underlying lattice type. Its sub-structures are self-explanatory. The number of nearest neighbours to be considered in calculating H is provided under the root structure “MC_Param”.
	“size” indicates the details of the grid. ‘i’ and ‘j’ are . WRITE HERE. ‘x’ and ‘y’ are the coordinates of the grid points and the ‘Pert_Fac’ controls the random perturbation introduced to ‘x’ and ‘y’.
	“q” is the total number of unique (states)/(configuration)/(crystal orientation) of the system.
	“orientations” is the grid of unique q value at each grid point. ‘s’ is the state matrix and ‘s__1_to_numel_s’ is the matrix having MATLAB’s indices of s (SEE IF THIS IS CORRECT).
	“ColourMatrix_RGB_UnitNorm” is a ‘q X 3’ vector storing normalized components of colour vectors r[0:255], g[0:255] and b[0:255]. Unit-normalization is done by 255. This is a random distribution with each colour associated to every unique value in “orientations”.
	“s__MATLAB_Indices” EXPLAIN HERE
	“s_MATLAB_Indices__Bounds” EXPLAIN HERE
“zener” stores information of 2nd  phase particles. Its substructures include “slsp”, “slspc”, “cnt” and “cntc”. They stand for “single lattice site particles”, “single lattice site particle clusters”, “carbon nanotube type particles” and “carbon nanotube type particle clusters” respectively.


![BRIEF INFO](https://github.com/SunilAnandatheertha/PXO/blob/main/Wiki_images/PXO-structure/Variable%20reference/PXO-structure-var.ref-02.jpg)
FIGURE-PXOStructure-Var.Ref.-02.v1.0: CAPTION [_@ WIKI IMAGE loc and name_]

![BRIEF INFO](https://github.com/SunilAnandatheertha/PXO/blob/main/Wiki_images/PXO-structure/Variable%20reference/PXO-structure-var.ref-03.jpg)
FIGURE-PXOStructure-Var.Ref.-03.v1.0: CAPTION [_@ WIKI IMAGE loc and name_]

![BRIEF INFO](https://github.com/SunilAnandatheertha/PXO/blob/main/Wiki_images/PXO-structure/Variable%20reference/PXO-structure-var.ref-04.jpg)
FIGURE-PXOStructure-Var.Ref.-04.v1.0: CAPTION [_@ WIKI IMAGE loc and name_]

![BRIEF INFO](https://github.com/SunilAnandatheertha/PXO/blob/main/Wiki_images/PXO-structure/Variable%20reference/PXO-structure-var.ref-05.jpg)
FIGURE-PXOStructure-Var.Ref.-05.v1.0: CAPTION [_@ WIKI IMAGE loc and name_]
