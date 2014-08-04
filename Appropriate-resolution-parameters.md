SFINCS output should only be believed if the results are converged with respect to the numerical resolution parameters Ntheta, Nzeta, Nxi, and Nx, i.e. if the physics output of the code does not change significantly when any of these parameters are increased. The values of Ntheta, Nzeta, Nxi, and Nx required for convergence depend strongly on the magnetic geometry and collisionality, with modest dependence also on the radial electric field. It is **strongly recommended** that you test for convergence with respect to Ntheta, Nzeta, Nxi, and Nx whenever beginning SFINCS calculations for a new scenario. Here are some suggested values of the resolution parameters for various situations.

### General suggestions

The time and memory requirements of the code increase significantly when Ntheta, Nzeta, Nxi, or Nx are increased. Therefore, you probably want to only scan one of these four parameters at a time (rather than increasing two or more of them simultaneously) when testing for convergence.  Automatic convergence scans of this type are implemented in both the matlab and fortran versions of SFINCS.

For nuPrime >= 1, the parameters required for convergence do not depend much on collisionality.  For nuPrime < 1, the values of Ntheta, Nzeta, and Nxi required for convergence increase dramatically as nuPrime decreases.  The Nx required for convergence does not depend much on collisionality, though typically the required value increases slightly with collisionality when nuPrime > 1.

The resolution parameters do not need to vary much with the radial electric field as long as E_* is less than ~ 0.3, but Nx will need to increase when E_* > 0.3.

Nx required for convergence typically increases with the number of species.

The solver tolerance required for convergence may be different depending on the collisionality, magnetic geometry, numerical resolution parameters, etc.

### W7-X geometry, keeping all B harmonics (geometryScheme=11, min_Bmn_to_load=0)

The following resolution parameters were found to be reasonable for a single ion species with E_r = 0, and used for figure 5 of the paper.

nuPrime | Ntheta | Nzeta | Nxi | Nx
--- | --- | --- | --- | ---
0.001| 29 | 83 | 180 | 5
0.01 | 11 | 64 | 100 | 5
0.1 | 11 | 37 | 37 | 5
0.3 | 11 | 29 | 30 | 5
1 | 13 | 31 | 24 | 6
10 | 13 | 35 | 12 | 7
100 | 11 | 37 | 13 | 8

For figure 3 in the Physics of Plasmas paper on SFINCS, (Landreman et al, Phys. Plasmas 21, 042503 (2014)), corresponding to a pure plasma with n = 6.6*10^19 / m^3 and T_i = T_e = 1 keV, the calculations used Ntheta = 19, Nzeta = 59, Nxi = 60, NL = 4, Nx = 5, and solverTolerance = 1e-7.

More recently, we have carried out convergence studies for a lower-collisionality W7-X scenario with core electron temperature 6.3 keV and density 10^20 / m^3. For this scenario, higher Nzeta and Nxi was required due to the lower collisionality. Suitable parameters were Ntheta = 19, Nzeta = 125, Nxi = 140, NL = 4, Nx = 5, NxPotentialsPerVth = 40, xMax = 5, and solverTolerance = 1e-7. Each run at these parameters on Edison at NERSC used 6 nodes, each with 64 GB memory, using 6 processors per node for a total of 36 processors. Each run took about 7-9 minutes. The limiting factor for SFINCS is memory (because the code factorizes a huge matrix and the factors have a lot of nonzeros), not so much the number of processors, so on other systems I would expect you need 6 * 64 GB = 384 GB worth of nodes for this resolution. I highly recommend using a square number of processors (16, 36, 64, 144) due to a bug in superlu_dist when running for a non-square number of processors. To facilitate running with a square number of processors, and to keep the memory per processor from getting too small, I often run with fewer processors per node than the maximum available. For example in these runs I used 6 processors / node rather than the available 24 processors per node. (This means each processor could access 64 GB / 6 = 10.67 GB rather than 64 GB / 24 = 2.67 GB.)

### Simplified LHD geometry (geometryScheme=2)

The following resolution parameters were found to be reasonable for a single ion species with E_r = 0, and used for figure 4 of the paper.

nuPrime | Ntheta | Nzeta | Nxi | Nx
--- | --- | --- | --- | ---
0.001| 85 | 41 | 103 | 5
0.01 | 21 | 25 | 70 | 5
0.1 | 15 | 13 | 37 | 5
0.3 | 15 | 13 | 34 | 6
1 | 13 | 13 | 13 | 8
10 | 15 | 13 | 13 | 8
100 | 15 | 13 | 13 | 8

