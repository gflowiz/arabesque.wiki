# Create documentation

This document aims to provides insight on the documentation process of the [Arabesque web application](https://arabesque.ifsttar.fr).

The documentation is available here 

## Prerequisites
This documentation is generated with R using the Bookdown package.

- [R](https://cran.r-project.org/)
- [R Bookdown package](https://bookdown.org/yihui/bookdown/) with pandoc 2.x

## Make changes

The documentation is gathered in the [documentation folder of the application](https://github.com/gflowiz/arabesque/tree/master/documentation). Each `.Rmd` file is a section of the documentation.



### Preview changes

With Bookdown you can update your files locally. With the Bookdown and [Rstudio](https://rstudio.com/), there is a useful addin:

![Rstudio bookdown addin](https://raw.githubusercontent.com/gflowiz/arabesque/master/documentation/wiki/00_rstudio_bookdown_addin.png)

1. Click on the addin button;
2. Click on `Preview book` in the Bookdown section

You will see the page rendered inside Rstudio:

![Live preview](https://raw.githubusercontent.com/gflowiz/arabesque/master/documentation/wiki/01_rstudio_live_preview.png)

1. Live preview
2. Link to the localhost to preview that you can copy/paste in a web browser

## Create local version
You 
### Using `Knit` in Rstudio

You can render the new documentation using the `knit` button provided by Rstudio.
This will generate the whole 



### Using `make`




## Publish

Github pages publish the content of the [`docs/`](https://github.com/gflowiz/arabesque/tree/master/docs) folder at the root of the project.

If you used Rstudio and KnitR to render the pages, you need to copy manually the content of `documentation/_book/` folder before committing your changes. It is not tracked by git.

If you used `make`, this step is made automaticly.

Once the files into the `docs/` folder, you can commit and push to your `documentation` branch and make a pull request.
