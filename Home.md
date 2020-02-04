# Welcome to the ``dsm`` wiki!

``dsm`` is a package to model the spatial distribution of animals using data collected from a distance sampling (amongst others) survey. DSM stands for *density surface model*, though we often use such models to calculate *abundance* the name has stuck.

`dsm` is an R package and is designed to be used with [`mrds`](http://www.github.com/DistanceDevelopment/mrds) or [`Distance`](http://www.github.com/DistanceDevelopment/Distance). 

## Getting started

 * Paper: [Spatial models for distance sampling data: recent developments and future directions](http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12105/abstract) (open access!)
 * [Example analyses](http://examples.distancesampling.org)
 * For how to get your data into the correct format to use with `dsm`, see `?"dsm-data"`
 * Problems? For advice about DSM analyses and survey methodology try [the distance sampling e-mail list](https://groups.google.com/forum/#!forum/distance-sampling). If you think you've found a bug in `dsm`, [you can report it on github](https://github.com/DistanceDevelopment/dsm/issues).
 * [(in)frequently asked questions](wiki/iFAQ) -- record of answers to questions I have received via e-mail that may be of more general interest.


## Known issues/problems

 * [`## Warning: matrix not positive definite` messages](wiki/WarningMatrixNotPositiveDefinite)
 * [`Error in if (x0[i] == 0) 1 else x0[i] : missing value where TRUE/FALSE needed` message](wiki/varianceNAbug) when using `dsm.var.prop` or `dsm.var.gam`


## Getting the latest version of `dsm`

CRAN only allows packages to be updated infrequently (due to them having to be checked by hand). I often make fixes more frequently (and then often forget to update the CRAN package).

To ensure you have the latest version of `dsm`, install [devtools](https://github.com/hadley/devtools):

```
install.packages("devtools")
```

then install `dsm` from github:

```
library(devtools)
install_github("dsm","DistanceDevelopment")
```

Then you have a shiny new version of `dsm` on your computer.
 
