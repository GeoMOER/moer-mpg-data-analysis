---
toc: TRUE
title: "Select Your Variables"
header:
  image: "/assets/images/teaser/ffs_beta2.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics){:target="_blank"}'
---

How does a prediction change when you add a second predictor? Fit a model with two predictors, then compare models to decide which predictors to keep.

<!--more-->

## Learning objectives
At the end of this session you should be able to
* fit a multiple linear regression and explain what one slope means when the other predictors are held fixed,
* compare one predictor addition with the current model,
* explain why AIC and held-out RMSE answer different questions, and
* implement forward selection with a clear stopping rule.


<span id="basic-idea-of-variable-selection"></span>

## Work through Unit 7

1. [Multiple Linear Regression]({{ site.baseurl }}/unit07/unit07-01a_multiple_linear_regression.html) introduces the two-predictor model and shows how to interpret a slope.
2. [Feature Selection with AIC]({{ site.baseurl }}/unit07/unit07-02_variable_selection.html) uses those fits to show how adding or removing predictors changes a model's score.
3. [Compare Models with Cross-Validation]({{ site.baseurl }}/unit07/unit07-02a_cross_validation.html) compares the same models on held-out rows and gives you a practice exercise.
4. [Wheat vs. Everything Else]({{ site.baseurl }}/unit07/unit07-03_assignment.html) applies both scoring methods to crop yields.

## Comments?
You can leave comments below if you have questions or remarks about any of the text or code in this unit.
Please copy the corresponding line into your comment to make it easier to answer your question.

<script src="https://utteranc.es/client.js" repo="GeoMOER/moer-mpg-data-analysis" issue-term="moer-mpg-data-analysis_unit07" theme="github-light" crossorigin="anonymous" async> </script>
