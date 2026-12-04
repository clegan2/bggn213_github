# Class 12 Lab
Claire Egan

\##Background

``` r
library(DESeq2)
```

\##Data Import

``` r
counts <- read.csv("airway_scaledcounts.csv", row.names=1)
metadata <-  read.csv("airway_metadata.csv")
```

``` r
head(counts)
```

                    SRR1039508 SRR1039509 SRR1039512 SRR1039513 SRR1039516
    ENSG00000000003        723        486        904        445       1170
    ENSG00000000005          0          0          0          0          0
    ENSG00000000419        467        523        616        371        582
    ENSG00000000457        347        258        364        237        318
    ENSG00000000460         96         81         73         66        118
    ENSG00000000938          0          0          1          0          2
                    SRR1039517 SRR1039520 SRR1039521
    ENSG00000000003       1097        806        604
    ENSG00000000005          0          0          0
    ENSG00000000419        781        417        509
    ENSG00000000457        447        330        324
    ENSG00000000460         94        102         74
    ENSG00000000938          0          0          0

> Q. 1 How many genes are in this dataset?

``` r
dim(counts)
```

    [1] 38694     8

There are 38,694 total genes in this dataset. \>Q. 2 How many total cell
lines (experiments) and of those how many controls?

``` r
nrow(metadata)
```

    [1] 8

``` r
table(metadata$dex)
```

    control treated 
          4       4 

``` r
View(metadata)
```

Eight total experiments, four of which are controls

\##Analysis

Lets extract out just the control samples and then just the treated into
separate data.frame files

``` r
control.inds<- metadata$dex == "control"
control.counts<-counts[,control.inds]
```

``` r
dim(control.counts)
```

    [1] 38694     4

``` r
 treated.inds <- metadata$dex == "treated"
treated.counts <- counts [, treated.inds]
```

``` r
dim(treated.counts)
```

    [1] 38694     4

``` r
control.mean <- rowMeans( control.counts )
head(control.mean)
```

    ENSG00000000003 ENSG00000000005 ENSG00000000419 ENSG00000000457 ENSG00000000460 
             900.75            0.00          520.50          339.75           97.25 
    ENSG00000000938 
               0.75 

``` r
#library(dplyr)
#control <- metadata %>% filter(dex=="control")
#control.counts <- counts %>% select(control$id) 
#control.mean <- rowSums(control.counts)/4
#head(control.mean)
```

> Q3. How would you make the above code in either approach more robust?
> Is there a function that could help here?

Instead of dividing by 4, I could determine the control mean using the
rowMeans function. This way, if there are more than four controls, the
code would still calculate the mean correctly, instead of just dividing
by 4.

> Q4. Follow the same procedure for the treated samples (i.e. calculate
> the mean per gene across drug treated samples and assign to a labeled
> vector called treated.mean)

``` r
treated.mean <- rowMeans( treated.counts )
head(treated.mean)
```

    ENSG00000000003 ENSG00000000005 ENSG00000000419 ENSG00000000457 ENSG00000000460 
             658.00            0.00          546.00          316.50           78.75 
    ENSG00000000938 
               0.00 

``` r
meancounts <-data.frame(control.mean, treated.mean)

head(meancounts)
```

                    control.mean treated.mean
    ENSG00000000003       900.75       658.00
    ENSG00000000005         0.00         0.00
    ENSG00000000419       520.50       546.00
    ENSG00000000457       339.75       316.50
    ENSG00000000460        97.25        78.75
    ENSG00000000938         0.75         0.00

> Q. 5

``` r
plot(meancounts[,1],meancounts[,2], xlab="Control", ylab="Treated")
```

![](Class-12_files/figure-commonmark/unnamed-chunk-14-1.png)

Or do the plot with ggplot

``` r
library(ggplot2)
ggplot(meancounts) +
  aes(control.mean, treated.mean) +
  geom_point(alpha=0.2)
```

![](Class-12_files/figure-commonmark/unnamed-chunk-15-1.png)

> Q6. Try plotting both axes on a log scale. What is the argument to
> plot() that allows you to do this?

``` r
plot(meancounts, log="xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](Class-12_files/figure-commonmark/unnamed-chunk-16-1.png)

``` r
library(ggplot2)
ggplot(meancounts) +
  aes(control.mean, treated.mean) +
  geom_point(alpha=0.2)+
  scale_x_log10()+
  scale_y_log10()
```

    Warning in scale_x_log10(): log-10 transformation introduced infinite values.

    Warning in scale_y_log10(): log-10 transformation introduced infinite values.

![](Class-12_files/figure-commonmark/unnamed-chunk-17-1.png)

We often use the concept of “fold change” this is just the log fraction
of treated/control

``` r
log2(80/20)
```

    [1] 2

``` r
meancounts$log2fc <- log2(meancounts$treated.mean/meancounts$control.mean)
head(meancounts)
```

                    control.mean treated.mean      log2fc
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000005         0.00         0.00         NaN
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000938         0.75         0.00        -Inf

The off Nan and -Inf values in here are all due to the zero count genes
that we need to remove before doing any real analysis - as we can’t say
anything about them anyway (we have no data form them!)

``` r
to.keep <- rowSums(meancounts[,1:2])>10
mycounts <- meancounts[to.keep, ]
```

> Q7. What is the purpose of the arr.ind argument in the which()
> function call above? Why would we then take the first column of the
> output and need to call the unique() function?

The arr.ind=TRUE argument will clause which() to return both the row and
column indices (i.e. positions) where there are TRUE values. In this
case this will tell us which genes (rows) and samples (columns) have
zero counts. Calling unique() will ensure we don’t count any row twice
if it has zero entries in both samples.

> Q. How many genes do we have left after this filter?

``` r
nrow(mycounts)
```

    [1] 16490

16,490 genes remain

> Q8. How many genes are up regulated with a log2fc \>= +2

``` r
up.ind <- mycounts$log2fc >= 2
count(up.ind)
```

    [1] 127

127 genes are upregulated

> Q9. Using the down.ind vector above can you determine how many down
> regulated genes we have at the greater than 2 fc level?

``` r
down.ind <- mycounts$log2fc <= (-2)
count(down.ind)
```

    [1] 142

142 genes are downregulated.

> Q10. Do you trust these results? Why or why not?

No, because no statistical significance is attached to these results, so
there is no way to know if these differences are meaningful.

\##DESeq

Lets put some stats behind our numbers

\`\`\`{r. message=FALSE} library(DESeq2)

    For DESeq, we need to supply 3 things in a very specific data structure
    - countData (our counts)
    - colData ( our metadata)
    - design (the setup of our our experiments)


    ::: {.cell}

    ```{.r .cell-code}
    dds <- DESeqDataSetFromMatrix(countData = counts,
                                  colData = metadata,
                                  design = ~dex)

<div class="cell-output cell-output-stderr">

    converting counts to integer mode

</div>

<div class="cell-output cell-output-stderr">

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

</div>

:::

``` r
dds<- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

``` r
res<- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195     -0.3507030  0.168246 -2.084470 0.0371175
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160      0.2061078  0.101059  2.039475 0.0414026
    ENSG00000000457 322.664844      0.0245269  0.145145  0.168982 0.8658106
    ENSG00000000460  87.682625     -0.1471420  0.257007 -0.572521 0.5669691
    ENSG00000000938   0.319167     -1.7322890  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163035
    ENSG00000000005        NA
    ENSG00000000419  0.176032
    ENSG00000000457  0.961694
    ENSG00000000460  0.815849
    ENSG00000000938        NA

\##Save our results

``` r
write.csv(res, file="my_results_lab12.csv")
```

\##Summary results figure

A common summary figure combines log2 fold changes with adjusted
P-values and is called a Volcano plot:

``` r
ggplot(res) + 
  aes(log2FoldChange, -log(padj))+
  geom_point() +
  geom_vline(xintercept=c(+2,-2), col="red")+
  geom_hline(yintercept=-log(0.05), col="red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class-12_files/figure-commonmark/unnamed-chunk-28-1.png)

Lets add some pretty color.

``` r
my_cols <- rep("grey", nrow(res))

my_cols[res$log2FoldChange>=2] <-"violet"
my_cols[res$log2FoldChange<=-2]<-"lightgreen"
my_cols[res$padj >0.05] <- "grey"


ggplot(res) + 
  aes(log2FoldChange, -log(padj))+
  geom_point(colour = my_cols) +
  geom_vline(xintercept=c(+2,-2), col="red")+
  geom_hline(yintercept=-log(0.05), col="red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class-12_files/figure-commonmark/unnamed-chunk-29-1.png)

## Adding annotation data

``` r
library(AnnotationDbi)
library(org.Hs.eg.db)
```

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

``` r
res$symbol <- mapIds(org.Hs.eg.db,
       keys=rownames(res), # current ids
       keytype= "ENSEMBL", #current id format
       column="SYMBOL") # the new format I want to map
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$genename <-  mapIds(org.Hs.eg.db,
       keys=rownames(res), # current ids
       keytype= "ENSEMBL", #current id format
       column="GENENAME") # the new format I want to map#"Genename"
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$entrez <- mapIds(org.Hs.eg.db,
       keys=rownames(res), # current ids
       keytype= "ENSEMBL", #current id format
       column="ENTREZID") # the new format I want to map#Entrezid
```

    'select()' returned 1:many mapping between keys and columns

``` r
write.csv(res, file="my_results_annotated.csv")
```

> Q11. Run the mapIds() function two more times to add the Entrez ID and
> UniProt accession and GENENAME as new columns called
> res$entrez, res$uniprot and res\$genename.
