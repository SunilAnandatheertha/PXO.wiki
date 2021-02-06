# How to use this page

***
# Conditions of test case executions

***
# Test cases for the Ising model

***
# Test case parameters for the original Pott's model

* `Lattice.type.square     = 1`
* `Lattice.type.triangular = 0`
* `Lattice.type.hexagonal  = 0`
* `Lattice.size.i          = 100;`
* `Lattice.size.j          = 100;`
* `Lattice.size.i_incr     = 1.0;`
* `Lattice.size.j_incr     = 1.0;`
* `Lattice.size.Pert_Fac   = 0;`
* `Lattice.q               = 2^5;`
* `Lattice.zener.slsp.want_slsp = 0;`
* `Lattice.zener.slsp.Vol_Frac  = 1.00;`
* `Lattice.zener.slspc.want_slspc            = 0;`
* `Lattice.zener.slspc.typeofcluster         = {'circular'   , 1,`
                                              `'oval'       , 0,`
                                              `'rectangluar', 0,`
                                              `'randomized'};`
* `Lattice.zener.slspc.noslspclusters        = 1;`
* `Lattice.zener.slspc.clusterdistr          = {'circular'   , 0,`
                                              `'oval'       , 0,`
                                              `'rectangluar', 0,`
                                              `'triangular' , 0,`
                                              `'hexagfonal' , 0,`
                                              `'randomized' , 1};`
* `Lattice.zener.slspc.islspcvf              = 01.00;`
* `Lattice.zener.slspc.radiusfactorforcircle = 0.3000;`
* `Lattice.zener.slspc.cif                   = 0.975;`

-------------------------------------

* `Lattice.zener.cnt.want_cnt                 = 0;`
* `Lattice.zener.cnt.noofcnt                  = 0032`
* `Lattice.zener.cnt.NpCNT                    = 0050;`
* `Lattice.zener.cnt.genradiusfactor          = 1.00;`
* `Lattice.zener.cnt.cntinsidefactor          = 0.95;`
* `Lattice.zener.cnt.thicknessfactor          = 1.00;`
* `Lattice.zener.cnt.startingangle            = 0;`
* `Lattice.zener.cnt.thetaone                 = 000;`
* `Lattice.zener.cnt.thetatwo                 = 030;`
* `Lattice.zener.cnt.overlaycntsinlatticeplot = 1;`
* `Lattice.zener.cnt.ROTATEiCNTs              = 1;`
* `Lattice.zener.cnt.rotateallaboutsameangle  = 0;`
* `Lattice.zener.cnt.icntrotang               = 5;`

-------------------------------------

* `Lattice.zener.cntc.want_CNTC      = 0;`
* `Lattice.zener.cntc.nocntclusters  = 1;`

-------------------------------------

* `MC_Param.delE_calc.discrete       = 1;`
* `MC_Param.delE_calc.continuous     = 0;`

-------------------------------------

* `MC_Param.Num_Nearest_Neigh_Level.lattice_square     = 1;`
* `MC_Param.Num_Nearest_Neigh_Level.lattice_triangular = 1;`
* `MC_Param.Num_Nearest_Neigh_Level.lattice_hexagonal  = 1;`

-------------------------------------

* `MC_Param.StartFrom_MCStep = 1;`
* `MC_Param.Num_MC_Steps     = 1E3;`

-------------------------------------

* `MC_Param.MCP__ALGORITHM   = 05;`
* `MC_Param.dimensionality   = '2d';`
* `MC_Param.WeightMatrixID   = 'symm_03';`
* `MC_Param.constant_centre  = 2;`
* `MC_Param.Consider_Energy  = 1;`
***
# KERNEL FUNCTION PARAMETERS

sign				xconst				yconst				power		
1	1	1		1	1	1		1	1	1		-1	-1	-1
1	1	1		1	1	1		1	1	1		-1	-1	-1
1	1	1		1	1	1		1	1	1		-1	-1	-1
														
xpower				ypower				MultipleOfNorm						
1	1	1		1	1	1		1	1	1				
1	1	1		1	1	1		1	1	1				
1	1	1		1	1	1		1	1	1				
