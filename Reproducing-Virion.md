# Dependencies
- [Install R](https://cloud.r-project.org/)
- [Use juliaup](https://github.com/JuliaLang/juliaup) to install a julia version manager. Run `juliaup add lts` in terminal to add the long term support version of julia to your machine. 

## Finding Julia path
In order for R to find and run julia, julia needs to be added to the `PATH`.

- Outside of R/Rstudio, run `echo $PATH` to see the system level `PATH`. 
- In R, run `Sys.getenv("PATH")`
- Compare the two outputs and add in any missing components to the R `PATH`. Follow the pattern in the `_targets.R` file.  

## Using renv
This repo uses [`renv`](https://rstudio.github.io/renv/) to manage R package dependencies.

Before running the targets pipeline, be sure to install all packages using `renv::restore()` to get exact package versions or `renv::hydrate()`
to get approximate package versions.

## Using targets
This pipeline runs in the `targets` framework. For more information about targets see the [ROpenSci Targets Manual](https://books.ropensci.org/targets/).

run `targets::tar_validate()` to check if the pipeline is valid (e.g. all files are found, all packages are installed, etc) and then run `targets::tar_make()` to run all targets in the pipeline. The dataset will be saved to `virion/Virion`. 

You can also make specific outputs by providing a name to tar_make - `targets::tar_make(virion_edge_list_path)`. See [`tar_make` docs](https://docs.ropensci.org/targets/reference/tar_make.html#arg-names) for more information. 




