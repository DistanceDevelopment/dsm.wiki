## Using `bam` to speed up DSM fitting

For data sets with many segment (>10000, say) model fitting can take a very very long time. One way to speed up computation is to parallelise the fitting of the spatial model. In `dsm` this is taken care of by using the [`bam`](http://www.inside-r.org/packages/cran/mgcv/docs/bam) routine from `mgcv`.

This page proceeds to first give some situations in which this approach will be useful (and some when it's not), then gives code for how to use `bam`, finally some technical details on how the routine works.

### Features and limitations

### Example code

### Technical details