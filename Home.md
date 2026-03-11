# <img src='https://raw.githubusercontent.com/cefet-rj-dal/daltoolboxdp/master/inst/logo.png' align='centre' height='150' width='139'/> DAL Toolbox Deep Python

<!-- badges: start -->
![GitHub Repo stars](https://img.shields.io/github/stars/cefet-rj-dal/daltoolboxdp?logo=Github)
![GitHub Repo stars](https://cranlogs.r-pkg.org/badges/daltoolboxdp)
<!-- badges: end -->

daltoolboxdp extends `daltoolbox` with Python-backed components, with emphasis on deep learning and Python-native modeling. In the package name, `dp` stands for **Deep Python**.

It currently focuses on:

- Deep learning models backed by `torch`
- Scikit-learn classifiers exposed through the `daltoolbox` API
- Time-series forecasting models backed by Python
- Integration of Python model objects into the `daltoolbox` architecture

These capabilities rely on the `reticulate` bridge, so the package can keep the object and workflow conventions of `daltoolbox` while delegating training, encoding, and prediction to Python libraries such as `torch` and `scikit-learn`.

The architecture is inspired by the **Experiment Lines** approach, which promotes modularity, extensibility, and interoperability across tools.  
More information on Experiment Lines is available in [Ogasawara et al. (2009)](https://doi.org/10.1007/978-3-642-02279-1_20).

## Installation

The latest version of DAL Toolbox Deep Python at CRAN is available at:
<https://CRAN.R-project.org/package=daltoolboxdp>

You can install the stable version from CRAN with:

``` r
install.packages("daltoolboxdp")
```

You can install the development version from GitHub [https://github.com/cefet-rj-dal/daltoolboxdp](https://github.com/cefet-rj-dal/daltoolboxdp) with:

``` r
library(devtools)
devtools::install_github("cefet-rj-dal/daltoolboxdp", force = TRUE, dependencies = FALSE, upgrade = "never")
```

## Examples

- [Classification](https://github.com/cefet-rj-dal/daltoolboxdp/tree/main/examples/classification)
- [Autoencoders](https://github.com/cefet-rj-dal/daltoolboxdp/tree/main/examples/autoencoder)
- [Time Series](https://github.com/cefet-rj-dal/daltoolboxdp/tree/main/examples/timeseries)

## Bugs and new features request
<https://github.com/cefet-rj-dal/daltoolboxdp/issues>
