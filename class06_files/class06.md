# Class 06: R functions
Claire Egan 200477692

- [A First Function](#a-first-function)
- [A DNA sequence generator](#a-dna-sequence-generator)
  - [Optional format switch](#optional-format-switch)

\##Background

All functions in R have at least 3 things:

- a *name* (we pick this andn use it to call the function)
- input *arguements* (one or more comma separated inputs)
- the *body* (the lines of R code that do the work of the function)

## A First Function

Let’s write a function to add some numbers:

``` r
add <- function(x, y=0) {
  x + y
}
```

We can test it out

``` r
add(1, 100)
```

    [1] 101

``` r
add(c(1, 2, 10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user doesn’t supply
one (like our `y` input above).

What if I wanted to run our `add()` function on three inputs?

``` r
add <- function(x, y=0, z=0) {
  x + y + z
  
}
```

``` r
add (1, 100, 10)
```

    [1] 111

**Side-note** R has the ability to take any number of inputs that you
don’t have to spell out, like our `x`, `y`, and `z` via `...` called
“elipses” input argument

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 6

``` r
sample(c("A", "C", "T", "G"), size=50, replace=TRUE)
```

     [1] "C" "A" "A" "A" "G" "G" "A" "G" "C" "C" "A" "T" "C" "T" "T" "G" "A" "C" "T"
    [20] "G" "A" "T" "G" "C" "C" "A" "T" "T" "G" "A" "T" "G" "G" "C" "G" "C" "G" "G"
    [39] "A" "C" "G" "T" "C" "A" "C" "T" "G" "G" "G" "G"

This is our working snipet of code that does what we want, so lets make
it a function.

``` r
generate_dna <- function(seqlength=25) {sample(c("A", "C", "T", "G"), size=seqlength, replace=TRUE)
  
}
```

``` r
x <- generate_dna(6)
```

### Optional format switch

At the minute, our function returns sequences like this: “C” “C” “C” “C”
“G” “C” i.e. a multi element character verctor with one nucleotide per
element of the vector. We may want it to look like this instead:
“CCCCCGC”, which will likely be more useful.

A base R function that might help is `paste()`

``` r
paste(c("A", "C", "T", "G"),  collapse = "") 
```

    [1] "ACTG"

``` r
generate_dna <- function(seqlength=25) {
   n <- sample(c("A", "C", "T", "G"), size=seqlength, replace=TRUE)
   paste(n, collapse="")
  
}
```

``` r
generate_dna(
)
```

    [1] "GGTAAACAAACGGATTAACCCATAG"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument…

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
   n <- sample(c("A", "C", "T", "G"), size=seqlength, replace=TRUE)
  cat("Hello...")
    if(fasta){
   cat("... is it me you're looking for...")
       n <- paste(n, collapse="")
     }
  return(n)
}
```

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello...... is it me you're looking for...

``` r
x
```

    [1] "GAATGT"

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello...... is it me you're looking for...

``` r
x
```

    [1] "TAATCC"

We want fasta format like everyone else uses. ex. \>len6 agtgt

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
   n <- sample(c("A", "C", "T", "G"), size=seqlength, replace=TRUE)

    if(fasta){
   id <- paste(">len", seqlength, sep="")
       n <- paste(n, collapse="")
       
       cat(id, n, sep="\n")
     }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    TTACAC

> Q. Write a function called `generate_protein()`

``` r
generate_protein <- function(seqlength=25, fasta=TRUE) {
  
  aa <- c("A", "R", "N", "D", "C", "Q", "E", "G", "H", "I", 
                 "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V")
   n <- sample(aa, size=seqlength, replace=TRUE)

    if(fasta){
   id <- paste(">len", seqlength, sep="")
       n <- paste(n, collapse="")
       
       cat(id, n, sep="\n")
     }
  return(n)
}
```

``` r
generate_protein()
```

    >len25
    SGEEDKMDAHLQLFEEMPHHSHIEC

    [1] "SGEEDKMDAHLQLFEEMPHHSHIEC"

17. > Use our new `generate_protein()` function to make a series of
    > random protein sequences ranging from 6 to 13 amino acids in
    > length

``` r
x <- generate_protein()
```

    >len25
    TIVFIMMAKTQMPIWWEPYTMLSNC

``` r
for (i in 6:13) {
  x <- generate_protein(i)
  
}
```

    >len6
    FGALFK
    >len7
    DVPCFMI
    >len8
    VFGMPNKQ
    >len9
    ATHRKNDFS
    >len10
    ATCEPFFTSC
    >len11
    MCSVHNKEIFA
    >len12
    MKQKVLEVREAT
    >len13
    GFLWWCEKVCWQI

Another very R specific way to do this is with the `sapply`

``` r
x <- sapply(6:13, generate_protein)
```

    >len6
    VKLCLQ
    >len7
    KSGMWQT
    >len8
    THNVFRGC
    >len9
    WGCTMDYDS
    >len10
    FCWFNIFDKT
    >len11
    AIQYFQNCNIH
    >len12
    VICIWKKPHTKI
    >len13
    LNGPCFAEVYVYK

> Q. Are these sequences unique in Nature? To test this, we will BlastP
> all of them against the NR database.

| Length | %Cov | %IDE  | Unique |
|--------|------|-------|--------|
| 6      | 100  | 100   | No     |
| 7      | 100  | 100   | No     |
| 8      | 100  | 87.5  | Yes    |
| 9      | 100  | 88.89 | Yes    |
| 10     | 90   | 88.89 | Yes    |
| 11     | 91   | 90    | Yes    |
| 12     | 75   | 90    | Yes    |
| 13     | 85   | 90.91 | Yes    |

Connecting this to immunology:

Our class cutoffs were between 8 and 9 amino acids which yielded unique
results. This mirrors the length of peptides, which are typically 8-9
amino acids long. This allows T cells to recognize unique peptides.
