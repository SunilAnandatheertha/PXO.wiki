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
# Test cases
The following test cases are available. (Click on the test case to view its details)
1. [Test Case 01](https://github.com/SunilAnandatheertha/PXO/wiki/Test-case---01): **Introduction**: This is a very detailed test case demonstrating all the above 3 jobs. Intention is to highlight the base and extended capabilities of PXO. Other test cases are given consisely and accordingly, but, it follows that they too can be elaborated to the same extent as in the present Test Case 01. **This test case details**: Simulations are perfoemed on a 50 x 50 lattice with uniform grid having no perturbation, 32 states are used, 2000 Monte Carlo iterations, only SLSP with a volume fraction of 0.01 is used, data write interval is set to 500 Monte Carlo steps (MCS) and the solver algorithm used is 01.
2. [Test Case 02](https://github.com/SunilAnandatheertha/PXO/wiki/Test-case--02): **Particle limited grain growth**:  .
3. [Test Case 03](https://github.com/SunilAnandatheertha/PXO/wiki/Test-case--03): **Including Metropolis transition probability**:  .
4. [Test Case 04](): **Generating grain morphological anisotropy**:  .
5. [Test Case 05](): **Controlling spatial distribution of particles**:  .

***
# **Start here for test cases**
NOTE: `Definition` listing is at the end of this page.
From **FILE ACCESS**: `gss2d.m --> Build___INPUT_PARAMS___Struct.m`, check the following parameters are set to right values below:

`Set the lattice parameters:`

> * Lattice.type.square     = 1
> * Lattice.type.triangular = 0
> * Lattice.type.hexagonal  = 0
> * Lattice.size.i          = 100;
> * Lattice.size.j          = 100;
> * Lattice.size.i_incr     = 1.0;
> * Lattice.size.j_incr     = 1.0;
> * Lattice.size.Pert_Fac   = 0;

`Specify how many states are needed`

> * Lattice.q               = 2^1;----_**See definition**_

`Specify SLSP details`

> * Lattice.zener.slsp.want_slsp = 1;----_**See definition**_
> * Lattice.zener.slsp.Vol_Frac  = 1.00;----_**See definition**_

`Specify SLSPC details`

> * Lattice.zener.slspc.want_slspc            = 0;----_**See definition**_
> * Lattice.zener.slspc.typeofcluster         = {'circular'   , 1,
>                                               `'oval'       , 0,
>                                               `'rectangluar', 0,
>                                               `'randomized'};
> * Lattice.zener.slspc.noslspclusters        = 10;----_**See definition**_
> * Lattice.zener.slspc.clusterdistr          = {'circular'   , 0,
>                                               `'oval'       , 0,
>                                               `'rectangluar', 0,
>                                               `'triangular' , 0,
>                                               `'hexagfonal' , 0,
>                                               `'randomized' , 1};
> * Lattice.zener.slspc.islspcvf              = 05.00;----_**See definition**_
> * Lattice.zener.slspc.radiusfactorforcircle = 0.0500;----_See illustration: _
> * Lattice.zener.slspc.cif                   = 0.800;----_See illustration: _

`Specify fibrous slsp array details`

> * Lattice.zener.cnt.want_cnt                 = 0;----_**See definition**_
> * Lattice.zener.cnt.noofcnt                  = 0032----_**See definition**_
> * Lattice.zener.cnt.NpCNT                    = 0050;
> * Lattice.zener.cnt.genradiusfactor          = 1.00;
> * Lattice.zener.cnt.cntinsidefactor          = 0.95;
> * Lattice.zener.cnt.thicknessfactor          = 1.00;
> * Lattice.zener.cnt.startingangle            = 0;
> * Lattice.zener.cnt.thetaone                 = 000;
> * Lattice.zener.cnt.thetatwo                 = 030;
> * Lattice.zener.cnt.overlaycntsinlatticeplot = 1;
> * Lattice.zener.cnt.ROTATEiCNTs              = 1;
> * Lattice.zener.cnt.rotateallaboutsameangle  = 0;
> * Lattice.zener.cnt.icntrotang               = 5;

`Specify fibre cluster details (to do)`

> * Lattice.zener.cntc.want_CNTC      = 0;----_**See definition**_
> * Lattice.zener.cntc.nocntclusters  = 1;

`Specify energy min. procedure (to do)`

> * MC_Param.delE_calc.discrete       = 1;----_**See definition**_
> * MC_Param.delE_calc.continuous     = 0;

`Specify how many nearest neighbours to consider`

> * MC_Param.Num_Nearest_Neigh_Level.lattice_square     = 1;----_**See definition**_
> * MC_Param.Num_Nearest_Neigh_Level.lattice_triangular = 1;
> * MC_Param.Num_Nearest_Neigh_Level.lattice_hexagonal  = 1;

`Which MC step should I start form (keep 1)`

> * MC_Param.StartFrom_MCStep = 1;----_**See definition**_

`Total number of Monte-Carlo time steps (simulation step)`

> * MC_Param.Num_MC_Steps     = 2E3;----_**See definition**_

`Which algorithm to use?`

> * MC_Param.MCP__ALGORITHM   = 01;

`Other MC details`

> * MC_Param.dimensionality   = '2d';
> * MC_Param.WeightMatrixID   = 'symm_03';
> * MC_Param.constant_centre  = 2;
> * MC_Param.Consider_Energy  = 1;

> MC_Loop.DataOperation.txtwriteint   = 0.5E3;----_**See definition**_


***

# **Variable value definitions**
* DEF **Lattice.q**: _value: 2^n ( for all n in Z+), n=1 simulates ISING model, n > 1, simulates Potts model_
* DEF **Lattice.zener.slsp.want_slsp**: _1 if we need SLSP, else 0_
* DEF **Lattice.zener.slsp.Vol_Frac**: _Volume fraction of SLSP in percentage (defined by lattice volume)_
* DEF **Lattice.zener.slspc.want_slspc**: _1 if we need SLSPC, else 0_
* DEF **Lattice.zener.slspc.noslspclusters**: _enter number of clusters needed_
* DEF **Lattice.zener.slspc.islspcvf**: _Volume fraction of individual SLSPC in percentage (defined by cluster volume and not lattice volume)_
* DEF **Lattice.zener.cnt.want_cnt**: _1 if we need CNTs, else 0_
* DEF **Lattice.zener.cnt.noofcnt**: _enter number of CNT like fibres needed_
* DEF **Lattice.zener.cntc.want_CNTC**: _1 if we need CNT cluster, else 0_
* DEF **MC_Param.delE_calc.discrete**: _enter 1. This means energy min. procedure will be on discrete lattice sites using values on discrete neighbouring lattice sites. Continuous type is a TO DO_
* DEF **MC_Param.Num_Nearest_Neigh_Level.lattice_square**: _How many nearest neighbours to be considered. =1 is valid. >1 is invalid and is TO DO_
* DEF **MC_Param.StartFrom_MCStep**: _Which MC step should the simulaation start from. Only used when continuing from an already executed simulation_
* DEF **MC_Param.Num_MC_Steps**: _How many Monte-Carlo steps to consider_
* DEF **MC_Loop.DataOperation.txtwriteint**: _For how many MC time steps, should the data be written to disk?_
***
# **Variable illustrations**

***
* q = 2.. Want SLSP 1, others 0.. Vf of SLSP = 1.0 %..

***
# **KERNEL__LOOP_MC_2D____ALGORITHM_11**
## MC_Param.WeightMatrixID   = 'symm_01';
The following options have been made. Custom ones could be generated in "function WeightMatrix = get__weight_matrix(dimensionality, WeightMatrixID)"
1. symm_00, symm_01, symm_02, symm_03, symm_04, symm_05, symm_06, symm_07
2. asymm_00_a, asymm_00_b, asymm_01, asymm_02, asymm_03, asymm_04, asymm_05, asymm_06

The following show grain structures in the presence of particles (Vf = 1%) on a 100x100 square lattice excluding Boltzmann probability. "rng(1)" has been used in the beginning. Red colored markers are particles. 

![Welcome to PXO](https://github.com/SunilAnandatheertha/PXO/blob/main/Wiki_images/Kernel%20functions/ALG11_KF_Variants_01.jpg)

![Welcome to PXO](https://github.com/SunilAnandatheertha/PXO/blob/main/Wiki_images/Kernel%20functions/ALG11_KF_Variants_02.jpg)
***
