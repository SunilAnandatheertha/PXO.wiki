# **Getting started**
There are these 3 jobs you can do with PXO. Depending on the job, you will need the steps which follow.
* JOB: Carry out grain growth simulations and space partitioning **Steps 1 to 3 mandatory**
* JOB: Map texture to grain structure and carry out orientation distribution operations on the grain structures **Steps 1 to 4 mandatory, 5 optional**
* JOB: Generate finite element model for the grain structure **Steps 1 to 8 mandatory, 5 optional**
***
Open MATLAB (see [requirements](https://github.com/SunilAnandatheertha/PXO/wiki/Requirements) for details). Unzip the repo folder and set its path as PWD in MATLAB. Open the following PXO mcodes:
* STEP 1: Download repo and unzip. Set MATLAB Present Working Directory to folder _mcodes_ in the _unzipped folder name_
* STEP 2: open gss2d.m
* STEP 3: open Build___INPUT_PARAMS___Struct.m
* STEP 4: If MTEX 5.03 is not installed, get MTEX 5.03 from https://mtex-toolbox.github.io/download and install using `startup_mtex` command
* STEP 5-optional: In the interest of making results reproducible, use `rng(1)` at the beginning of gss2d.m
* STEP 6: If GMSH is not installed, get it from here: http://gmsh.info/ and Unpack it
* STEP 7: If MTEX2GMSH is not installed, get it from here: https://doriandepriester.github.io/MTEX2Gmsh/ and Unpack it to mtex2gmsh folder. Change MATLAB pwd to this and install it using `Install_MTEX2Gmsh` command. Point when asked for GMSH to `gmsh.exe` file and continue. This will get you both gmsh and mtex2gmsh.
* STEP 8: Revert PWD to your work folder having PXO mcodes and continue with `PXO\gss2d.m` !!

***
## Basic tutorials: Grain structure generation
1. [Basic tutorial 01-A](https://github.com/SunilAnandatheertha/PXO/wiki/BSC.01-SLSP.01): **Set data and solve ||| Do basic grain structure visualization**
2. [Basic tutorial 01-B](https://github.com/SunilAnandatheertha/PXO/wiki/BSC.02-SLSP.01): **Extract grain structure information using PXO**
4. [Basic tutorial 02](https://github.com/SunilAnandatheertha/PXO/wiki/Tutorial:-Voronoi-tessellation-based-grain-structure): **Generate Grain structure from Voronoi tessellation**:  Currently, you can use PXO to make Voronoi tessellation based grain structure over a triangular, rectangular and random lattice.
***
## Advanced tutorials: Grain structure generation
1. [Advanced tutorial 01](https://github.com/SunilAnandatheertha/PXO/wiki/ADV.TUT.01-A): **Grain structure analysis using mtex**
1. [Advanced tutorial 02](): **Generating grain morphological anisotropy**:  .
2. [Advanced tutorial 03](https://github.com/SunilAnandatheertha/PXO/wiki/Test-case--03): **Including Metropolis transition probability**:  .
3. [Advanced tutorial 04](): **Including Metropolis transition probability field**:  .
4. [Advanced tutorial 05](): **Complex gradient grain structures**:  .
***
## Basic tutorials: Spatial partitioning
1. [Basic tutorial 01](): **Partitioning with zero partition centroidal mobility**
2. [Basic tutorial 02](): **Gradient partitioning**
3. [Basic tutorial 03](): **Gradient partitioning**

## Test cases
1. [Test Case 01](https://github.com/SunilAnandatheertha/PXO/wiki/PXO-to-MTEX-to-ABAQUS-01): **Introduction**: This is a very detailed test case demonstrating all the above 3 jobs. Intention is to highlight the base and extended capabilities of PXO. Other test cases are given consisely and accordingly, but, it follows that they too can be elaborated to the same extent as in the present Test Case 01. **This test case details**: Simulations are perfoemed on a 50 x 50 lattice with uniform grid having no perturbation, 32 states are used, 2000 Monte Carlo iterations, only SLSP with a volume fraction of 0.01 is used, data write interval is set to 500 Monte Carlo steps (MCS) and the solver algorithm used is 01.

***