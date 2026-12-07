---
title: "Example: Exploring a Temperature Time Series"
toc: true
toc_label: In this example
header:
  image: "/assets/images/teaser/air_temperature.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics)'
---

We use hourly air temperature at DWD station 03164, Cölbe. Follow the [dates and times example]({{ site.baseurl }}/unit09/unit09-01a_datetime.html) to read the station timestamps. By the end of this page, you will have a checked monthly temperature series for forecasting.

<span id="a-first-look-at-the-time-series"></span>
<span id="auto-correlation"></span>

## Download the data

Save <a href="{{ site.baseurl }}/assets/data/time-series/stundenwerte_TU_03164_20060701_20251231_hist.zip" download>Cölbe hourly temperature (ZIP)</a> in `Data/`. The unchanged DWD archive includes station metadata; [source notes]({{ site.baseurl }}/assets/data/time-series/source.txt) describe the course copies. We use observations through 2022, so the example has a fixed end date.

The ZIP contains the hourly measurements and several metadata files. The code looks for the one measurement file for station 03164, reads it, and parses the `MESS_DATUM` column as UTC. Run it from your project folder.


``` r
archive <- "Data/stundenwerte_TU_03164_20060701_20251231_hist.zip"
data_file <- grep("^produkt_tu_stunde_.*_03164\\.txt$",
                  unzip(archive, list = TRUE)$Name, value = TRUE)
stopifnot(length(data_file) == 1)
unzip(archive, files = data_file, exdir = "Data/dwd")
dwd <- read.table(file.path("Data/dwd", data_file), header = TRUE, sep = ";")
dwd$DATUM <- as.POSIXct(as.character(dwd$MESS_DATUM),
                       format = "%Y%m%d%H", tz = "UTC")
```

## Keep the hourly calendar

DWD uses `-999` to mark missing measurements, and some hours have no row at all. First check that each recorded timestamp is valid and unique. Then use `seq()` to list every expected hour and `merge()` from Unit 04 to match observations by time. With `all.x = TRUE`, the result keeps every hour in the calendar. Replace the DWD missing codes with `NA` as well.


``` r
stopifnot(!anyNA(dwd$DATUM), !anyDuplicated(dwd$DATUM))
calendar <- data.frame(DATUM = seq(
  as.POSIXct("2006-07-01", tz = "UTC"),
  as.POSIXct("2022-12-31 23:00:00", tz = "UTC"), by = "hour"))
dwd <- merge(calendar, dwd, by = "DATUM", all.x = TRUE, sort = TRUE)
dwd$TT_TU[dwd$TT_TU == -999 & !is.na(dwd$TT_TU)] <- NA_real_
dwd$RF_TU[dwd$RF_TU == -999 & !is.na(dwd$RF_TU)] <- NA_real_
colSums(is.na(dwd[c("TT_TU", "RF_TU")]))
```

```
## TT_TU RF_TU
##   853   927
```

`TT_TU` is air temperature and `RF_TU` is relative humidity. We find 853 missing temperature values and 927 missing humidity values. From here on, only the temperature column is needed.


``` r
plot(dwd$DATUM, dwd$TT_TU, type = "l",
     xlab = "Date", ylab = "Air temperature (°C)")
```

<div class="figure">
<img src="{{ site.baseurl }}/assets/images/rmd_images/e09-02/unnamed-chunk-3-1.png" alt="Hourly temperatures show a repeating annual cycle and gaps where observations are missing."  />
<p class="caption">Hourly air temperature at Cölbe from July 2006 to December 2022.</p>
</div>

The temperature line breaks at missing observations.

**Take home:** Keep a row for every hour. If 10:00 is missing, 09:00 and 11:00 are still two hours apart.

## Autocorrelation at hourly lags

On the [introductory page]({{ site.baseurl }}/unit09/unit09-01_predict_time_series.html#time-series-data), a lag of 24 compared temperatures one day apart. Here `acf()` estimates autocorrelation for lags up to 100 hours. `na.action = na.pass` preserves the missing positions and uses available pairs at each lag.


``` r
acf(dwd$TT_TU, lag.max = 100, na.action = na.pass,
    xlab = "Lag (hours)", main = "Hourly temperature autocorrelation")
```

<div class="figure">
<img src="{{ site.baseurl }}/assets/images/rmd_images/e09-02/unnamed-chunk-4-1.png" alt="Autocorrelation remains positive across the hours shown, with repeating rises roughly one day apart."  />
<p class="caption">Hourly temperature autocorrelation at Cölbe from July 2006 to December 2022.</p>
</div>

Look for repeating rises about 24 hours apart. They reflect temperatures tending to be similar at the same time of day. The dashed lines give approximate reference limits for an uncorrelated series. Here we use the plot to describe a pattern.

**Take home:** The hourly plot helps you see the daily cycle. To examine the annual cycle, first build a monthly series and check its coverage.

## Check monthly coverage before averaging

A monthly mean based on a short warm spell need not describe the whole month. For this teaching example, use a simple conservative rule: **a monthly mean is available only when every expected hourly temperature is observed**. This is our teaching rule, not a claim about DWD's official monthly processing.

`mean()` returns `NA` when any input is missing. Do not add `na.rm = TRUE` here: that would quietly average an incomplete month. Count valid and expected hours to make the reason visible.


``` r
month <- format(dwd$DATUM, "%Y%m", tz = "UTC")
tam <- aggregate(dwd$TT_TU, by = list(Date = month), FUN = mean)
names(tam)[2] <- "Ta"
valid <- aggregate(!is.na(dwd$TT_TU), by = list(Date = month), FUN = sum)
coverage <- data.frame(Date = valid$Date, Valid_hours = valid$x,
                       Expected_hours = as.integer(table(month)))
coverage[coverage$Valid_hours < coverage$Expected_hours, ]
```

```
##       Date Valid_hours Expected_hours
## 1   200607         743            744
## 37  200907         743            744
## 157 201907         574            744
## 158 201908         254            744
## 171 202009         583            720
## 182 202108         690            744
```

August 2019, for example, has only 254 of 744 hourly temperatures. Its monthly value must remain missing under this rule. No missing temperature is replaced by zero or an invented value.


``` r
write.table(tam, "tam.txt", sep = ";", row.names = FALSE, na = "NA")
```

The saved file keeps all 198 months from July 2006 to December 2022, including `NA` for incomplete months. A prepared <a href="{{ site.baseurl }}/assets/data/time-series/tam.txt" download>tam.txt</a> is available; save it beside `.Rproj` to match the following examples. The optional [preparation script]({{ site.baseurl }}/assets/data/time-series/prepare-tam.R) reproduces it from the ZIP.

## Use a continuous complete period

The forecasting and decomposition examples use **January 2010–December 2018**, a block of 108 consecutive complete months. Select it by its recorded dates and check that all expected months are present. For forecasting, we will fit on **2010–2016** and compare predictions with **2017–2018**.


``` r
tam_example <- tam[tam$Date >= "201001" & tam$Date <= "201812", ]
expected_months <- format(seq(as.Date("2010-01-01"),
                             as.Date("2018-12-01"), by = "month"), "%Y%m")
stopifnot(identical(as.character(tam_example$Date), expected_months),
          !anyNA(tam_example$Ta))
```


``` r
tam_training <- tam_example[tam_example$Date <= "201612", ]
acf(tam_training$Ta, lag.max = 24, xlab = "Lag (months)",
    main = "Monthly temperature autocorrelation, 2010–2016")
```

<div class="figure">
<img src="{{ site.baseurl }}/assets/images/rmd_images/e09-02/unnamed-chunk-8-1.png" alt="Monthly training-data autocorrelation is negative at six months and positive at twelve months."  />
<p class="caption">Monthly temperature autocorrelation at Cölbe in 2010–2016.</p>
</div>

Temperatures tend to be similar in the same month of successive years and different six months apart. That pattern is already visible in the training years, the observations we would have had before making a forecast.

**Take home:** Use the training years to look for patterns that can inform your model. Keep the later years for [comparing forecasts]({{ site.baseurl }}/unit09/unit09-03_arima.html).
