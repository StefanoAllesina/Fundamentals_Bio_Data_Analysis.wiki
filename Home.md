# Tentative plan for the class
Before class: R tutorial (SA, DONE)

1. W1: Goals and mechanics of the class (DK)
   * goals of the class
   * review of basic concepts in probability
   * probability $\neq$ statistics
   * homework/office hours/etc.
   * working on your own data; final paper/project
1. F1: Visualizing data in `ggplot2` (SA, DONE, Zach will teach this)
   * intro to `tidyverse`
   * reading data into R (possibly, from the web)
   * visualize data from different papers
      - barplots
      - histograms and density
      - scatterplots
      - boxplots/violin plots
1. W2: Distributions (DK)
   * classification (discrete/continuous, finite/infinite support, uni/multivariate)
   * important distributions (Bernoulli, binomial, uniform/beta, exponential, normal, Poisson, negative binomial, ...)
   * drawing random numbers in `R`
   * comparing data to distributions
1. F2: Distributions of real biological data (SA, started)
   * take data from actual papers, plot empirical distributions
   * overlay analytical functions to histograms
   * testing of distributions in `R`
1. W3: Hypothesis testing (e.g. comparing two data sets) and p-values (DK)
   * basics of hypothesis testing
   * what's a *p-value*? what is not?
   * use and abuse of *p-values*
1. F3: Simulation of *p-values*, both frequentist and Bayesian (SA)
   * types of errors
   * false/true positive/negative
   * simulating bent coin
   * probability of incorrect inference
   * Bonferroni? q-values?
1. W4: `dplyr` and data wrangling (SA, almost finished)
   * wrangling using `dplyr` and `tidyr`
   * gathering results of stats using `broom`
1. F4: Students present their questions (DK)
1. W5: Linear models (SA, DONE)
   * linear regression
   * assumptions of linear regression
   * transformation of data
1. F5: Recognizing when the fit is garbage
   * question assumptions
   * simpler, alternative models
   * overfitting
1. W6: Generalized linear models
   * generalized linear models
   * logit, probit
   * Poisson, Negative binomial regressions
   * zero-inflated and zero-hurdle models
1. F6: Play with generalized linear models
   * todo
1. W7: Model fitting and likelihood (DK)
   * what is a likelihood?
   * what do we mean by fitting data?
   * likelihoods and model complexity
   * interpreting likelihoods
1. F7: Fitting actual data (SA)
   * QUESTION: what kind of models can we fit? shall we move `lm` and `glm` above? 
1. W8: Model selection (SA)
   * selecting models is a bit of an art...
   * maximum-likelihood based: AIC, BIC
   * cross-validation
1. F8: Application to data (DK)
   * examples of model selection from literature
1. W9: Dimensionality reduction
   * PCA
   * MDS
   * clustering (k-means)
1. F9: Applications to biological data
   * map of Europe from SNPs
   * MDS to find coordinates

# Notes

- let's create two Rmd files for each week: `lecture.Rmd` containing the lecture material for the Wed class, and `lab.Rmd` containing the notes for the Fri class
- let's try to download data directly from the internet, because it's a cool feature, and so that the repo doesn't blowup. We can use `tinyurl` or similar service to make the URLs easy to type.
- let's keep a list of libraries that need to be installed in the `README.md`