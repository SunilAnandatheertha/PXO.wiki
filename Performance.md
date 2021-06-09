# Current performance
@09 06 2021: With reference to KERNEL__LOOP_MC_2D____ALGORITHM_01 as ALG1, KERNEL__LOOP_MC_2D____ALGORITHM_02 as ALG2 and KERNEL__LOOP_MC_2D____ALGORITHM_03 as ALG3, the following apply to performance aspects of PXO.

1. Computational time can be decided by choosing the right algorithm
2. In general, the cost will increase with the following changes
   * Increase in domain size
   * Consideration of transition probability
   * Increase in simulation time
   * Increase in complexity of the Kernel function
   * Decrease in number of particles
   * Frequency of command line output
3. For basic computations, use either Algorithm 01, 02 or 03
   * ALG 01 and ALG 02 does not consider simulation temperature
   * ALG 03 transition probability from simulation temperature input
   * ALG 01 is fast in a single MC step but, is slow along overall time domain. NOT ADVISED for large domains.
   * ALG 02 uses “closed state samples” at each lattice site and is slower than ALG 01 in a single MC step. But comparatively, it takes much lesser total simulation time to achieve similar grain structure. ADVISED for all domains small and large.

# “Current performance issues”:
@09 06 2021, the following performenace issues are opened. With reference to KERNEL__LOOP_MC_2D____ALGORITHM_01 as ALG1, KERNEL__LOOP_MC_2D____ALGORITHM_02 as ALG2 and KERNEL__LOOP_MC_2D____ALGORITHM_03 as ALG3, the following apply to performance aspects of PXO.

1. Generally, ALG01 (without T, with “open state samples”), ALG02 (without T, with “closed state samples”) and ALG03 (with T) are fast, but ALG02 is the fastest. But the speed drops with increasing lattice size.
2. Grain boundary identification identifies particles embedded inside the grain as grain boundary, which needs to be addressed.
3. Figures of grain structures are retained across all temporal domains consuming memory. This is being worked on to remove.