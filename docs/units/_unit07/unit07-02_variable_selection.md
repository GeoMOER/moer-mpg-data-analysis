---
title: "Feature Selection with AIC"
toc: true
toc_label: In this example
header:
  image: "/assets/images/teaser/ffs_beta2.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics){:target="_blank"}'
---

Does adding `x2` help? Reuse the data and fits from [Multiple Linear Regression]({{ site.baseurl }}/unit07/unit07-01a_multiple_linear_regression.html). Continue in the same R session or run that page's code first.

<span id="multiple-linear-regression-model"></span>

## Basic idea of variable selection

- **Backward elimination** starts with all predictors. Try removing one at a time.
- **Forward selection** starts with no predictors. Try adding one at a time.

In either search, compare each candidate with the current model. Keep the change with the best improvement. Stop when no change improves the score.

## Compare models on the same observations

Fit every candidate on the same 80 development rows so that only the predictors change. The **Akaike information criterion (AIC)** rewards better fit and penalizes extra parameters. **Lower AIC is better.** [R documentation for AIC](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/AIC.html)

With two predictors there are just four models to compare. The **baseline**, `y ~ 1`, uses no predictors and predicts the mean of `y`. We already fitted the models with `x1` alone and with both predictors on the previous page.


``` r
baseline <- lm(y ~ 1, data = development)
with_x2 <- lm(y ~ x2, data = development)
aic_scores <- c(Baseline = AIC(baseline), x1 = AIC(with_x1),
                x2 = AIC(with_x2), Both = AIC(with_both))
aic_scores
```

```
## Baseline       x1       x2     Both
## 350.7467 209.7086 352.6486 211.4881
```

The arrows show the changes each search keeps.

![Both searches stop at x1 alone. Forward selection adds x1 to the intercept-only baseline. Backward elimination drops x2 from the model with both predictors. The middle model has the lowest AIC of the three shown.]({{ site.baseurl }}/assets/images/rmd_images/e07-02/aic-paths-1.png)

<span id="recursive-feature-selection"></span>

## Backward feature selection

Start with **Both** (211.49).

1. Drop `x2` and AIC falls to **209.71**. Drop `x1` instead and it rises to **352.65**. Keep only `x1`.
2. Dropping `x1` now leaves the baseline (350.75). That raises AIC, so stop.

## Forward feature selection

### Compare one addition

Start with **Baseline** (350.75).

1. Adding `x1` lowers AIC to **209.71**. Adding `x2` alone raises it to **352.65**. Keep `x1`.
2. Adding `x2` now gives both predictors (211.49). That raises AIC, so stop.

Compare scores before rounding. Keep the current model if its score is tied. If two candidates tie for the best improved score, use a stated rule such as keeping the first in the candidate list.

### Score the available additions

The marked assignment has more candidates. Use `paste()` with `collapse = " + "` to join predictor names in a formula. Here it produces `"y ~ x1 + x2"`, which `lm()` can fit.


``` r
predictors <- c("x1", "x2")
terms <- paste(predictors, collapse = " + ")
formula <- paste("y ~", terms)
candidate <- lm(formula, data = development)
AIC(candidate)
```

```
## [1] 211.4881
```

For each run of the assignment function, choose one scoring rule. Start with the baseline score and the full list of available predictors. At each step:

1. Score each possible addition to the predictors already selected.
2. Stop if none improves the current score.
3. Otherwise, keep the best addition, update the current score and remove that name from the available list.

Repeat until you stop or run out of predictors. Keep the scores tried at each step for your plot. Return the selected predictors and their score.

![Forward selection flowchart. Start with the intercept-only model and score every remaining addition using AIC or held-out RMSE. If an addition lowers the current score, keep the best one, update the score, remove that predictor from the candidate list and repeat. If none improves the score or none remain, stop and keep the current model.]({{ site.baseurl }}/assets/images/rmd_images/e07-02/forward-workflow-1.png)

## Which measure answers which question?

| Measure | What it describes | How to use it here |
|---|---|---|
| **R squared (R²)** | Fraction of response variation accounted for in the fitting data. | Describes training fit. Adding predictors to these linear models cannot decrease it on the same rows. |
| **Adjusted R²** | Training fit adjusted for the number of predictors. | Still a training summary. It can decrease when a predictor contributes little. Unit 08 uses the corresponding measure for smooth fits. |
| **Akaike information criterion (AIC)** | Balance between fit and the number of estimated parameters. | Compare these linear models on the same observations. Prefer smaller values. |
| **Root mean squared error (RMSE)** | Size of prediction errors in response units. | Prefer smaller values calculated on the same held-out observations. The score from the development folds guides selection and the reserved rows assess the resulting choice. |

## Which feature selection to choose?

Both searches kept `x1` here. With more predictors the two paths can lead to different models, especially when predictors are correlated. Forward selection is a natural starting point when you expect a few predictors to suffice. Backward selection starts by asking which predictor you can drop from the full model.

Either search can follow chance patterns in the development data. A model that follows these patterns can fit the development rows well yet predict new observations poorly. This is called **overfitting**. The figure shows how held-out performance can fall as more predictors are added. Assignment 07 uses forward selection.

{% include figure image_path="/assets/images/variable_selection.jpg" alt="Held-out R squared first rises and then falls as predictors are added to two models." caption="Held-out performance can decline as more predictors are added." %}

## How many models do the two searches fit?

Suppose you have **ten predictors**. Forward selection tries ten one-predictor models at the first step. Backward selection tries ten nine-predictor models, dropping a different predictor each time. After keeping one change, either search has nine choices left. A full search therefore scores at most **1 + 10 + 9 + … + 1 = 56 models**, including its starting model. Either search can stop earlier.

A cheaper backward shortcut is to rank the predictors once, then drop them in that order. With the order already known, the path contains just **11 models**, from ten predictors down to none. The trade-off is that a predictor’s contribution can change after another is removed.

![Starting from one fitted model and ten predictors, comparing all remaining changes gives up to 56 models in either direction. Dropping predictors in a preset order gives at most 11 models along that path.]({{ site.baseurl }}/assets/images/rmd_images/e07-02/selection-work-1.png)

One AIC score takes one fit. A four-fold RMSE takes four fits per model, so a full 56-model search needs **224 fits** with that scoring rule. Backward selection also starts with larger models, which can take longer per fit.

For a geographic application of variable selection, see [Meyer et al. 2016](https://www.mdpi.com/2072-4292/8/9/732){:target="_blank"}.

{% include figure image_path="https://imgs.xkcd.com/comics/seat_selection.png" alt="Seat Selection comic: a traveler clicks the cockpit on an airline seat diagram and finds herself flying the plane." caption_url="[Randall Munroe / xkcd, CC BY-NC 2.5](https://xkcd.com/726/){:target='_blank'}" %}

<span id="compare-candidates-with-four-fold-validation"></span>
<span id="exercise-compare-one-addition"></span>
<span id="keep-final-evaluation-independent"></span>

## Next: Compare models with cross-validation

AIC favors `x1` alone. In [Compare Models with Cross-Validation]({{ site.baseurl }}/unit07/unit07-02a_cross_validation.html), use the same data to see whether held-out RMSE favors that choice too. Continue there for the [exercise]({{ site.baseurl }}/unit07/unit07-02a_cross_validation.html#exercise-compare-one-addition) and [final evaluation]({{ site.baseurl }}/unit07/unit07-02a_cross_validation.html#keep-final-evaluation-independent).
