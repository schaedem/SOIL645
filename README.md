# SOIL 645: Soil Microbial Ecology

Course materials for SOIL 645, including the DNA-SIP computing assignment.

## Contents

| Folder | What's in it |
| --- | --- |
| `HTSSIP_1.4.2/` | An updated version of the HTSSIP R package that runs on current R |
| `data/` | Data for the DNA-SIP computing assignment |

## HTSSIP 1.4.2

**This is an unofficial update of HTSSIP, not the original package.** HTSSIP was written by Nicholas Youngblut and Samuel Barnett in the Buckley Lab at Cornell University. If you use it, please cite the original:

> Youngblut ND, Barnett SE, Buckley DH (2018) HTSSIP: An R package for analysis of high throughput sequencing data from nucleic acid stable isotope probing (SIP) experiments. PLoS ONE 13(1): e0189616. https://doi.org/10.1371/journal.pone.0189616

The original package is on [CRAN](https://cran.r-project.org/package=HTSSIP) and [GitHub](https://github.com/buckleylab/HTSSIP).

HTSSIP 1.4.1, the last official release, stops with errors on current R because dplyr 1.2 made the older "underscore" functions (`mutate_()`, `filter_()` and others) defunct. Version 1.4.2 replaces them and fixes a bug in `BD_shift()`. The statistical methods are unchanged. See `HTSSIP_1.4.2/README.md` and `HTSSIP_1.4.2/NEWS.md` for details.

### Installing

HTSSIP needs DESeq2 and phyloseq from Bioconductor:

```r
install.packages(c("BiocManager", "remotes"))
BiocManager::install(c("DESeq2", "phyloseq"))
remotes::install_github("schaedem/SOIL645/HTSSIP_1.4.2")
```

Students using the course's Google Colab notebook don't need to do this. The notebook's Setup cell installs everything.

## Data

`data/soil645_sip.rds` is a phyloseq object of 16S rRNA gene amplicon data from a DNA-SIP experiment with ¹³C-xylose and ¹³C-cellulose in soils under long-term no-till and plow-till management. It contains both the CsCl gradient fractions and the unfractionated DNA. The data come from:

> Schaedel M, Koechli C, Buckley DH (2025) Applied and Environmental Microbiology. https://doi.org/10.1128/aem.00933-25

Load it in R with:

```r
physeq <- readRDS("soil645_sip.rds")
```

## License

HTSSIP is distributed under the GPL-2 license (see `HTSSIP_1.4.2/LICENSE`). Please cite the paper above if you use the data.
