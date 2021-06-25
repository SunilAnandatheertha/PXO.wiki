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

* q = 2.. Want SLSP 1, others 0.. Vf of SLSP = 1.0 %..
