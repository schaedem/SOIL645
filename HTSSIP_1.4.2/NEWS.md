# HTSSIP 1.4.2 (unofficial update for SOIL 645)

* Updated for current R, dplyr (>= 1.1) and tidyr (>= 1.1). dplyr 1.2 made the
  old "underscore" verbs (`mutate_()`, `filter_()`, `group_by_()`, etc.) defunct,
  which stopped most HTSSIP functions with an error. All of them were replaced
  with their modern equivalents, and lazyeval was replaced with rlang.
* Bug fix: `BD_shift()` ignored its `method` argument and always used weighted
  UniFrac, which needs a phylogenetic tree. It now uses the distance you ask for,
  so `method = "bray"` works on data without a tree.
* `phyloseq_ord_plot()` no longer uses the deprecated `ggplot2::aes_string()`.
* No other changes to the statistical methods. All package tests and vignettes pass on
  R 4.5.3 with dplyr 1.2.1, tidyr 1.3.2, DESeq2 1.50.2 and phyloseq 1.54.2.

# HTSSIP 1.4.1

* Fixed defunct tidyr functions nest_() and unnest_(), and depreciated tidyr functions spread_() and gather_(). This is in compliance with tidyr version 1.0.0

# HTSSIP 1.4.0

* replaced sample data with smaller dataset for storage/memory and processing time constraints
* updated package requirements to more up-to-data packages

# HTSSIP 1.3.2

* transferred maintainership from NY to SB

# HTSSIP 1.3.1

* added citation information following publication in PLoS ONE

# HTSSIP 1.3.0

* added heavy_SIP() function for conducting historically used SIP analysis methods
* altered and expanded the permutation methods used for BD_shift()

# HTSSIP 1.2.0

* added permutation test to BD_shift()
* update function documentation
* fixed a couple of small bugs

# HTSSIP 1.1.1

* small documentation updates and bug fixes


# HTSSIP 1.1.0

* fixed BD ordination plotting standard evaluation bug


# HTSSIP 1.0.3 

* CRAN release


# HTSSIP 1.0.2

* Fixed CRAN namesspace warnings/notes
* Reduced run time of examples, tests, and vignettes


# HTSSIP 1.0.1

* Reduced run time of examples, tests, and vignettes


# HTSSIP 1.0.0

* Examples for exported functions.
* Tests covering all exported functions.
* Vignettes for each category of analyses available with the package.
