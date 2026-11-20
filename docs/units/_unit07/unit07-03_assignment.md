---
title: "Marked Assignment: Wheat vs. Everything Else"
toc: true
toc_label: In this worksheet
header:
  image: "/assets/images/teaser/ffs_beta2.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics){:target="_blank"}'
---

Which other crop yields help estimate winter wheat yield for a held-out district in 2014? Use forward selection to compare models.

<span id="things-you-need-for-this-worksheet"></span>

## Input from Unit 04

Use `Output/cp_clean.rds` from the [Unit 04 cleaning assignment]({{ site.baseurl }}/unit04/unit04-07_assignment.html#output-schema) or download <a href="{{ site.baseurl }}/assets/data/unit04/cp_clean.rds" download="cp_clean.rds">cp_clean.rds</a> into `Output/`. Load it with `readRDS()`. Predict `Winter_wheat` from the other nine crop yields, all in dt/ha.

## Prepare comparable observations

Keep **2014** rows labeled **`District` or `Urban district`**. Retain IDs, check that each occurs once, and report how many rows you exclude for metadata and missing yields. Use one dataset complete across **all ten crop columns** for every model.

## Forward feature selection in multiple linear regression models

Make one approximately balanced four-fold split and reuse it for every RMSE comparison. Record your seed and R version. Before coding the loop, try scoring the baseline and one addition with both [AIC]({{ site.baseurl }}/unit07/unit07-02_variable_selection.html#score-the-available-additions) and [pooled held-out RMSE]({{ site.baseurl }}/unit07/unit07-02a_cross_validation.html#compare-candidates-with-four-fold-validation).

Write one forward-selection function and run it once per scoring mode. Start with the intercept-only model. Try each remaining predictor, keep the addition that reduces the score most, and stop when none improves it. State your tie rule.

## Report your results

For each mode, plot the scores of all tried additions against the resulting number of predictors. Highlight the accepted path. Report the selected crops and their final score. Label AIC and RMSE (dt/ha) separately.

Discuss how excluding incomplete rows may affect which districts your results represent. The random folds compare models within the 2014 cohort. Treat the final scores as selection scores and discuss the limits of transferring them to another region or year. No separate final test is required.

Submit your Rmd and rendered HTML in your course repository. Follow the [course submission instructions]({{ site.baseurl }}/unit00/unit00-02_deliverables.html). This assignment is **marked**.
