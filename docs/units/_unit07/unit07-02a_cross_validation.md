---
title: "Compare Models with Cross-Validation"
toc: true
toc_label: In this example
header:
  image: "/assets/images/teaser/ffs_beta2.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics){:target="_blank"}'
---

[Feature Selection with AIC]({{ site.baseurl }}/unit07/unit07-02_variable_selection.html) favored `x1` alone. Would held-out predictions favor it too? Continue with the same data and fits. If you are starting a new R session, run the code from [Multiple Linear Regression]({{ site.baseurl }}/unit07/unit07-01a_multiple_linear_regression.html) first.

## Compare candidates with four-fold validation

Use the held-out **root mean squared error (RMSE)** from [Unit 06]({{ site.baseurl }}/unit06/unit06-02_cross_validation.html#four-fold-cross-validation). Lower RMSE means smaller prediction errors. Make the folds once from the development rows and reuse them for both models.


``` r
set.seed(7)
fold <- sample(rep(1:4, length.out = nrow(development)))
```

As in Unit 06, fill one prediction vector and then compute one RMSE from all the held-out errors together. The example response is `y`. In the crop assignment, compare your predictions with `Winter_wheat`.


``` r
four_fold_rmse <- function(data, formula, fold) {
  predicted <- rep(NA, nrow(data))
  for (k in 1:4) {
    train <- data[fold != k, ]
    validation <- data[fold == k, ]
    model <- lm(formula, data = train)
    predicted[fold == k] <- predict(model, newdata = validation)
  }
  sqrt(mean((data$y - predicted)^2))
}

rmse_x1 <- four_fold_rmse(development, y ~ x1, fold)
rmse_both <- four_fold_rmse(development, y ~ x1 + x2, fold)
c(Current = rmse_x1, Add_x2 = rmse_both)
```

```
##   Current    Add_x2
## 0.8995081 0.9034299
```

Adding `x2` raises held-out RMSE slightly, from **0.8995** to **0.9034**. On these folds, the simpler model scores better.

## Exercise: Compare one addition

Allow **15 minutes**. Suppose your current model uses `x2` alone. Keep the same development rows and folds.

1. Predict whether adding `x1` will improve the four-fold RMSE.
2. Use `four_fold_rmse()` to score `y ~ x2`. Compare it with the score you already have for `y ~ x1 + x2`. Would you add `x1`?
3. Compare the resulting model with `y ~ x1`. Why can adding a predictor improve one starting model when adding a predictor to the other makes it worse?

Leave `final_test` for the final evaluation. No separate submission is required.

## Keep final evaluation independent

The RMSE from the development folds helped us choose `x1`, so it is a **selection score**. The model `with_x1` was fitted on all 80 development rows. Use the 20 reserved rows once to assess its predictions.


``` r
final_pred <- predict(with_x1, newdata = final_test)
sqrt(mean((final_test$y - final_pred)^2))
```

```
## [1] 0.8063289
```

``` r
plot(final_test$y, final_pred, xlab = "Observed final-test response",
     ylab = "Final-test prediction", asp = 1)
abline(0, 1, col = "red")
```

![Observed versus predicted responses for the untouched synthetic final test set, with a diagonal reference line for perfect prediction.]({{ site.baseurl }}/assets/images/rmd_images/e07-02/final-evaluation-1.png)

If you use that last score to revise the formula, the test rows become part of model development. Assignment 07 asks you to report your selection scores. The reserved test rows here demonstrate how a separate final evaluation works.

In [Assignment 07]({{ site.baseurl }}/unit07/unit07-03_assignment.html), reuse the [crop table from Unit 04]({{ site.baseurl }}/unit04/unit04-07_assignment.html#output-schema). Prepare one complete dataset across all ten crop columns and use it for every candidate. The random-fold scores describe held-out districts within the 2014 cohort. Prediction in a new region or later year would need a validation design that represents that use.
