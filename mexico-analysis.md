

# Overview of new features in dsm

## Preamble

This is a `knitr` document. The source for it contains everything you need to reproduce the analysis given here (aside from the data). The most recent version of this document can always be found at [github.com/dill/mexico-data](http://github.com/dill/mexico-data) (along with the data).

The data set consists of observations of dolphins off the coast of Mexico. The analysis is based on a dataset which is shipped with Distance 6.0. For convenience the data are bundled in an `R` friendly format, although all of the code necessary for creating the data from the Distance project files is available at the above URL.

The intention here is to highlight the features of the `dsm` package, rather than perform a full analysis of the data. For that reason, some important steps (such as model checking) are not fully explored.

Before we start, the necessary `R` libraries must be loaded:



```r
library(ggplot2)
```

```
## Find out what's changed in ggplot2 with news(Version == "0.9.1", package =
## "ggplot2")
```

```r
library(vcd)
```

```
## Loading required package: MASS
```

```
## Loading required package: grid
```

```
## Loading required package: colorspace
```

```r
gg.opts <- opts(panel.grid.major = theme_blank(), panel.grid.minor = theme_blank(), 
    panel.background = theme_rect())
# maps
library(maps)
# make the results reproducable
set.seed(11123)
```




## Getting the data into `R`

### Survey area

The `R` package `maptools` can be used to load the survey region shape file.


```r
library(maptools)
```

```
## Loading required package: foreign
```

```
## Loading required package: sp
```

```
## Loading required package: lattice
```

```
## Checking rgeos availability: TRUE
```

```r
survey.area <- readShapeSpatial("data/Study_ar")
survey.area <- data.frame(survey.area@polygons[[1]]@Polygons[[1]]@coords)
names(survey.area) <- c("longitude", "latitude")
```




Note that we ignore the file type extension in the call to `readShapeSpatial` and then we discard most of the information in the returned object, since we just require the latitude and longitude of the points which bound the survey region.

### Observation and segment data

All of the data for this analysis has been nicely pre-formatted and can be found in `data/dolphins.RData`. Loading up that data, we can see that it contains four data frames, the first few lines of each are shown:


```r
load("data/dolphins.RData")
head(segdata)
```

```
##   latitude longitude Effort Transect.Label Sample.Label depth
## 1    29.94    -86.93   13.8       19960417   19960417-1 135.0
## 2    29.84    -86.83   14.0       19960417   19960417-2 147.7
## 3    29.75    -86.74   14.0       19960417   19960417-3 152.1
## 4    29.66    -86.65   13.9       19960417   19960417-4 163.8
## 5    29.56    -86.57   13.8       19960417   19960417-5 179.7
## 6    29.49    -86.49   13.8       19960417   19960417-6 188.5
```

```r
head(distdata)
```

```
##     object size distance Effort detected beaufort latitude longitude
## 45      45   21   3296.6   36.3        1        4    27.73    -86.00
## 61      61  150    929.2   17.8        1        4    26.00    -87.63
## 63      63  125   6051.0   21.0        1        2    26.01    -87.95
## 85      85   75   5499.7   21.8        1        1    27.50    -90.45
## 114    114   50   7259.0   13.4        1        3    27.41    -94.99
## 120    120   45   1454.8   20.9        1        5    26.02    -95.97
```

```r
head(obsdata)
```

```
##   object Sample.Label size distance Effort
## 1      1   19960417-1    0        0   13.8
## 2      2   19960417-2    0        0   14.0
## 3      3   19960417-3    0        0   14.0
## 4      4   19960417-4    0        0   13.9
## 5      5   19960417-5    0        0   13.8
## 6      6   19960417-6    0        0   13.8
```

```r
head(preddata)
```

```
##   latitude longitude depth
## 1    30.08    -87.58    35
## 2    30.08    -87.42    30
## 3    30.08    -87.25    27
## 4    30.08    -87.08    22
## 5    30.08    -86.92    46
## 6    29.92    -87.75    14
```



`distdata` holds the distance sampling data which will be used to fit the detection function. `segdata` holds the segment data: the transects have already been "chopped" into segments. `obsdata` holds the observations which have already been aggregated to the segments and `preddata` holds the prediction grid (which includes all the covariates that we need).

Figure \ref{areawithtransects} shows the survey area with the transect lines overlaid (using data from `segdata`).



```r
p <- qplot(data = survey.area, x = longitude, y = latitude, geom = "polygon", 
    fill = I("lightblue"), ylab = "Latitude", xlab = "Longitude", alpha = I(0.7))
p <- p + coord_equal()
p <- p + gg.opts

p <- p + geom_line(aes(longitude, latitude, group = Transect.Label), 
    data = segdata)

print(p)
```

![The survey area with transect lines overlayed](mexico-figs/areawithtransects.png) 



### Converting units

Before going any further we convert latitiude/longitude to meters. Having all of our measurements be in SI units removes the need for conversion later, making life much easier. For the survey area, we first convert to Northings and Eastings (kilometres from -88.31951 longitude, 27.01594 latitude: the centroid of the shape), then multiplying up by 1000 to get the result in metres. 


```r
lon0 <- -88.31951
lat0 <- 27.01594

# the dsm package has the function that we need
library(dsm)
```

```
## Warning: package 'mgcv' was built under R version 2.15.1
```

```r

sa.tmp <- latlong2km(survey.area$longitude, survey.area$latitude, 
    lon0 = lon0, lat0 = lat0)

survey.area <- data.frame(x = 1000 * sa.tmp$km.e, y = 1000 * sa.tmp$km.n)

rm(sa.tmp)
```



Note that we also now name the directions `x` and `y`, to avoid confusion.

In the `segdata` frame, the `Effort` is recorded in kilometres, so just needs to be multiplied up. The latitude and longitude also need to be converted to metres:


```r
segdata$Effort <- segdata$Effort * 1000

seg.tmp <- latlong2km(segdata$longitude, segdata$latitude, lon0 = lon0, 
    lat0 = lat0)

segdata <- cbind(segdata, x = 1000 * seg.tmp$km.e, y = 1000 * seg.tmp$km.n)
rm(seg.tmp)
```




For the `distdata` frame, only the latitude and longitude must be changed (these are only used for plotting, below):


```r
ds.tmp <- latlong2km(distdata$longitude, distdata$latitude, lon0 = lon0, 
    lat0 = lat0)

distdata <- cbind(distdata, x = 1000 * ds.tmp$km.e, y = 1000 * ds.tmp$km.n)
rm(ds.tmp)
```




For `obsdata`, only the effort must be converted:


```r
obsdata$Effort <- obsdata$Effort * 1000
```





Finally for `preddata`:


```r
pred.tmp <- latlong2km(preddata$longitude, preddata$latitude, lon0 = lon0, 
    lat0 = lat0)

preddata <- cbind(preddata, x = 1000 * pred.tmp$km.e, y = 1000 * 
    pred.tmp$km.n)
rm(pred.tmp)

# find the width and height of each cell for plotting and finding the
# offset
lr <- c(preddata$longitude - 1/6, preddata$longitude + 1/6)
tb <- c(preddata$latitude - 1/6, preddata$latitude + 1/6)

lr.tmp <- latlong2km(lr, rep(preddata$latitude, 2), lon0 = lon0, 
    lat0 = lat0)
tb.tmp <- latlong2km(rep(preddata$longitude, 2), tb, lon0 = lon0, 
    lat0 = lat0)

preddata$width <- 1000 * (lr.tmp$km.e[(length(preddata$latitude) + 
    1):length(lr.tmp$km.e)] - lr.tmp$km.e[1:length(preddata$latitude)])
preddata$height <- 1000 * (tb.tmp$km.n[(length(preddata$latitude) + 
    1):length(tb.tmp$km.n)] - tb.tmp$km.n[1:length(preddata$latitude)])

rm(lr, tb, lr.tmp, tb.tmp)
```




Note that as well as making calculations easier, we note that using latitude and longitude when performing spatial smoothing can be problematic when certain smoother bases are used. In particular when isotropic bases are used the non-isotropic nature of latitude and longitude is inconsistent (moving one degree in one direction is not the same as moving one degree in the other).

With these quantities converted, we can now proceed to look at the data.

## Exploratory data analysis

### Distance data

The top panels of Figure \ref{EDA-plots} show histograms of observed distances and group size and the bottom panels show the relationship between observed distance and observed group size, and the relationship between observed distance and Beaufort sea state. The plots show that there is some relationship between size and observed distance to be explored since as one would expect, smaller groups seem to be seen at smaller distances and larger groups further away. We can also see the effect of sea state on observed distances.



```r
# save graphics options
o <- par("mfrow")
par(mfrow = c(2, 2))

# histograms
hist(distdata$distance, main = "", xlab = "Distance (m)")
hist(distdata$size, main = "", xlab = "Group size")

# plots of distance vs. size
plot(distdata$distance, distdata$size, main = "", xlab = "Distance (m)", 
    ylab = "Group size", pch = 19, cex = 0.5, col = rgb(0.74, 0.74, 0.74, 0.7))

# lm fit
l.dat <- data.frame(distance = seq(0, 8000, len = 1000))
lo <- lm(size ~ distance, data = distdata)
lines(l.dat$distance, as.vector(predict(lo, l.dat)))

plot(distdata$distance, distdata$beaufort, main = "", xlab = "Distance (m)", 
    ylab = "Beaufort sea state", pch = 19, cex = 0.5, col = rgb(0.74, 0.74, 
        0.74, 0.7))
```

![Exploratory plot of the data. Top row, left to right: histograms of distance and group size; bottom row: plot of distance against group size and plot of distances against Beaufort sea state.](mexico-figs/EDA-plots.png) 

```r

# restore graphics options
par(o)
```

```
## NULL
```






### Spatial data

Looking separately at the at the spatial data without thinking about the distances, we can see the distribution of group size in space in Figure \ref{count-spatplot}. In the plot the size of the circles indicates the size of the group in the observation, we can see that there are rather large areas with no observations, which might cause our variance estimates to be rather large.



```r
p <- qplot(data = survey.area, x = x, y = y, geom = "polygon", ylab = "y", 
    xlab = "x", alpha = I(0.7), fill = I("lightblue"))
p <- p + gg.opts
p <- p + coord_equal()
p <- p + labs(size = "Group size")
p <- p + geom_line(aes(x, y, group = Transect.Label), data = segdata)
p <- p + geom_point(aes(x, y, size = size), data = distdata, colour = "red", 
    alpha = I(0.7))
print(p)
```

![The survey area. Point size is proportional to the group size for each observation.](mexico-figs/count-spatplot.png) 


We will use depth later as an explanatory covariate in our spatial model. The next plot shows the raw depth data.



```r
p <- ggplot(preddata)
p <- p + gg.opts
p <- p + coord_equal()
p <- p + labs(fill = "Depth", x = "x", y = "y")
p <- p + geom_tile(aes(x = x, y = y, fill = depth, width = width, 
    height = height))
print(p)
```

![Plot of depth values over the survey area](mexico-figs/unnamed-chunk-9.png) 


Combining the above two plots yields:


```r
p <- ggplot(preddata)
p <- p + gg.opts
p <- p + coord_equal()
p <- p + labs(fill = "Depth", x = "x", y = "y", size = "Group size")
p <- p + geom_tile(aes(x = x, y = y, fill = depth, width = width, 
    height = height))
p <- p + geom_line(aes(x, y, group = Transect.Label), data = segdata)
p <- p + geom_point(aes(x, y, size = size), data = distdata, colour = "red", 
    alpha = I(0.7))
print(p)
```

![Plot of depth values over the survey area with transects and observations overlaid.](mexico-figs/unnamed-chunk-10.png) 


This plot shows that we don't seem to have many observations in the very shallow aeas near the shore. This should make us skeptical of predictions in those areas.

## Estimating the detection function

Using the `ds` function in `Distance`, we can automatically select the number of adjustments that we need for the detection function.

First, loading the library:


```r
suppressPackageStartupMessages(library(Distance))
```




We can then fit a detection function with half-normal key and selecting cosine adjustments using AIC (the default behaviour), we also enforce a monotonically decreasing shape for the detection function:


```r
hn.model <- ds(distdata, max(distdata$distance), monotonicity = "strict")
```

```
## Loading required package: BB
```

```
## Loading required package: quadprog
```

```
## Loading required package: ucminf
```

```
## Loading required package: Rcgmin
```

```
## Attaching package: 'Rcgmin'
```

```
## The following object(s) are masked from 'package:optimx':
## 
## optansout
```

```
## Loading required package: Rvmmin
```

```
## Attaching package: 'Rvmmin'
```

```
## The following object(s) are masked from 'package:Rcgmin':
## 
## optansout
```

```
## The following object(s) are masked from 'package:optimx':
## 
## optansout
```

```
## Loading required package: minqa
```

```
## Loading required package: Rcpp
```

```
## Warning: optimx: No match to available methods
```

```
## Warning: Default method when bounds specified is L-BFGS-B to match optim()
```

```
## Warning: unknown names in control: optimx.method
```

```
## No survey area information supplied, only estimating detection function.
```

```r
summary(hn.model)
```

```
## 
## Summary for distance analysis 
## Number of observations :  47 
## Distance range         :  0  -  7847 
## 
## Model : Half-normal key function 
## 
## Strict monotonicity constraints were enforced.
## AIC   : 841.5 
## 
## Detection function parameters
## Scale Coefficients:  
##             estimate     se
## (Intercept)    8.627 0.2527
## 
##                     Estimate     SE     CV
## Average p             0.7488 0.0953 0.1273
## N in covered region  62.7692 9.2132 0.1468
```



Note that the line `N in covered region` refers to groups rather than individuals (and without accounting for any spatial effects).



```r
plot(hn.model)
```

![Plot of the fitted detection function when a half-normal key function was used.](mexico-figs/hn-detfct.png) 



## Spatial analysis

Before fitting a `dsm` model, the data must be segmented; this consists of chopping up the transects and attributing counts to each of the segments. Luckily these data have already been segmented, so we can use this data as-is. In general one can segment the transects using either GIS or `R`.

The functions used to fit a spatial model can all be found in the `R` package `dsm`, which we loaded above.

### A simple model

We begin with a very simple model. We assume that the counts (of groups) in each segment are quasi-Poisson distributed and that they are a smooth function of their spatial coordinates (note that the formula is exactly as one would specify to `gam` in `mgcv`). Note that we are modelling the spatial distribution of the groups rather than individuals.

Running the model:


```r
mod1 <- dsm.fit(hn.model$ddf, response = "group", formula = ~s(x, 
    y), obsdata = obsdata, segdata = segdata)
```

```
## Warning: matrix not positive definite
```

```r
summary(mod1)
```

```
## 
## Summary of density surface model
## Response :  group 
## Offset   :  eff.area 
## 
## Summary of detection function
## 
## Form:  Half-normal key function 
## Number of observations :  47 
## Distance range         :  0  -  7847 
## Detection function AIC :  841.5 
## 
##           Estimate     SE     CV
## Average p   0.7488 0.0953 0.1273
## 
## Strict monotonicity constraints were enforced.
## 
## Summary of GAM
## 
## Formula:  N ~ s(x, y) + offset(off.set) 
## 
## Number of segments                   : 394 
## Number of segments with observations : 47 ( 11.93 %)
## R-sq.(adj)                           : 0.162 
## Deviance explained                   : 40.8%
## GCV score                          : 0.40894
## 
```




Create the offset --  the logarithm of the area of each cell, multiplied by the probability of detection.


```r
off.set <- fitted(hn.model$ddf)[1] * preddata$width * preddata$height
```




We can then make the predictions over the grid we imported above.


```r
mod1.pred <- dsm.predict(mod1, preddata, off = off.set)
```



Figure \ref{mod1-preds} shows a map of the predicted abundance. Before plotting, we bind on the predicitons to the data used to create them:


```r
pp <- cbind(preddata, mod1.pred)
```



We can calculate abundance (of groups) over the survey area by simply summing these predictions:


```r
sum(mod1.pred)
```

```
## [1] 615.4
```







```r
p <- ggplot(pp) + gg.opts
p <- p + geom_tile(aes(x = x, y = y, fill = mod1.pred, width = width, 
    height = height))
p <- p + coord_equal()
p <- p + scale_fill_gradientn(colours = heat_hcl(1000), limits = c(0, 
    6))
p <- p + geom_path(aes(x = x, y = y), data = survey.area)
p <- p + labs(fill = "Groups")
print(p)
```

![Predicted density surface for `mod1`.](mexico-figs/mod1-preds.png) 

Quartiles for the predicted values were:


```r
quantile(pp$mod1.pred)
```

```
##        0%       25%       50%       75%      100% 
## 3.851e-05 3.148e-02 1.525e-01 6.423e-01 3.445e+00 
```




We can also look at diagnostic plots for the model.


```r
dsm.check(mod1)
```

```
## Warning: matrix not positive definite
```

```
## Warning: matrix not positive definite
```

```
## Warning: data length [31] is not a sub-multiple or multiple of the number
## of rows [30]
```

```
## as.geodata: 70 replicated data locations found. 
##  Consider using jitterDupCoords() for jittering replicated locations. 
## WARNING: there are data at coincident or very closed locations, some of the geoR's functions may not work.
##  Use function dup.coords() to locate duplicated coordinates.
##  Consider using jitterDupCoords() for jittering replicated locations 
```

```
## Warning: no non-missing arguments to max; returning -Inf
```

![Diagnostic plots for `mod1`.](mexico-figs/mod1-check.png) 


We can calculate uncertainty in our estimates of abundance using three different methods in `dsm`, the first two use a moving block bootstrap and the third using the method proposed in Williams et al (2011). 

Using a regular moving block bootstrap takes a rather long time, but can be achieved with the following:


```r
offset <- fitted(hn.model$ddf)[1] * pp$width * pp$height
block.size <- 4
mod1.movblk <- dsm.var.movblk(mod1, preddata, 1000, off.set = offset, 
    block.size = block.size, ds.uncertainty = FALSE)
```

```
##   |                                                                         |                                                                 |   0%
```

```
##   |                                                                         |                                                                 |   1%
```

```
##   |                                                                         |=                                                                |   1%
```

```
##   |                                                                         |=                                                                |   2%
```

```
##   |                                                                         |==                                                               |   2%
```

```
##   |                                                                         |==                                                               |   3%
```

```
##   |                                                                         |==                                                               |   4%
```

```
##   |                                                                         |===                                                              |   4%
```

```
##   |                                                                         |===                                                              |   5%
```

```
##   |                                                                         |====                                                             |   5%
```

```
##   |                                                                         |====                                                             |   6%
```

```
##   |                                                                         |====                                                             |   7%
```

```
##   |                                                                         |=====                                                            |   7%
```

```
##   |                                                                         |=====                                                            |   8%
```

```
##   |                                                                         |======                                                           |   8%  |                                                                         |======                                                           |   9%
```

```
##   |                                                                         |======                                                           |  10%
```

```
##   |                                                                         |=======                                                          |  10%
```

```
##   |                                                                         |=======                                                          |  11%
```

```
##   |                                                                         |=======                                                          |  12%
```

```
##   |                                                                         |========                                                         |  12%
```

```
##   |                                                                         |========                                                         |  13%
```

```
##   |                                                                         |=========                                                        |  13%
```

```
##   |                                                                         |=========                                                        |  14%
```

```
##   |                                                                         |=========                                                        |  15%
```

```
##   |                                                                         |==========                                                       |  15%
```

```
##   |                                                                         |==========                                                       |  16%
```

```
##   |                                                                         |===========                                                      |  16%
```

```
##   |                                                                         |===========                                                      |  17%
```

```
##   |                                                                         |===========                                                      |  18%
```

```
##   |                                                                         |============                                                     |  18%
```

```
##   |                                                                         |============                                                     |  19%
```

```
##   |                                                                         |=============                                                    |  19%
```

```
##   |                                                                         |=============                                                    |  20%
```

```
##   |                                                                         |=============                                                    |  21%
```

```
##   |                                                                         |==============                                                   |  21%
```

```
##   |                                                                         |==============                                                   |  22%
```

```
##   |                                                                         |===============                                                  |  22%
```

```
##   |                                                                         |===============                                                  |  23%
```

```
##   |                                                                         |===============                                                  |  24%
```

```
##   |                                                                         |================                                                 |  24%
```

```
##   |                                                                         |================                                                 |  25%
```

```
##   |                                                                         |=================                                                |  25%
```

```
##   |                                                                         |=================                                                |  26%
```

```
##   |                                                                         |=================                                                |  27%
```

```
##   |                                                                         |==================                                               |  27%
```

```
##   |                                                                         |==================                                               |  28%
```

```
##   |                                                                         |===================                                              |  28%
```

```
##   |                                                                         |===================                                              |  29%
```

```
##   |                                                                         |===================                                              |  30%
```

```
##   |                                                                         |====================                                             |  30%
```

```
##   |                                                                         |====================                                             |  31%
```

```
##   |                                                                         |====================                                             |  32%
```

```
##   |                                                                         |=====================                                            |  32%
```

```
##   |                                                                         |=====================                                            |  33%
```

```
##   |                                                                         |======================                                           |  33%
```

```
##   |                                                                         |======================                                           |  34%
```

```
##   |                                                                         |======================                                           |  35%  |                                                                         |=======================                                          |  35%
```

```
##   |                                                                         |=======================                                          |  36%
```

```
##   |                                                                         |========================                                         |  36%
```

```
##   |                                                                         |========================                                         |  37%
```

```
##   |                                                                         |========================                                         |  38%
```

```
##   |                                                                         |=========================                                        |  38%
```

```
##   |                                                                         |=========================                                        |  39%
```

```
##   |                                                                         |==========================                                       |  39%
```

```
##   |                                                                         |==========================                                       |  40%
```

```
##   |                                                                         |==========================                                       |  41%
```

```
##   |                                                                         |===========================                                      |  41%
```

```
##   |                                                                         |===========================                                      |  42%
```

```
##   |                                                                         |============================                                     |  42%
```

```
##   |                                                                         |============================                                     |  43%
```

```
##   |                                                                         |============================                                     |  44%
```

```
##   |                                                                         |=============================                                    |  44%
```

```
##   |                                                                         |=============================                                    |  45%
```

```
##   |                                                                         |==============================                                   |  45%
```

```
##   |                                                                         |==============================                                   |  46%
```

```
##   |                                                                         |==============================                                   |  47%
```

```
##   |                                                                         |===============================                                  |  47%
```

```
##   |                                                                         |===============================                                  |  48%
```

```
##   |                                                                         |================================                                 |  48%
```

```
##   |                                                                         |================================                                 |  49%
```

```
##   |                                                                         |================================                                 |  50%
```

```
##   |                                                                         |=================================                                |  50%
```

```
##   |                                                                         |=================================                                |  51%
```

```
##   |                                                                         |=================================                                |  52%
```

```
##   |                                                                         |==================================                               |  52%
```

```
##   |                                                                         |==================================                               |  53%
```

```
##   |                                                                         |===================================                              |  53%
```

```
##   |                                                                         |===================================                              |  54%
```

```
##   |                                                                         |===================================                              |  55%
```

```
##   |                                                                         |====================================                             |  55%
```

```
##   |                                                                         |====================================                             |  56%
```

```
##   |                                                                         |=====================================                            |  56%
```

```
##   |                                                                         |=====================================                            |  57%
```

```
##   |                                                                         |=====================================                            |  58%
```

```
##   |                                                                         |======================================                           |  58%
```

```
##   |                                                                         |======================================                           |  59%
```

```
##   |                                                                         |=======================================                          |  59%
```

```
##   |                                                                         |=======================================                          |  60%
```

```
##   |                                                                         |=======================================                          |  61%
```

```
##   |                                                                         |========================================                         |  61%
```

```
##   |                                                                         |========================================                         |  62%
```

```
##   |                                                                         |=========================================                        |  62%
```

```
##   |                                                                         |=========================================                        |  63%
```

```
##   |                                                                         |=========================================                        |  64%
```

```
##   |                                                                         |==========================================                       |  64%
```

```
##   |                                                                         |==========================================                       |  65%
```

```
##   |                                                                         |===========================================                      |  65%  |                                                                         |===========================================                      |  66%
```

```
##   |                                                                         |===========================================                      |  67%
```

```
##   |                                                                         |============================================                     |  67%
```

```
##   |                                                                         |============================================                     |  68%
```

```
##   |                                                                         |=============================================                    |  68%
```

```
##   |                                                                         |=============================================                    |  69%
```

```
##   |                                                                         |=============================================                    |  70%
```

```
##   |                                                                         |==============================================                   |  70%
```

```
##   |                                                                         |==============================================                   |  71%
```

```
##   |                                                                         |==============================================                   |  72%
```

```
##   |                                                                         |===============================================                  |  72%
```

```
##   |                                                                         |===============================================                  |  73%
```

```
##   |                                                                         |================================================                 |  73%
```

```
##   |                                                                         |================================================                 |  74%
```

```
##   |                                                                         |================================================                 |  75%
```

```
##   |                                                                         |=================================================                |  75%
```

```
##   |                                                                         |=================================================                |  76%
```

```
##   |                                                                         |==================================================               |  76%
```

```
##   |                                                                         |==================================================               |  77%
```

```
##   |                                                                         |==================================================               |  78%
```

```
##   |                                                                         |===================================================              |  78%
```

```
##   |                                                                         |===================================================              |  79%
```

```
##   |                                                                         |====================================================             |  79%
```

```
##   |                                                                         |====================================================             |  80%
```

```
##   |                                                                         |====================================================             |  81%
```

```
##   |                                                                         |=====================================================            |  81%
```

```
##   |                                                                         |=====================================================            |  82%
```

```
##   |                                                                         |======================================================           |  82%
```

```
##   |                                                                         |======================================================           |  83%
```

```
##   |                                                                         |======================================================           |  84%
```

```
##   |                                                                         |=======================================================          |  84%
```

```
##   |                                                                         |=======================================================          |  85%
```

```
##   |                                                                         |========================================================         |  85%
```

```
##   |                                                                         |========================================================         |  86%
```

```
##   |                                                                         |========================================================         |  87%
```

```
##   |                                                                         |=========================================================        |  87%
```

```
##   |                                                                         |=========================================================        |  88%
```

```
##   |                                                                         |==========================================================       |  88%
```

```
##   |                                                                         |==========================================================       |  89%
```

```
##   |                                                                         |==========================================================       |  90%
```

```
##   |                                                                         |===========================================================      |  90%
```

```
##   |                                                                         |===========================================================      |  91%
```

```
##   |                                                                         |===========================================================      |  92%
```

```
##   |                                                                         |============================================================     |  92%
```

```
##   |                                                                         |============================================================     |  93%
```

```
##   |                                                                         |=============================================================    |  93%
```

```
##   |                                                                         |=============================================================    |  94%
```

```
##   |                                                                         |=============================================================    |  95%
```

```
##   |                                                                         |==============================================================   |  95%
```

```
##   |                                                                         |==============================================================   |  96%
```

```
##   |                                                                         |===============================================================  |  96%
```

```
##   |                                                                         |===============================================================  |  97%
```

```
##   |                                                                         |===============================================================  |  98%
```

```
##   |                                                                         |================================================================ |  98%
```

```
##   |                                                                         |================================================================ |  99%
```

```
##   |                                                                         |=================================================================|  99%
```

```
##   |                                                                         |=================================================================| 100%
```



where the first argument specifies the number of bootstrap resamples, the `block.size` argument gives the size of the moving blocks and `cell.size` gives the effective area of the prediction cells. Variance estimates found using this method do not take into account uncertainty from the detection function (uncertainty in estimating the effective strip widths and hence the prediction grid areas), so to include this uncertainty the delta method must be used. Note that the delta method assumes that the two variances that it combines are independent, this assumption is clearly violated.


```r
summary(mod1.movblk)
```

```
## Summary of bootstrap uncertainty in a density surface model
## Detection function uncertainty incorporated using the delta method.
## 
## Replicates        : 1000 
## Outliers          : 75 
## Infinites         : 0 
## NAs               : 0 
## NaNs              : 0 
## Usable replicates : 925 (92.5%)
## 
## Percentile bootstrap confidence interval and median:
## (Spatial model component only.)
##     5% Median    95% 
##  235.8  398.4  692.6 
## 
## 
## Point estimate           : 615.4 
## Standard error           : 158.3 
## Coefficient of variation : 0.2572 
## 
```



It is possible that there may be large outliers in the bootstrap results (as well as results which are infinite or `NA`), these are removed before calculating the variance.

To include uncertainty in the detection function we can set the `ds.uncertainty` argument to `TRUE`. This generates new distance data (using the fitted detection function) in each bootstrap re-sample and then re-fits the detection function. Re-running the bootstrap with the detection function uncertainty included can be achieved using the following code:


```r
mod1.movblk.dsu <- dsm.var.movblk(mod1, preddata, 1000, off.set = offset, 
    block.size = block.size, ds.uncertainty = TRUE)
```

```
##   |                                                                         |                                                                 |   0%
```

```
##   |                                                                         |                                                                 |   1%
```

```
##   |                                                                         |=                                                                |   1%
```

```
##   |                                                                         |=                                                                |   2%
```

```
##   |                                                                         |==                                                               |   2%
```

```
##   |                                                                         |==                                                               |   3%
```

```
##   |                                                                         |==                                                               |   4%
```

```
##   |                                                                         |===                                                              |   4%
```

```
##   |                                                                         |===                                                              |   5%
```

```
##   |                                                                         |====                                                             |   5%
```

```
##   |                                                                         |====                                                             |   6%
```

```
##   |                                                                         |====                                                             |   7%
```

```
##   |                                                                         |=====                                                            |   7%
```

```
##   |                                                                         |=====                                                            |   8%
```

```
##   |                                                                         |======                                                           |   8%
```

```
##   |                                                                         |======                                                           |   9%
```

```
##   |                                                                         |======                                                           |  10%
```

```
##   |                                                                         |=======                                                          |  10%
```

```
##   |                                                                         |=======                                                          |  11%
```

```
##   |                                                                         |=======                                                          |  12%
```

```
##   |                                                                         |========                                                         |  12%
```

```
##   |                                                                         |========                                                         |  13%
```

```
##   |                                                                         |=========                                                        |  13%
```

```
##   |                                                                         |=========                                                        |  14%
```

```
##   |                                                                         |=========                                                        |  15%
```

```
##   |                                                                         |==========                                                       |  15%
```

```
##   |                                                                         |==========                                                       |  16%
```

```
##   |                                                                         |===========                                                      |  16%
```

```
##   |                                                                         |===========                                                      |  17%
```

```
##   |                                                                         |===========                                                      |  18%
```

```
##   |                                                                         |============                                                     |  18%
```

```
##   |                                                                         |============                                                     |  19%
```

```
##   |                                                                         |=============                                                    |  19%
```

```
##   |                                                                         |=============                                                    |  20%
```

```
##   |                                                                         |=============                                                    |  21%
```

```
##   |                                                                         |==============                                                   |  21%
```

```
##   |                                                                         |==============                                                   |  22%
```

```
##   |                                                                         |===============                                                  |  22%
```

```
##   |                                                                         |===============                                                  |  23%
```

```
##   |                                                                         |===============                                                  |  24%
```

```
##   |                                                                         |================                                                 |  24%
```

```
##   |                                                                         |================                                                 |  25%
```

```
##   |                                                                         |=================                                                |  25%
```

```
##   |                                                                         |=================                                                |  26%
```

```
##   |                                                                         |=================                                                |  27%
```

```
##   |                                                                         |==================                                               |  27%
```

```
##   |                                                                         |==================                                               |  28%
```

```
##   |                                                                         |===================                                              |  28%
```

```
##   |                                                                         |===================                                              |  29%
```

```
##   |                                                                         |===================                                              |  30%
```

```
##   |                                                                         |====================                                             |  30%
```

```
##   |                                                                         |====================                                             |  31%
```

```
##   |                                                                         |====================                                             |  32%
```

```
##   |                                                                         |=====================                                            |  32%
```

```
##   |                                                                         |=====================                                            |  33%
```

```
##   |                                                                         |======================                                           |  33%
```

```
##   |                                                                         |======================                                           |  34%
```

```
##   |                                                                         |======================                                           |  35%
```

```
##   |                                                                         |=======================                                          |  35%
```

```
##   |                                                                         |=======================                                          |  36%
```

```
##   |                                                                         |========================                                         |  36%
```

```
##   |                                                                         |========================                                         |  37%
```

```
##   |                                                                         |========================                                         |  38%
```

```
##   |                                                                         |=========================                                        |  38%
```

```
##   |                                                                         |=========================                                        |  39%
```

```
##   |                                                                         |==========================                                       |  39%
```

```
##   |                                                                         |==========================                                       |  40%
```

```
##   |                                                                         |==========================                                       |  41%
```

```
##   |                                                                         |===========================                                      |  41%
```

```
##   |                                                                         |===========================                                      |  42%
```

```
##   |                                                                         |============================                                     |  42%
```

```
##   |                                                                         |============================                                     |  43%
```

```
##   |                                                                         |============================                                     |  44%
```

```
##   |                                                                         |=============================                                    |  44%
```

```
##   |                                                                         |=============================                                    |  45%
```

```
##   |                                                                         |==============================                                   |  45%
```

```
##   |                                                                         |==============================                                   |  46%
```

```
##   |                                                                         |==============================                                   |  47%
```

```
##   |                                                                         |===============================                                  |  47%
```

```
##   |                                                                         |===============================                                  |  48%
```

```
##   |                                                                         |================================                                 |  48%
```

```
##   |                                                                         |================================                                 |  49%
```

```
##   |                                                                         |================================                                 |  50%
```

```
##   |                                                                         |=================================                                |  50%
```

```
##   |                                                                         |=================================                                |  51%
```

```
##   |                                                                         |=================================                                |  52%
```

```
##   |                                                                         |==================================                               |  52%
```

```
##   |                                                                         |==================================                               |  53%
```

```
##   |                                                                         |===================================                              |  53%
```

```
##   |                                                                         |===================================                              |  54%
```

```
##   |                                                                         |===================================                              |  55%
```

```
##   |                                                                         |====================================                             |  55%
```

```
##   |                                                                         |====================================                             |  56%
```

```
##   |                                                                         |=====================================                            |  56%
```

```
##   |                                                                         |=====================================                            |  57%
```

```
##   |                                                                         |=====================================                            |  58%
```

```
##   |                                                                         |======================================                           |  58%
```

```
##   |                                                                         |======================================                           |  59%
```

```
##   |                                                                         |=======================================                          |  59%
```

```
##   |                                                                         |=======================================                          |  60%
```

```
##   |                                                                         |=======================================                          |  61%
```

```
##   |                                                                         |========================================                         |  61%
```

```
##   |                                                                         |========================================                         |  62%
```

```
##   |                                                                         |=========================================                        |  62%
```

```
##   |                                                                         |=========================================                        |  63%
```

```
##   |                                                                         |=========================================                        |  64%
```

```
##   |                                                                         |==========================================                       |  64%
```

```
##   |                                                                         |==========================================                       |  65%
```

```
##   |                                                                         |===========================================                      |  65%
```

```
##   |                                                                         |===========================================                      |  66%
```

```
##   |                                                                         |===========================================                      |  67%
```

```
##   |                                                                         |============================================                     |  67%
```

```
##   |                                                                         |============================================                     |  68%
```

```
##   |                                                                         |=============================================                    |  68%
```

```
##   |                                                                         |=============================================                    |  69%
```

```
##   |                                                                         |=============================================                    |  70%
```

```
##   |                                                                         |==============================================                   |  70%
```

```
##   |                                                                         |==============================================                   |  71%
```

```
##   |                                                                         |==============================================                   |  72%
```

```
##   |                                                                         |===============================================                  |  72%
```

```
##   |                                                                         |===============================================                  |  73%
```

```
##   |                                                                         |================================================                 |  73%
```

```
##   |                                                                         |================================================                 |  74%
```

```
##   |                                                                         |================================================                 |  75%
```

```
##   |                                                                         |=================================================                |  75%
```

```
##   |                                                                         |=================================================                |  76%
```

```
##   |                                                                         |==================================================               |  76%
```

```
##   |                                                                         |==================================================               |  77%
```

```
##   |                                                                         |==================================================               |  78%
```

```
##   |                                                                         |===================================================              |  78%
```

```
##   |                                                                         |===================================================              |  79%
```

```
##   |                                                                         |====================================================             |  79%
```

```
##   |                                                                         |====================================================             |  80%
```

```
##   |                                                                         |====================================================             |  81%
```

```
##   |                                                                         |=====================================================            |  81%
```

```
##   |                                                                         |=====================================================            |  82%
```

```
##   |                                                                         |======================================================           |  82%
```

```
##   |                                                                         |======================================================           |  83%
```

```
##   |                                                                         |======================================================           |  84%
```

```
##   |                                                                         |=======================================================          |  84%
```

```
##   |                                                                         |=======================================================          |  85%
```

```
##   |                                                                         |========================================================         |  85%
```

```
##   |                                                                         |========================================================         |  86%
```

```
##   |                                                                         |========================================================         |  87%
```

```
##   |                                                                         |=========================================================        |  87%
```

```
##   |                                                                         |=========================================================        |  88%
```

```
##   |                                                                         |==========================================================       |  88%
```

```
##   |                                                                         |==========================================================       |  89%
```

```
##   |                                                                         |==========================================================       |  90%
```

```
##   |                                                                         |===========================================================      |  90%
```

```
##   |                                                                         |===========================================================      |  91%
```

```
##   |                                                                         |===========================================================      |  92%
```

```
##   |                                                                         |============================================================     |  92%
```

```
##   |                                                                         |============================================================     |  93%
```

```
##   |                                                                         |=============================================================    |  93%
```

```
##   |                                                                         |=============================================================    |  94%
```

```
##   |                                                                         |=============================================================    |  95%
```

```
##   |                                                                         |==============================================================   |  95%
```

```
##   |                                                                         |==============================================================   |  96%
```

```
##   |                                                                         |===============================================================  |  96%
```

```
##   |                                                                         |===============================================================  |  97%
```

```
##   |                                                                         |===============================================================  |  98%
```

```
##   |                                                                         |================================================================ |  98%
```

```
##   |                                                                         |================================================================ |  99%
```

```
##   |                                                                         |=================================================================|  99%
```

```
##   |                                                                         |=================================================================| 100%
```



To calculate the variances for the second method, we don't need to invoke the delta method, since the detection function uncertainty is included. Again, the summary method gives us the information we are interested in:


```r
summary(mod1.movblk.dsu)
```

```
## Summary of bootstrap uncertainty in a density surface model
## Detection function uncertainty incorporated into boostrap.
## 
## Replicates        : 1000 
## Outliers          : 149 
## Infinites         : 0 
## NAs               : 0 
## NaNs              : 0 
## Usable replicates : 851 (85.1%)
## 
## Percentile bootstrap confidence interval and median:
##        5%    Median       95% 
##  0.005347  0.745213 69.456558 
## 
## 
## Point estimate           : 615.4 
## Standard error           : 22.27 
## Coefficient of variation : 0.0362 
## 
```




We can also plot a map of the coefficient of variation to help visualise the uncertainty as it varies around the area:


```r
plot(mod1.movblk, limits = c(0, 15))
```

![plot of chunk unnamed-chunk-23](mexico-figs/unnamed-chunk-231.png) 

```r
plot(mod1.movblk.dsu, limits = c(0, 15))
```

![plot of chunk unnamed-chunk-23](mexico-figs/unnamed-chunk-232.png) 

The `limits` argument allows us to put both plots on the same scale.

Alternatively, we can use the approach of Williams et al (2011), which accounts for uncertainty in the effective strip width by including its derivative in as a random effect in the model. This method is henceforth known as "variance propogation".

In order to use the method we must first re-format the data so that each row in the prediction grid and offset is an element of a list.


```r
preddata.varprop <- list()
offset.varprop <- list()
for (i in 1:nrow(preddata)) {
    preddata.varprop[[i]] <- preddata[i, ]
    offset.varprop[[i]] <- offset[i]
}
mod1.varprop <- dsm.var.prop(mod1, pred.data = preddata.varprop, 
    off.set = offset.varprop)
```

```
## Warning: matrix not positive definite
```



We can now inspect this object in the same way as with the boostrap estimates:


```r
summary(mod1.varprop)
```

```
## Warning: matrix not positive definite
```

```
## Summary of uncertainty in a density surface model calculated
##  by variance propagation.
## 
## Quantiles of differences between fitted model and variance model
##      Min.   1st Qu.    Median      Mean   3rd Qu.      Max. 
## -4.04e-14 -2.66e-15 -6.40e-16 -2.58e-15 -5.00e-17  9.66e-15 
## 
## 
## Point estimate           : 615.4 
## Standard error           : 77.72 
## Coefficient of variation : 0.1263 
## 
```



We can also make a plot of the CVs, as above:


```r
plot(mod1.varprop, limits = c(0, 15))
```

![plot of chunk unnamed-chunk-26](mexico-figs/unnamed-chunk-26.png) 


Comparing the three methods, we can see that...





### Adding another covariate to the spatial model

The data set also contains a `depth` covariate (which we plotted above). We can include in the model very simply:


```r
mod2 <- dsm.fit(hn.model$ddf, response = "group", formula = ~s(x, 
    y) + s(depth), obsdata = obsdata, segdata = segdata)
```

```
## Warning: matrix not positive definite
```

```
## Warning: matrix not positive definite
```

```r
summary(mod2)
```

```
## 
## Summary of density surface model
## Response :  group 
## Offset   :  eff.area 
## 
## Summary of detection function
## 
## Form:  Half-normal key function 
## Number of observations :  47 
## Distance range         :  0  -  7847 
## Detection function AIC :  841.5 
## 
##           Estimate     SE     CV
## Average p   0.7488 0.0953 0.1273
## 
## Strict monotonicity constraints were enforced.
## 
## Summary of GAM
## 
## Formula:  N ~ s(x, y) + s(depth) + offset(off.set) 
## 
## Number of segments                   : 394 
## Number of segments with observations : 47 ( 11.93 %)
## R-sq.(adj)                           : 0.187 
## Deviance explained                   : 44.6%
## GCV score                          : 0.39605
## 
```



Again we can plot this:


```r
mod2.pred <- dsm.predict(mod2, preddata, off = off.set)
pp <- cbind(preddata, mod2.pred)
p <- ggplot(pp) + gg.opts
p <- p + labs(fill = "Groups")
p <- p + geom_tile(aes(x = x, y = y, fill = mod2.pred, width = width, 
    height = height))
p <- p + coord_equal()
p <- p + scale_fill_gradientn(colours = heat_hcl(20), limits = c(0, 
    6))
p <- p + geom_path(aes(x = x, y = y), data = survey.area)
print(p)
```

![Predicted density surface for `mod2`.](mexico-figs/mod2-preds.png) 


We can also look at the relationship between depth and group abundance:


```r
plot(mod2$result, select = 2)
```

![plot of chunk mod2-depth](mexico-figs/mod2-depth.png) 

Omitting the argument `select` gives plots of all the smooth terms, one at a time.

### A more complicated model

***Tweedie***

Up until this point, the response has been assumed to be quasi-Poisson. Response distributions other than the Tweedie can be used, for example the Tweedie distribution. If the Tweedie is used, then the `p` parameter must be specified. Mark Bravington (via personal communication) suggests the use of `p=1.2` for marine mammal work. The choice of `p` is only sensitive to the first decimal place, so a quick search can be performed by simply comparing the AIC of the resulting fits.


```r
mod3 <- dsm.fit(hn.model$ddf, response = "group", formula = ~s(x, 
    y), obsdata = obsdata, segdata = segdata, model.defn = list(fn = "gam", 
    family = "Tweedie", family.pars = list(p = 1.2)))
```

```
## Warning: matrix not positive definite
```

```r
summary(mod3)
```

```
## 
## Summary of density surface model
## Response :  group 
## Offset   :  eff.area 
## 
## Summary of detection function
## 
## Form:  Half-normal key function 
## Number of observations :  47 
## Distance range         :  0  -  7847 
## Detection function AIC :  841.5 
## 
##           Estimate     SE     CV
## Average p   0.7488 0.0953 0.1273
## 
## Strict monotonicity constraints were enforced.
## 
## Summary of GAM
## 
## Formula:  N ~ s(x, y) + offset(off.set) 
## 
## Number of segments                   : 394 
## Number of segments with observations : 47 ( 11.93 %)
## R-sq.(adj)                           : 0.125 
## Deviance explained                   :   44%
## GCV score                          : 0.5877
## 
```



Note that we have to full specify the `model.defn` list here, since the default values won't be passed through otherwise.


***Soap film smoothing***

In order to use a soap film smoother for the spatial part of the model we must create a set of knots for the smoother to use. This is easily done using the `makesoapgrid()` function in `dsm`:


```r
soap.knots <- make_soap_grid(survey.area, c(11, 6))
```



where the second argument specifies the size of the grid that will be used to create the knots (knots in the grid outside of `survey.area` are removed).

As we saw in the exploratory analysis, some of the transect lines are outside of the survey area. These will cause the soap film smoother to fail, so we remove them:


```r
onoff <- inSide(x = segdata$x, y = segdata$y, bnd = survey.area)
segdata <- segdata[onoff, ]
```




We can run a model with both the `depth` covariate along with a spatial smooth utilising the soap film smoother:


```r
mod4 <- dsm.fit(hn.model$ddf, response = "group", formula = ~s(x, 
    y, bs = "so", k = 10, xt = list(bnd = list(survey.area))) + s(depth), obsdata = obsdata, 
    segdata = segdata, model.defn = list(fn = "gam", family = "quasipoisson", 
        knots = soap.knots))
```

```
## Warning: matrix not positive definite
```

```
## Warning: matrix not positive definite
```

```r
summary(mod4)
```

```
## 
## Summary of density surface model
## Response :  group 
## Offset   :  eff.area 
## 
## Summary of detection function
## 
## Form:  Half-normal key function 
## Number of observations :  47 
## Distance range         :  0  -  7847 
## Detection function AIC :  841.5 
## 
##           Estimate     SE     CV
## Average p   0.7488 0.0953 0.1273
## 
## Strict monotonicity constraints were enforced.
## 
## Summary of GAM
## 
## Formula:  N ~ s(x, y, bs = "so", k = 10, xt = list(bnd = list(survey.area))) + s(depth) + offset(off.set) 
## 
## Number of segments                   : 394 
## Number of segments with observations : 47 ( 11.93 %)
## R-sq.(adj)                           :  0.13 
## Deviance explained                   : 32.2%
## GCV score                          : 0.44235
## 
```




Comparing predictions from the model that included depth, we can see that the soap film has prevented some of the extreme values (especially in the lower right corner of the survey area).



```r
mod4.pred <- dsm.predict(mod4, preddata, off = off.set)
pp <- cbind(preddata, mod4.pred)

p <- ggplot(pp) + gg.opts
p <- p + geom_tile(aes(x = x, y = y, fill = mod4.pred, width = width, 
    height = height))
p <- p + coord_equal()
p <- p + scale_fill_gradientn(colours = heat_hcl(20), limit = c(0, 
    6))
p <- p + geom_path(aes(x = x, y = y), data = survey.area)
p <- p + labs(fill = "Groups")
print(p)
```

![Predicted density surface for `mod4`.](mexico-figs/mod4-pred.png) 


## Adding covariates to the detection function

It is common to include covariates in the detection function (so-called Multiple Covariate Distance Sampling or MCDS). In this dataset there is one covariate which is collected for each individual, that is the Beaufort sea state. We can fit hazard-rate and half-normal detection functions with the sea state included as a factor covariate as follows:


```r
hr.beau.model <- ds(distdata, max(distdata$distance), formula = ~as.factor(beaufort), 
    key = "hr", adjustment = NULL)
```

```
## No survey area information supplied, only estimating detection function.
```

```r
summary(hr.beau.model)
```

```
## 
## Summary for distance analysis 
## Number of observations :  47 
## Distance range         :  0  -  7847 
## 
## Model : Hazard-rate key function 
## AIC   : 843.7 
## 
## Detection function parameters
## Scale Coefficients:  
##                      estimate     se
## (Intercept)           7.66298  1.078
## as.factor(beaufort)2  2.29681 18.874
## as.factor(beaufort)3  0.28647  1.020
## as.factor(beaufort)4  0.07159  1.224
## as.factor(beaufort)5 -0.36392  1.539
## 
## Shape parameters:  
##             estimate     se
## (Intercept)   0.2999 0.5183
## 
##                     Estimate      SE     CV
## Average p             0.5422  0.1752 0.3231
## N in covered region  86.6846 29.4247 0.3394
```

```r
hn.beau.model <- ds(distdata, max(distdata$distance), formula = ~as.factor(beaufort), 
    key = "hn", adjustment = NULL)
```

```
## First partial hessian is singular; using second-partial hessian
## No survey area information supplied, only estimating detection function.
```

```r
summary(hn.beau.model)
```

```
## 
## Summary for distance analysis 
## Number of observations :  47 
## Distance range         :  0  -  7847 
## 
## Model : Half-normal key function 
## AIC   : 845.2 
## 
## Detection function parameters
## Scale Coefficients:  
##                      estimate        se
## (Intercept)           8.19355    0.3145
## as.factor(beaufort)2 11.62796 4105.6059
## as.factor(beaufort)3  0.41674    0.5460
## as.factor(beaufort)4 -0.06494    0.4692
## as.factor(beaufort)5  0.38350    0.9272
## 
##                     Estimate       SE     CV
## Average p             0.6869  0.08647 0.1259
## N in covered region  68.4208 10.42545 0.1524
```



Note that we opt to not use adjustments with the covariate model since we cannot ensure that the detection function will remain monotonic if both covariates and adjustment terms are used.

The above output shows that there were some problems with fitting the half-normal (the Hessian was singular, possibly indicating that there were convergence issues). For that reason (and for variety) we use the hazard rate model.

We fit the model as above, simply changing the response to `"group.est"`:


```r
mod5 <- dsm.fit(hr.beau.model$ddf, response = "group.est", formula = ~s(x, 
    y), obsdata = obsdata, segdata = segdata)
summary(mod5)
```

```
## 
## Summary of density surface model
## Response :  group.est 
## Offset   :  area 
## 
## Summary of detection function
## 
## Form:  Hazard-rate key function 
## Number of observations :  47 
## Distance range         :  0  -  7847 
## Detection function AIC :  843.7 
## 
##           Estimate     SE     CV
## Average p   0.5422 0.1752 0.3231
## 
## Summary of GAM
## 
## Formula:  N ~ s(x, y) + offset(off.set) 
## 
## Number of segments                   : 47 
## Number of segments with observations : 47 ( 100 %)
## R-sq.(adj)                           : 0.143 
## Deviance explained                   : 37.7%
## GCV score                          : 0.84193
## 
```



Note that in this case the response is `group.est` since we are estimating the number of groups using the Horvitz-Thompson estimator.

Note that for models where there are covariates at the individual level we cannot calculate the variance via the variance propagation method of Williams et al (2010), but rather must resort to the moving block bootstrap. Other than this, all of the above models can be fitted.

A plot of predicitons from the covariate model:


```r
mod5.pred <- dsm.predict(mod5, preddata, off = off.set)
pp <- cbind(preddata, mod5.pred)

p <- ggplot(pp) + gg.opts
p <- p + geom_tile(aes(x = x, y = y, fill = mod5.pred, width = width, 
    height = height))
p <- p + coord_equal()
p <- p + scale_fill_gradientn(colours = heat_hcl(20), limit = c(0, 
    6))
p <- p + geom_path(aes(x = x, y = y), data = survey.area)
p <- p + labs(fill = "Groups")
print(p)
```

![Predicted density surface for `mod5`.](mexico-figs/mod5-pred.png) 


## Conclusions

This document has hopefully shown that the `dsm` package is a versatile and relatively easy-to-use package for the analysis of spatial distance sampling data.


## References and notes
 * `maptools` relies on GDAL, instructions for how to get this to work on Mac OS can be found at [here](http://lostingeospace.blogspot.com/2011/08/rgeos-on-macos-x.html).
 * `Distance` is available at [http://github.com/dill/Distance](http://github.com/dill/Distance) as well as on CRAN.
 * `dsm` is available (along with some documentation and hints) at [http://github.com/dill/dsm](http://github.com/dill/dsm).
