This page details all the parameters which can be specified in the input.namelist file for version 3 of SFINCS. For older versions, see the example input.namelist files.

## sfincsScan parameters
These parameters, appearing after "!ss", are read by the sfincsScan family of python scripts and not by the core fortran code of SFINCS.  The location of these parameters within the input.namelist file is unimportant.
All of these parameters are ignored when you run sfincs directly (rather than via sfincsScan).

<table>

<tr>
<td><b>Parameter</b></td>
<td><b>Type</b></td>
<td><b>Meaning</b></td>
<td><b>When does it matter</b></td>
</tr>

<tr>
<td>scanType</td>
<td>int</td>
<td>
Which kind of parameter scan to perform.<br>
1:  Convergence scan. (Scan the parameters in the resolutionParameters namelist.)<br>
2:  Scan of E_r.<br>
3:  Scan any one input parameter that takes a numeric value.<br>
4:  Scan radius, taking the density and temperature profiles (and their gradients) from the 'profiles' file.<br>
21: Read in a list of requested runs from a file runspec.dat. See utils/sfincsScan_21 for an example file.<br>
</td>
<td>Always</td>
</tr>

</table>

## "general" namelist

<table>

<tr>
<td><b>Parameter</b></td>
<td><b>Type</b></td>
<td><b>Default</b></td>
<td width=600><b>Meaning</b></td>
<td><b>When does it matter</b></td>
</tr>

<tr>
<td>RHSMode</td>
<td>int</td>
<td>1</td>
<td>
Option related to the number of right-hand sides (i.e. inhomogeneous drive terms) for which the kinetic equation is solved.<br>
1: Solve for a single right-hand side. (Usually this is what you want.)<br>
2: Solve for 3 right-hand sides to get the 3x3 transport matrix. Presently implemented only for 1 species.<br>
3: Solve for the 2x2 monoenergetic transport coefficients. When this option is chosen, Nx is set to 1 and only 1 species is used.</td>
<td>Always</td>
</tr>

<tr>
<td>outputFilename</td>
<td>string</td>
<td>sfincsOutput.h5</td>
<td>
Name of the HDF5 output file. Beware: changing this parameter from the default will cause sfincsPlot and sfincsScanPlot to fail.
<td>Always</td>
</tr>

<tr>
<td>saveMatlabOutput</td>
<td>logical</td>
<td>false</td>
<td>
If this switch is set to true, a Matlab m-file is created which
stores the matrix, right-hand side, and solution vector.  If an iterative solver is used,
the preconditioner matrix is also saved.
PETSc usually generates an error message if the size of the linear system is more then 1400 x 1400,
so usually this setting should be false.
<td>Always</td>
</tr>

<tr>
<td>MatlabOutputFilename</td>
<td>string</td>
<td>"sfincsMatrices"</td>
<td>
Prefix to use for matlab output files.
<td>Only if saveMatlabOutput=.true.</td>
</tr>

<tr>
<td>saveMatricesAndVectorsInBinary</td>
<td>logical</td>
<td>false</td>
<td>
If this switch is set to true, the matrix, right-hand-side, and solution of the
linear system will be saved in PETSc's binary format.  
If tryIterativeSolver == .true., the preconditioner matrix will also be saved.
<td>Always</td>
</tr>

<tr>
<td>binaryOutputFilename</td>
<td>string</td>
<td>"sfincsMatrices"</td>
<td>
Prefix to use for PETSc-format binary output files of the system matrix, right-hand side, and solution vector.
<td>Only if saveMatricesAndVectorsInBinary=.true.</td>
</tr>

</table>