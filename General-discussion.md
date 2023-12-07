#### TODO and feature requests

* ~~add columns to `make_threshold_profile()` output for isolated components~~
* implement sampling of large surveys to estimates connected component stats
* sample survey by default, turn off with `sample=FALSE` flag
* ~~create a separate `graph.h` class in the C++ implementation to remove repetition~~
* add data cleaning module, preprocessing side in R routines
  1. check if object is of data frame with `is.data.frame`, coerce nested lists with `rbind`
  1. detect and drop types, e.g. `NULL`, that can't be coerced to numeric or integer
  1. detect and drop rows, columns with null or missing data
  1. decide on minimum number of columns and rows (probably 1 and 1, respectively)
  1. detect range of responses for each item, normalise accordingly
* still hard-coding item scales in `make_synthetic_data`, need to generalise
* decide on a convention for how many significant figures to return from C++ routines
* add Euclidean distance measure of similarity, with corresponding option handling
* `make_synthetic_data` should show polarisation in items
* accept both US and UK spelling for function arguments like `polarisation`
* add examples in object documentation
* add a data directory for examples and testing
* add test modules using `testthat` package
* decide on an initial version
* ~~add `README.md` badge for code test coverage~~
* ~~add `README.md` badge for `R CMD check` passing~~
* add `README.md` badge for CRAN availability
* ~~set up GitHub workflows for site with pkgdown.yaml rather than manually pushing to gh-pages branch~~
* ~~test on windows, linux and macos platforms~~
* add a __Get started__ section to website, as well as an __Articles__ section for vignettes
* add a __Usage__ section to `README.md`
* add an illustrative teaser figure in lieu of banner logo in `README.md`
* add a __Gallery__ section in `README.md` showing a range of network illustrations
* ~~add authors and contributors to `README.md` and website~~
* ~~load with `library("surveygraph")` rather than `library("surveygraphr")`~~
* make a bibliography with references in README
