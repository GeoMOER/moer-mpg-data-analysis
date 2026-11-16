---
title: "Predict Your Linear Data"
header:
  image: "/assets/images/teaser/linear_5_1.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics){:target="_blank"}'
toc: true
---

Compute simple linear models to predict dependent data and assess performance using observations held out from model fitting.

<!--more-->

## Learning objectives
At the end of this session you should be able to
* evaluate the prediction performance of a statistical regression model,
* decide which cross-validation strategy to use, and
* calculate one root mean squared error (RMSE) per validation run and interpret its variation across runs.


## Basic idea of statistical prediction

We now shift our emphasis from interpreting fitted relationships to evaluating predictions for held-out observations. Recall the [distinction between description, inference, and prediction in Unit 05]({{ site.baseurl }}/unit05/unit05-02_basic_idea_of_modelling.html#what-do-we-want-to-learn-from-a-model).

Fit on **training observations**, then predict the response for **validation observations** left out of fitting. Earlier diagnostic concerns do not prevent us from measuring these errors, but cross-validation does not resolve those concerns.

{% include figure image_path="/assets/images/cross_validation.png" alt="Cross validation example using linear regressions" caption="Linear regression models computed with left-out data pairs." %}

The graphic above shows a scatter plot of data pairs between an independent (X axis) and a dependent (Y axis) variable.
The red lines represent linear regression models, each computed on a different subset of the data pairs where one data pair has been removed.
The difference between the left-out observation and its prediction by the model provides an estimate of prediction error.
Such an error estimation strategy is generally called (leave-one-out) _cross validation_.

Have a look at this [video](https://www.youtube.com/watch?v=fSytzGwwBVw){:target="_blank"} to get started with the basic concepts of cross-validation.
{: .notice--info}

The [worked example]({{ site.baseurl }}/unit06/unit06-02_cross_validation.html) distinguishes repeated random holdout from four-fold partitioning and computes one RMSE per complete run. Random splits do not by themselves remove spatial dependence.

For a deeper look into cross-validation strategies related to spatially and temporally dependent data,
have a look at [Meyer et al. 2018.](https://www.sciencedirect.com/science/article/pii/S1364815217310976?via%3Dihub){:target="_blank"}

{% include figure image_path="https://imgs.xkcd.com/comics/extrapolating.png" alt="Extrapolating comic: extending a line from zero husbands yesterday to one today predicts dozens of husbands next month, illustrating an absurd extrapolation." caption_url="[Randall Munroe / xkcd, CC BY-NC 2.5](https://xkcd.com/605/){:target='_blank'}" %}


## Comments?
You can leave comments below if you have questions or remarks about any of the text or code in this unit.
Please copy the corresponding line into your comment to make it easier to answer your question.

<script src="https://utteranc.es/client.js" repo="GeoMOER/moer-mpg-data-analysis" issue-term="moer-mpg-data-analysis_unit06" theme="github-light" crossorigin="anonymous" async> </script>
