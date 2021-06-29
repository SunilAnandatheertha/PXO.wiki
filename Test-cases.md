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
To reproduce the test-cases, run steps detailed in examples, [See here](https://github.com/SunilAnandatheertha/PXO/wiki/Test-cases#test-cases), one at a time, in order.
***

***
# Test cases
The following test cases are available. (Click on the test case to view its details)
1. [Test Case 01](https://github.com/SunilAnandatheertha/PXO/wiki/Test-case---01): **Introduction**: This is a very detailed test case demonstrating all the above 3 jobs. Intention is to highlight the base and extended capabilities of PXO. Other test cases are given consisely and accordingly, but, it follows that they too can be elaborated to the same extent as in the present Test Case 01. **This test case details**: Simulations are perfoemed on a 50 x 50 lattice with uniform grid having no perturbation, 32 states are used, 2000 Monte Carlo iterations, only SLSP with a volume fraction of 0.01 is used, data write interval is set to 500 Monte Carlo steps (MCS) and the solver algorithm used is 01.
2. [Test Case 02](https://github.com/SunilAnandatheertha/PXO/wiki/Test-case--02): **Particle limited grain growth**:  .
3. [Test Case 03](https://github.com/SunilAnandatheertha/PXO/wiki/Test-case--03): **Including Metropolis transition probability**:  .
4. [Test Case 04](): **Generating grain morphological anisotropy**:  .
5. [Test Case 05](): **Controlling spatial distribution of particles**:  .
6. [Test Case 06](https://github.com/SunilAnandatheertha/PXO/wiki/Test-Case---Voronoi-tessellation): **Generate Grain structure from Voronoi tessellation**:  Currently, you can use PXO to make Voronoi tessellation based grain structure over a triangular and random lattice.
***

# **Variable illustrations**

***
