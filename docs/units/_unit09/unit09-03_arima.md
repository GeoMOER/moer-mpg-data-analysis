---
title: "Example: Forecasting with ARIMA"
toc: true
toc_label: In this example
header:
  image: "/assets/images/teaser/air_temperature.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics)'
---

Can an ARIMA model predict monthly temperatures better than the usual temperature for that month? We will compare both approaches on the same two years. For a forecast, use the observations available before the first month you want to predict.

We use the complete **January 2010–December 2018** temperature period established on the [previous page]({{ site.baseurl }}/unit09/unit09-02_time_series.html). Save <a href="{{ site.baseurl }}/assets/data/time-series/tam.txt" download>tam.txt</a> beside your `.Rproj` file. The full file includes incomplete months as `NA`; we select the documented complete period by date.

<span id="auto-regressive-and-moving-average-models-for-predicting-time-series"></span>
<span id="auto-regressive-models-ar"></span>
<span id="auto-regressive-integrated-moving-average-models-arima"></span>
<span id="finding-the-right-parameters-for-arima"></span>
<span id="finding-the-right-parameters-for-arima-with-the-autoarima-function"></span>

## Prepare a monthly series


``` r
tam <- read.table("tam.txt", header = TRUE, sep = ";")
tam <- tam[tam$Date >= 201001 & tam$Date <= 201812, ]
expected <- format(seq(as.Date("2010-01-01"), as.Date("2018-12-01"),
                       by = "month"), "%Y%m")
stopifnot(identical(as.character(tam$Date), expected), !anyNA(tam$Ta))
tam_ts <- ts(tam$Ta, start = c(2010, 1), frequency = 12)
```

`ts()` turns the checked values into a regularly spaced time series. Give it the starting year and month and use `frequency = 12` for twelve observations per year. Check the original dates first because `ts()` assigns a time to each value by its position.

## What an ARIMA model describes

**ARIMA** stands for **autoregressive integrated moving average**. An autoregressive term uses earlier values, and a moving-average term uses earlier prediction errors from the model. The integrated part refers to **differencing**, which subtracts an earlier value so the model can work with changes.

The ordinary ARIMA settings are:

| Setting | Meaning |
|---|---|
| `p` | Number of earlier values used in autoregressive terms, after any differencing. |
| `d` | Number of ordinary differences. With `d = 1`, model this month's value minus last month's value. |
| `q` | Number of earlier errors used in moving-average terms. |

A seasonal model adds settings `P`, `D` and `Q` for the same three ideas at seasonal lags. In this example the seasonal period is 12 months. A seasonal autoregressive term with `P = 1` uses the value one year earlier, and `D = 1` subtracts that value.

Install **forecast** once if needed, then load it:


``` r
# install.packages("forecast")
library(forecast)
```

## Fit one model before comparing many

Use **2010–2016** to fit the model. Save **2017–2018** as validation data to compare forecasts. `window()` selects part of the monthly series by its year and month. Start with one ordinary and one seasonal autoregressive term. In both sets of orders, the zeros turn off differencing and moving-average terms.


``` r
training <- window(tam_ts, end = c(2016, 12))
validation <- window(tam_ts, start = c(2017, 1))
model <- Arima(training, order = c(1, 0, 0),
               seasonal = list(order = c(1, 0, 0), period = 12),
               method = "CSS-ML")
model
```

```
## Series: training
## ARIMA(1,0,0)(1,0,0)[12] with non-zero mean
##
## Coefficients:
##          ar1    sar1    mean
##       0.3692  0.8669  9.1534
## s.e.  0.1432  0.0607  1.9144
##
## sigma^2 = 6.456:  log likelihood = -204.42
## AIC=416.84   AICc=417.35   BIC=426.57
```

Read this output in two steps. The first line with `ARIMA(1,0,0)(1,0,0)[12]` confirms the settings. The coefficients `ar1` and `sar1` are the fitted terms at one month and one year. AIC is the fit statistic introduced in [Unit 7]({{ site.baseurl }}/unit07/unit07-02_variable_selection.html#which-measure-answers-which-question). To compare forecasts, calculate their errors in degrees Celsius over the same later months.

## Predict the held-out period

`h = 24` requests 24 months after the training period. The forecast origin is the last training month; the horizon is how far ahead we predict.


``` r
prediction <- forecast(model, h = 24)
plot(prediction, ylab = "Air temperature (°C)")
lines(validation, col = "red")
legend("topleft", "Held-out observations", col = "red", lty = 1, bty = "n")
```

<div class="figure">
<img src="{{ site.baseurl }}/assets/images/rmd_images/e09-03/unnamed-chunk-4-1.png" alt="The forecast follows the annual temperature cycle. The red observations sometimes depart from the blue forecast."  />
<p class="caption">Monthly air temperature forecast for Cölbe in 2017–2018.</p>
</div>

The vertical distance between the blue forecast and red observation shows the forecast error for that month. The shading gives the prediction intervals.


``` r
predicted <- as.numeric(prediction$mean)
rmse <- sqrt(mean((as.numeric(validation) - predicted)^2))
rmse
```

```
## [1] 2.644675
```

The **root mean squared error (RMSE)** summarizes the 24 forecast errors in degrees Celsius. This model scores about **2.64 °C**. Use that number as a point of comparison for the next two forecasts.

## Use the usual temperature for each month

The [training data show an annual cycle]({{ site.baseurl }}/unit09/unit09-02_time_series.html#use-a-continuous-complete-period). As a simple reference forecast, use the average January temperature from 2010–2016 for each January in 2017–2018. Do the same for February through December.

`cycle()` gives the month number for each value in our monthly series. Like `aggregate()` in the previous example, `tapply()` applies a function to groups. Here it gives one training mean for each calendar month. Look up the mean for each validation month and calculate its RMSE.


``` r
month_means <- tapply(training, cycle(training), mean)
reference <- month_means[cycle(validation)]
reference_rmse <- sqrt(mean((as.numeric(validation) - reference)^2))
```

## Compare with automatic selection

`auto.arima()` searches for a model using the same training series. Compare all three forecasts over the same 24 months.


``` r
automatic <- auto.arima(training, seasonal = TRUE)
automatic_prediction <- forecast(automatic, h = 24)
automatic_rmse <- sqrt(mean((as.numeric(validation) -
                              as.numeric(automatic_prediction$mean))^2))
data.frame(Model = c("Monthly training means", "Specified ARIMA", "Automatic ARIMA"),
           Held_out_RMSE = round(c(reference_rmse, rmse, automatic_rmse), 2))
```

```
##                    Model Held_out_RMSE
## 1 Monthly training means          1.95
## 2        Specified ARIMA          2.64
## 3        Automatic ARIMA          2.12
```

For 2017–2018, the simple monthly means give the closest predictions on average by RMSE. The automatic ARIMA improves on our first candidate, but it does not beat the monthly means in this example.

**Take home:** Compare models with a simple forecast using the same training and validation periods. If you also use those errors to choose a model, report them as selection scores. A final assessment would use another period that you kept out of model selection.

## Check one successful and one failed fit

The first fit succeeded. A convergence code of `0` means the fitting routine found a solution. Check this before judging a candidate by its forecast.


``` r
model$code
```

```
## [1] 0
```

In the precipitation assignment, you will try many settings. Some combinations return an error. On the same temperature training series, the following candidate produced a fitting error in this example. `try()` keeps the error as a result so R can move on, and `inherits()` checks whether that result is an error.


``` r
attempt <- try(
  Arima(training, order = c(5, 0, 4), method = "CSS-ML"),
  silent = TRUE
)

if (inherits(attempt, "try-error")) {
  cat(as.character(attempt))
} else {
  print(attempt$code)
}
```

```
## Error in stats::arima(x = x, order = order, seasonal = seasonal, include.mean = include.mean,  :
##   non-stationary AR part from CSS
```

Read the last line of the message. In this run the fitting routine stopped because its starting autoregressive model was unstable. Results can vary with the software version. For each combination, keep its settings and any error or warning in the results table. If fitting fails or gives a nonzero convergence code, leave the RMSE missing and move to the next row. Only calculate RMSE when you have a finite forecast for every validation month.

**Take home:** Test this workflow on a few combinations before running [the full precipitation grid]({{ site.baseurl }}/unit09/unit09-04_assignment.html#predicting-precipitation). A failed fit is a result you can record.
