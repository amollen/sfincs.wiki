The numerical resolution parameters Ntheta, Nzeta, Nxi, and Nx depend strongly on the magnetic geometry and collisionality, with modest dependence also on the radial electric field. It is strongly recommended that you test for convergence with respect to Ntheta, Nzeta, Nxi, and Nx whenever beginning SFINCS calculations for a new scenario. Here are some suggested values of the resolution parameters for various situations.

### General suggestions

For nuPrime >= 1, the parameters required for convergence do not depend much on collisionality.  For nuPrime < 1, the values of Ntheta, Nzeta, and Nxi required for convergence increase dramatically as nuPrime decreases.  The Nx required for convergence does not depend much on collisionality, though typically the required value increases slightly with collisionality when nuPrime > 1.

The resolution parameters do not need to vary much with the radial electric field as long as E_* is less than ~ 0.3, but Nx will need to increase when E_* > 0.3.

Nx required for convergence typically increases with the number of species.

The solver tolerance required for convergence may be different depending on the collisionality, etc.

### W7-X geometry, keeping all B harmonics (geometryScheme=11, min_Bmn_to_load=0)

The following resolution parameters were found to be reasonable for a single ion species with E_r = 0, and used for figure 5 of the paper.

nuPrime | Ntheta | Nzeta | Nxi | Nx
--- | --- | --- | --- | ---
0.01 | 11 | 64 | 68 | 5
0.1 | 11 | 37 | 37 | 5
0.3 | 11 | 29 | 30 | 5
1 | 13 | 31 | 24 | 6
10 | 13 | 35 | 12 | 7
100 | 11 | 37 | 13 | 8


### Simplified LHD geometry (geometryScheme=2)

The following resolution parameters were found to be reasonable for a single ion species with E_r = 0, and used for figure 4 of the paper.

nuPrime | Ntheta | Nzeta | Nxi | Nx
--- | --- | --- | --- | ---
0.01 | 21 | 25 | 70 | 5
0.1 | 15 | 13 | 37 | 5
0.3 | 15 | 13 | 34 | 6
1 | 13 | 13 | 13 | 8
10 | 15 | 13 | 13 | 8
100 | 15 | 13 | 13 | 8

