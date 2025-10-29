# <img src='https://raw.githubusercontent.com/cefet-rj-dal/daltoolboxdp/master/inst/logo.png' align='centre' height='150' width='139'/> Python-Based Extensions for Data Analytics Workflows

<!-- badges: start -->
![GitHub Repo stars](https://img.shields.io/github/stars/cefet-rj-dal/daltoolboxdp?logo=Github)
![GitHub Repo stars](https://cranlogs.r-pkg.org/badges/daltoolboxdp)
<!-- badges: end -->

Python-Based Extensions for Data Analytics Workflows provides Python-based extensions to enhance data analytics workflows, particularly for tasks involving data preprocessing and predictive modeling. It includes tools for:

- Data sampling and transformation  
- Feature selection  
- Balancing strategies (e.g., SMOTE)  
- Model construction and tuning

These capabilities leverage Python libraries via the `reticulate` interface, enabling seamless integration with the broader Python machine learning ecosystem. The package supports instance selection and hybrid workflows that combine R and Python functionalities for flexible and reproducible analytical pipelines.

The architecture is inspired by the **Experiment Lines** approach, which promotes modularity, extensibility, and interoperability across tools.  
More information on Experiment Lines is available in [Ogasawara et al. (2009)](https://doi.org/10.1007/978-3-642-02279-1_20).

## Installation

The latest version of Python-Based Extensions for Data Analytics Workflows at CRAN is available at:
<https://CRAN.R-project.org/package=daltoolboxdp>

You can install the stable version of Python-Based Extensions for Data Analytics Workflows from CRAN with:

``` r
install.packages("daltoolboxdp")
```

You can install the development version of Python-Based Extensions for Data Analytics Workflows from GitHub [https://github.com/cefet-rj-dal/daltoolboxdp](https://github.com/cefet-rj-dal/daltoolboxdp) with:

``` r
library(devtools)
devtools::install_github("cefet-rj-dal/daltoolboxdp", force=TRUE, dependencies=FALSE, upgrade="never")
```

## Examples

- [Classification](https://github.com/cefet-rj-dal/daltoolboxdp/tree/main/examples/classification)
- [Autoenconders](https://github.com/cefet-rj-dal/daltoolboxdp/tree/main/examples/autoencoder)
- [Feature
  Selection](https://github.com/cefet-rj-dal/daltoolboxdp/tree/main/examples/feature-selection)
- [Time
  Series](https://github.com/cefet-rj-dal/daltoolboxdp/tree/main/examples/timeseries)
- [Sampling](https://github.com/cefet-rj-dal/daltoolboxdp/tree/main/examples/sampling)


## Bugs and new features request
<https://github.com/cefet-rj-dal/daltoolboxdp/issues>

