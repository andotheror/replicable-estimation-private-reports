# The Round Complexity of Replicable Estimation with Private Reports

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/replicable-estimation-private-reports.html) | [DOI](https://doi.org/10.5281/zenodo.25775767)

How many users are needed for independent locally private surveys to produce exactly the same distribution estimate?

Two analysts use a common public seed, but each respondent uses fresh private randomness. For a distribution on d symbols, fixed small accuracy and disagreement tolerances, and fixed privacy level, the user count in r batches has order d^(2 + 1/r) up to logarithms for each fixed r. A tree of comparisons uses one private bit per respondent, while a posterior probability bound limits how quickly each successive batch can narrow down the likely answers. The hierarchy extends to Gaussian mean estimation. For histograms, two batches match the sequential optimum up to constants when the disagreement tolerance is at most 1/√d.

Keywords: replicable learning, local differential privacy, distribution estimation, Gaussian mean estimation, round complexity
