## Using `bam` to speed up DSM fitting

For data sets with many segments (>10000, say), model fitting can take a very very long time. One way to speed up computation is to parallelise the fitting of the DSM. In `dsm` this is taken care of by using the [`bam`](http://www.inside-r.org/packages/cran/mgcv/docs/bam) routine from `mgcv`.

This page proceeds to first give some situations in which this approach will be useful (and some when it's not), then gives code for how to use `bam`, finally some technical details on how the routine works.

### Features and limitations

Parallelising computation using `bam` is useful in some situations but not in others. Here are some "plus" points to consider:

 * *parallelisation* -- most modern computers have two or more cores, R usually only uses one of them. Using more than one core can improve performance massively. (in one example a model with ~40k segments took 10 minutes to fit when previously it took 4.5 hours)
 * *reduced memory footprint* -- the technique used to speed up the computation reduces the memory usage, making models that might not ordinarily fit into memory feasible to compute
 * *fit large models* -- a (representative) subset of the data can be used to find starting values for the rest of the data

There are, of course, some disadvantages of this approach:

 * *only works with "information rich" models* -- if you have a lot of zeros in your model, then this approach might not work
 * *no estimation of negative binomial parameters* -- only fixed $\theta$ models can be estimated.
 * *no extra shrinkage* -- not possible to use the `select=TRUE` option
 * *no GAMMs* -- no models based on GAMMs (structured random effects, correlation structures)

### Example code

### Technical details