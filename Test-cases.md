# **Getting started**

Open Matlab. Unzip the repo folder and set its path as PWD in MATLAB. Open the following files:
* STEP 1: Download repo and unzip. Set MATLAB Present Working Directory to folder _mcodes_ in the _unzipped folder name_
* STEP 2: Open the following files
* STEP 2a: gss2d.m (_to open below files, just go to function file ref in gss2d and hit CTRL+D or manually open_)
* STEP 2b: gss2d.m-->Build___INPUT_PARAMS___Struct.m
* STEP 3: If MTEX 5.03 is not installed:
* STEP 3a: get MTEX 5.03 from https://mtex-toolbox.github.io/download and install using `startup_mtex` command
* STEP 4: In the interest of making results reproducible, use `rng(1)` at the beginning of gss2d.m
* STEP 5: Run commands in the order in the TEST_CASE\test-case-01.pdf
***
# Test cases
The following test cases are available. (Click on the test case to view its details)
1. [Test Case 01](https://github.com/SunilAnandatheertha/PXO/wiki/Test-case---01): **Introduction**: This is a very detailed test case. Intention is to highlight the base capabilities of PXO along with extended capabilities. Other test cases are given consisely and accordingly, but, it follows that they too can be elaborated to the same extent as in the present Test Case 01. **Details**: 50x50 lattice with uniform grid, 32 state Potts model, 2000 Monte Carlo iterations, SLSP only, SLSP Volume fraction is 0.01, data write interval = 500 Monte Carlo steps,  Solver algorithm used: 01
2. Test Case 02
***
# **Start here for test cases**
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

***