# Class 7: Machine Learning 1
Claire Egan

## Background

Today we will explore some unsupervised machine learning methods that
are popular in bioinformatics, including clustering and dimensionality
reduction methods.

## K-means clustering

The main function in “base R” for K-means clustering is called
`kmeans()`.

Before going too deep, let’s make up some data to cluster where we know
what the answer should be. For this, we can use the `rnorm()` function

``` r
rnorm(10)
```

     [1] -0.7004423 -0.8931100  1.4493181  0.2910631  0.4677452 -1.2866545
     [7]  0.6649419 -1.3112903  0.1306954  0.4477435

``` r
hist(rnorm(10000))
```

![](class7file_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -30

``` r
x <- c(rnorm(30,mean=3), rnorm(30, mean=-3))
x
```

     [1]  2.7119656  3.8886375  1.9864106  2.4840260  0.4092097  3.4646735
     [7]  3.9049350  3.2889650  1.5841931  2.9165164  4.8795926  2.9681213
    [13]  2.2553119  2.5769627  3.7521210  5.9417904  2.2664310  2.5268581
    [19]  3.1656838  2.9057702  2.2322647  5.2581328  3.2309338  1.0623865
    [25]  2.3113961  2.5455795  1.4350468  3.9485053  2.7152562  1.6682936
    [31] -2.2622158 -3.1700692 -2.1574252 -2.4564045 -1.2111759 -3.4114801
    [37] -3.4303472 -2.5649005 -2.0766962 -3.8277778 -2.3606149 -3.6216823
    [43] -2.0848679 -4.0302530 -4.6593435 -2.9203127 -2.4882380 -3.2697291
    [49] -1.9486094 -4.0575196 -3.0572869 -3.3961452 -2.4290940 -3.9172765
    [55] -2.6084238 -5.3329754 -4.0598891 -2.2739589 -5.1460983 -2.8807691

``` r
z<-cbind(x=x, y=rev(x))
plot(z)
```

![](class7file_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
k<-kmeans(z, centers=2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -3.103719  2.876199
    2  2.876199 -3.103719

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 68.95803 68.95803
     (between_SS / total_SS =  88.6 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector”)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

``` r
k$centers
```

              x         y
    1 -3.103719  2.876199
    2  2.876199 -3.103719

> Q. Make a results figure showing our data colored by cluster
> membership. For bonus points, add the cluster centers in a different
> color.

``` r
plot(z, col=k$cluster)
points(k$centers, col="blue", pch=15, cex=1)
```

![](class7file_files/figure-commonmark/unnamed-chunk-7-1.png)

> Q. Run K-means again and cluster into 4 grps and show the results
> figure as above

``` r
k4<- kmeans(z, 4)
```

``` r
plot(z, col=k4$cluster)
points(k4$centers, col="blue", pch=15, cex=1)
```

![](class7file_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Run kmeans with different values of `centers` between 1 and 10

``` r
ans<- NULL
for(i in 1:10) {
  #cat(i, "\n")
  k10<-kmeans(z, centers=i)
  ans <- c(ans, k10$tot.withinss)
}
```

``` r
plot(ans, typ="o")
```

![](class7file_files/figure-commonmark/unnamed-chunk-11-1.png)

## Hierarchical Clustering

The main function for hierarchical clustering in base r is called
`hclust()`.

This function does not take our “raw” data for clustering, rather you
must provide it with a “distance matrix” computed from your data.

``` r
d <-dist(z)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

There is a specific plot method for hclust results

``` r
plot(hc)
abline(h=8, col="red")
```

![](class7file_files/figure-commonmark/unnamed-chunk-13-1.png)

We can cut our tree at a given height to yield groupings
(i.e. clusters). In R we do this with the `cutree()` function.

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree` with `k=2` instead of a given `h=` height
value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can make a results figure of our data `z` colored by our Hierarchical
clustering results:

``` r
plot(z, col=grps)
```

![](class7file_files/figure-commonmark/unnamed-chunk-16-1.png)

## Principal component analysis (PCA)

Here we play with some fun data on the eating habits of folks from the
UK.

\##Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names=1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

A plot that is somewhat useful is a pairs plot

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class7file_files/figure-commonmark/unnamed-chunk-18-1.png)

For a heatmap we can use the **pheatmap** package

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](class7file_files/figure-commonmark/unnamed-chunk-19-1.png)

## PCA to the rescue!

The main function in “base R” for PCA is called `prcomp()`

For this function, we will want to take the transpose of our data, so we
analyze the foods

``` r
pca<-prcomp(t(x))
```

We can see how well our PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure:

``` r
ggplot(pca$x)+
  aes(PC1, PC2)+
  geom_point(col=c("orange", "red", "blue", "darkgreen"))
```

![](class7file_files/figure-commonmark/unnamed-chunk-23-1.png)

Finally, lets plot the variable “loadings” i.e. plot how the original
variables contribute to the PC1

``` r
ggplot(pca$rotation)+
  aes(PC1, rownames(pca$rotation))+
geom_col()
```

![](class7file_files/figure-commonmark/unnamed-chunk-24-1.png)
