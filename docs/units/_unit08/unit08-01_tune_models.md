---
toc: TRUE
title: "Tune Your Models"
header:
  image: "/assets/images/title/curve2.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics)'
---

Evaluate model tuning strategies and compare settings for your prediction model.

<!--more-->

## Learning objectives
At the end of this session you should be able to
* fit a generalized additive model (GAM) with a smooth response curve,
* compare one flexibility setting with others on the same held-out observations, and
* distinguish training fit, tuning scores and independent final evaluation.


## Basic idea of model tuning

The three curves use the same observations. The setting `k` limits how much each curve can bend. Which curve follows the individual points most closely?

{% include figure image_path="/assets/images/rmd_images/e08-02/unnamed-chunk-9-1.png" alt="Three curves fitted to the same points. The solid curve (k = 3) bends gently, the dashed curve (k = 9) bends more, and the dotted curve (k = 19) follows local rises and dips." %}

Which setting would predict new observations best? In the [worked example]({{ site.baseurl }}/unit08/unit08-02_generalized_additive_models.html), you will compare prediction errors on held-out observations to choose a setting, then evaluate your choice on separate test data.

For a reminder of how training R squared, held-out RMSE, and AIC differ, see [which measure answers which question in Unit 07]({{ site.baseurl }}/unit07/unit07-02_variable_selection.html#which-measure-answers-which-question).


## Comments?
You can leave comments below if you have questions or remarks about any of the text or code in this unit.
Please copy the corresponding line into your comment to make it easier to answer your question.

<script src="https://utteranc.es/client.js" repo="GeoMOER/moer-mpg-data-analysis" issue-term="moer-mpg-data-analysis_unit08" theme="github-light" crossorigin="anonymous" async> </script>

