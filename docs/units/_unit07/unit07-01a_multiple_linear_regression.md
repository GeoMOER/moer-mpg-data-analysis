---
title: "Multiple Linear Regression"
toc: true
toc_label: On this page
header:
  image: "/assets/images/teaser/ffs_beta2.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics){:target="_blank"}'
---

In [Unit 06]({{ site.baseurl }}/unit06/unit06-02_cross_validation.html), you used one predictor. A linear regression with two or more predictors is a **multiple linear regression**.

## Prepare the example data

Download <a href="{{ site.baseurl }}/assets/data/unit07/regression-example.csv" download="regression-example.csv">regression-example.csv</a> into `Data/`. This simulated dataset contains the response `y` and two predictors, `x1` and `x2`. Use the first 80 rows as the **development set** to fit models and choose predictors. Set aside the last 20 as the **test set** before fitting anything. They stand in for new observations. Once you have chosen a model, compare its predictions with the known responses on these rows.


``` r
selection_data <- read.csv("Data/regression-example.csv")
development <- selection_data[1:80, ]
final_test <- selection_data[81:100, ]
```

## Fit one and two predictors

Fit both models on the same rows. The `+` adds a separate slope for `x2`.


``` r
with_x1 <- lm(y ~ x1, data = development)
with_both <- lm(y ~ x1 + x2, data = development)
summary(with_both)
```

```
##
## Call:
## lm(formula = y ~ x1 + x2, data = development)
##
## Residuals:
##     Min      1Q  Median      3Q     Max
## -1.9359 -0.5932 -0.1318  0.5457  2.2558
##
## Coefficients:
##             Estimate Std. Error t value Pr(>|t|)
## (Intercept)  2.97189    0.09965  29.823   <2e-16 ***
## x1           2.07059    0.10567  19.595   <2e-16 ***
## x2          -0.05081    0.11021  -0.461    0.646
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
##
## Residual standard error: 0.8798 on 77 degrees of freedom
## Multiple R-squared:  0.8332,	Adjusted R-squared:  0.8288
## F-statistic: 192.3 on 2 and 77 DF,  p-value: < 2.2e-16
```

<span id="interpret-a-slope"></span>

## Read the model summary

- **Slopes (`Estimate`).** For each one-unit increase in `x1`, fitted `y` rises by **2.07** with `x2` held fixed. For a one-unit increase in `x2`, fitted `y` falls by **0.05** with `x1` held fixed.
- **P-values (`Pr(>|t|)`).** Under the model assumptions, the p-value of **0.646** gives little evidence that the slope of `x2` differs from zero.
- **Training fit (`Multiple R-squared`).** The model accounts for about **83%** of the variation in `y` in the 80 fitting rows.

The two panels show the fitted response on the same scale. Both start with the two predictors at zero. Then just one predictor increases by one.

![Fitted response against a one-unit increase in each predictor, with the other held at zero. On the same vertical scale, the x1 line rises from 2.97 to 5.04 and the x2 line falls from 2.97 to 2.92.]({{ site.baseurl }}/assets/images/rmd_images/e07-02/slope-comparison-1.png)

Does adding `x2` help? Keep your R session open and compare the same two fits in the [feature-selection example]({{ site.baseurl }}/unit07/unit07-02_variable_selection.html).
