To install the development version of `git2r`, it's easiest to use the devtools package. The installation requires a compiler to compile the `C` code in the package. On Windows the [RTools](http://cran.r-project.org/bin/windows/Rtools/) distribution includes all neccessary tools.

If not already installed, install the `devtools` package
```coffee
install.packages("devtools")
```

Then install the `git2r` package
```coffee
library(devtools)
install_github("git2r", "ropensci")
```

It is also possible to clone the `git2r` repository from GitHub and install the package from the command line

```coffee
git clone https://github.com/ropensci/git2r.git
R CMD INSTALL git2r
```

Or

```coffee
git clone https://github.com/ropensci/git2r.git
cd git2r
make install
```
