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

Use the held-out **root mean squared error (RMSE)** from [Unit 06]({{ site.baseurl }}/unit06/unit06-02_cross_validation.html#four-fold-cross-validation). Lower RMSE means smaller prediction errors. Split the 80 development rows into four folds of 20. For each formula, fit on 60 rows and predict the other 20. Rotate the held-out fold until every development row has one prediction. Reuse the same folds for both formulas so they are compared on the same rows.

![All 100 rows split into 80 development and 20 final test rows. In four rounds a different development fold validates the model while the other three train it. The test rows stay untouched until the chosen formula is fitted on all 80 development rows and evaluated on the 20 test rows.]({{ site.baseurl }}/assets/images/rmd_images/e07-02/development-test-roles-1.png)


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

The development folds helped us choose `y ~ x1`. A formula can win partly because it happened to predict those folds well. The 20 test rows give us a fresh check because they played no part in that choice.

Use `with_x1`, already fitted on all 80 development rows. For each test row, the model uses `x1` to predict `y`. Only then compare that prediction with the observed `y`.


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

Each point is one test row. A point above the diagonal means the model predicted too high. For example, it predicted **3.55** for the first test row, where the observed response was **3.50**. Across all 20 test rows, the RMSE is **0.81 response units**.

If you use that score to change the formula, you would need fresh test rows to evaluate the revised model. Assignment 07 ends at model selection, so report the development scores there. The assignment requires no separate test set.

In [Assignment 07]({{ site.baseurl }}/unit07/unit07-03_assignment.html), reuse the [crop table from Unit 04]({{ site.baseurl }}/unit04/unit04-07_assignment.html#output-schema). Prepare one complete dataset across all ten crop columns and use it for every candidate. The random-fold scores describe held-out districts within the 2014 cohort. Prediction in a new region or later year would need a validation design that represents that use.
