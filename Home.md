# Welcome to the Calloc_TreeRingNPP wiki!

This wiki is designed to explain how to use the code that Ross and Christy wrote originally for Valles Calderra and extended other sites and document the workflow going from the iPlant datastore to a finished project.

You will need the following packages:
* library(dplR) "Dendrochronology Program Library in R" http://cran.r-project.org/web/packages/dplR/dplR.pdf 

* library(lattice) - graphics - http://cran.r-project.org/web/packages/lattice/index.html
* library(reshape) - data handling - melt and cast - http://cran.r-project.org/web/packages/reshape/
* library(car) - Fox Book functions - http://cran.r-project.org/web/packages/car/index.html
* library(mgcv) - generalised additive mixed effects models - http://cran.r-project.org/web/packages/mgcv/index.html
* library(nlme) - Gaussian linear and nonlinear mixed-effects models - http://cran.r-project.org/web/packages/nlme/index.html
* library(lmeSplines) - splines splines spines - http://cran.r-project.org/web/packages/lmeSplines/index.html
* library(splines) - **Package ‘splines’ was removed from the CRAN repository. Formerly available versions can be obtained from the archive.** Do not remove that package from the script. It is the basis for all of the gap filling to come. You can still pull the package out of the archive here: 
http://cran.r-project.org/src/contrib/Archive/splines/
* library(MASS) - bag of stats functions -Venables and Ripley - http://cran.r-project.org/web/packages/MASS/index.html
* library(MuMIn) - information criteria & Model selection -http://cran.r-project.org/web/packages/MuMIn/index.html
* library(ggplot2) - Wickham's Graphics Grammar - http://cran.r-project.org/web/packages/ggplot2/index.html
* library(grid) **Package ‘grid’ was removed from the CRAN repository. Formerly available versions can be obtained from the archive.**

In addition to the code from github - you will need the following folder structure: 
* /allometries
* /allometry
* /figures 
* /processed_data
* /raw input files
* /RWL

**'_allometries_'** should contain?

**'_allometry_'** 

Files:
/allometry/R/AllomAve.R
/allometry/R/query.allom.data.R
/allometry/R/allom.BayesFit.R
/allometry/R/read.allom.data.R
-scripts from the [PECAN](https://github.com/PecanProject/pecan) allometry module

/allometry/data/Table3_GTR-NE-319.v2_RossAdendum4.csv
-file containing the allometry database with additions from Ross
**'_figures_'** should contain?

**'_processed_data_'** should contain?
* nothing when you begin but it will be populated with output files as you work through the scripts

**'_raw input files_'** should contain four files:
* Core_data_DOE_summer_2014
* DOE_plus_valles
* raw_input_files_README

* **NOTE WE SHOULD PROBABLY HAVE A SCRIPT THAT WRITES THESE FORMATS OR APPENDS NEW FILES TO OLD FILES**
* **NOTE THE FILE NAMES MIGHT NEED TO BE RECONSIDERED FOR CLARITY**
* **NOTE recommend that 'raw input files' folder name should not contain spaces**

**'_RWL_'** should contain:
* RWL_all_trees