---
title: "Unmarked Assignment: Precipitation Forecast"
toc: true
toc_label: In this worksheet
header:
  image: "/assets/images/teaser/air_temperature.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics)'
---

<span id="things-you-need-for-this-worksheet"></span>

Forecast monthly precipitation at Cölbe. Use the `forecast` package from the [temperature example]({{ site.baseurl }}/unit09/unit09-03_arima.html#what-an-arima-model-describes).

<span id="dwd-station-3164-coelbe"></span>

## Prepare monthly totals

Save the <a href="{{ site.baseurl }}/assets/data/time-series/stundenwerte_RR_03164_20060701_20251231_hist.zip" download>Cölbe hourly precipitation ZIP</a> in `Data/`. Open the `produkt_rr_stunde_` measurement file, read `MESS_DATUM` in UTC and select **January 2010–December 2019**. [Data source notes]({{ site.baseurl }}/assets/data/time-series/source.txt).

Use the [calendar check from the temperature example]({{ site.baseurl }}/unit09/unit09-02_time_series.html#check-monthly-coverage-before-averaging). Check that each expected hour occurs once and that `R1` is nonnegative. Treat `-999` as missing. Sum the hourly `R1` values in millimeters for each complete month and record `NA` for any incomplete month. You should get **120 complete monthly totals**, with **744 valid hours** in January 2010. Resolve any coverage problems before fitting.

## Predicting precipitation

Fit on **2010–2017** and forecast the **24 months of 2018–2019**. Use monthly frequency 12 and `forecast::Arima(..., method = "CSS-ML")`. The grid has one row for each of the **2,916 combinations**. The capital letters are the three seasonal orders.

```r
grid <- expand.grid(p = 0:5, d = 0:2, q = 0:5, P = 0:2, D = 0:2, Q = 0:2)
```

### Try a few settings first

Use the first row to produce [24 forecasts]({{ site.baseurl }}/unit09/unit09-03_arima.html#predict-the-held-out-period) and calculate one RMSE in millimeters. Then test how your code handles a [failed fit]({{ site.baseurl }}/unit09/unit09-03_arima.html#check-one-successful-and-one-failed-fit). Keep every row of the full grid, with its convergence status and any warnings or errors. Score only converged fits with 24 finite forecasts and report how many fits you excluded.

Allow about an hour for the grid. Save the finished table with `saveRDS()`. To knit again using those results, set `eval = FALSE` in the grid chunk and use `readRDS()` in the next chunk. Rerun the grid if you change the data or fitting settings.

### Compare and report your forecasts

Report the orders, AIC and RMSE of the candidate with the lowest RMSE. Fit `forecast::auto.arima()` on the same training period and calculate its RMSE on the same 24 months. Plot each forecast with the observed totals and write one sentence comparing their performance.

**Take home:** Use RMSE to choose a model. The same 24 months give you a selection score for the grid winner. They are the full evaluation period for this assignment.

## Submit your work

Commit and push your Rmd and rendered HTML to your course repository.
