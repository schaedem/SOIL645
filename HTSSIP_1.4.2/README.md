HTSSIP 1.4.2 (updated for current R)
====================================

**This is an unofficial update of the HTSSIP package, not the original.** HTSSIP was written by Nicholas Youngblut and Samuel Barnett in the Buckley Lab at Cornell University. If you use it, please cite the original package:

> Youngblut ND, Barnett SE, Buckley DH (2018) HTSSIP: An R package for analysis of high throughput sequencing data from nucleic acid stable isotope probing (SIP) experiments. PLoS ONE 13(1): e0189616. https://doi.org/10.1371/journal.pone.0189616

The original package is on [CRAN](https://cran.r-project.org/package=HTSSIP) and [GitHub](https://github.com/buckleylab/HTSSIP). In R, `citation("HTSSIP")` gives the citation above.


## Why this update

HTSSIP 1.4.1, the last release, stops with errors on current R. dplyr 1.2 made the older "underscore" functions (`mutate_()`, `filter_()`, `group_by_()` and others) defunct, and HTSSIP uses them throughout. Version 1.4.2 was prepared for SOIL 645 (Soil Microbial Ecology) so that HTSSIP runs on current R. The changes are:

* All defunct dplyr and tidyr functions were replaced with their current equivalents, and lazyeval was replaced with rlang.
* Bug fix: `BD_shift()` ignored its `method` argument and always used weighted UniFrac, which needs a phylogenetic tree. It now uses the distance you ask for, so `method = "bray"` works on data without a tree.
* `phyloseq_ord_plot()` no longer uses the deprecated `ggplot2::aes_string()`.

The statistical methods are unchanged. All package tests and vignettes pass on R 4.5.3 with dplyr 1.2.1, tidyr 1.3.2, DESeq2 1.50.2 and phyloseq 1.54.2. See `NEWS.md` for details.


## What HTSSIP does

HTSSIP is an R package for analyzing high throughput sequence data
from nucleotide stable isotope probing (DNA- & RNA-SIP) experiments.

* Identifying community-level isotope incorporation
  * Ordinations of gradient fraction communities
  * Beta diversity of overlapping gradient fractions

* Identifying isotope incorporators
  * High resolution stable isotope probing (HR-SIP)
  * Multiple window high resolution stable isotope probing (MW-HR-SIP)
  * Quantitative stable isotope probing (q-SIP)


## Documentation

The original documentation is on [CRAN](https://cran.r-project.org/package=HTSSIP). A good place to start is the **HTSSIP introduction** vignette. The vignettes in this version were updated to run on current R.

For references, see `References` in the **HTSSIP introduction** vignette.


## Installation

HTSSIP needs DESeq2 and phyloseq from Bioconductor:

```R
install.packages(c("BiocManager", "remotes"))
BiocManager::install(c("DESeq2", "phyloseq"))
```

Then install this updated version from GitHub:

```R
remotes::install_github("GITHUB_USER/HTSSIP")
```
