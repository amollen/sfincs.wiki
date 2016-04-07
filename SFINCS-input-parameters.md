### [The general namelist](#general-namelist)
* [RHSMode](#rhsmode)
* [outputFileName](#outputfilename)
* [saveMatlabOutput](#savematlaboutput)
* [MatlabOutputFilename](#matlaboutputfilename)
* [saveMatricesAndVectorsInBinary](#savematricesandvectorsinbinary)
* [binaryOutputFilename](#binaryoutputfilename)
* [solveSystem](#solvesystem)

### [The geometryParameters namelist](#geometryparameters-namelist)
* [geometryScheme](#geometryscheme)
* [inputRadialCoordinate](#inputradialcoordinate)
* [inputRadialCoordinateForGradients](#inputradialcoordinateforgradients)
* [psiHat_wish](#psihat_wish)






#### General namelist ####

The default values are usually best for the parameters in this namelist.

***

###### RHSMode ######
_Type_: integer

_Default_: 1

_When it matters_: Always

_Meaning_: Option related to the number of right-hand sides (i.e. inhomogeneous drive terms) for
which the kinetic equation is solved.

`RHSMode = 1`: Solve for a single right-hand side.

  


`RHSMode = 2`: Solve for 3 right-hand sides to get the 3×3 transport matrix. Presently implemented
only for 1 species.
 


`RHSMode = 3`: Solve for the 2×2 monoenergetic transport coefficients. When this option is chosen,
Nx is set to 1 and only 1 species is used.

***

###### outputFileName ######
_Type_: string

_Default_: “sfincsOutput.h5”

_When it matters_: Always

_Meaning_: Name which will be used for the HDF5 output file. If this parameter is changed from the
default value, sfincsScan will not work.

***

###### saveMatlabOutput ######

***

###### MatlabOutputFilename ######

***

###### saveMatricesAndVectorsInBinary ######

***

###### binaryOutputFilename ######

***

###### solveSystem ######

***


#### geometryParameters namelist ####

***

###### geometryScheme ######

***

###### inputRadialCoordinate ######

***

###### inputRadialCoordinateForGradients ######

***

###### psiHat_wish ######

***

