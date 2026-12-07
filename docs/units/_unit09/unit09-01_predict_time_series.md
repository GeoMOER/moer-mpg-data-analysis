---
toc: TRUE
title: Predict Your Temporal Data
header:
  image: "/assets/images/teaser/air_temperature.png"
  caption: 'Image: [**Environmental Informatics Marburg**](https://www.uni-marburg.de/en/fb19/disciplines/physisch/environmentalinformatics)'
---
Use weather observations from Cölbe to learn how the timing of measurements affects what you can predict.

<!--more-->

## Learning objectives
* Read station timestamps and check which hours and months are complete.
* Explain what autocorrelation tells you at an hourly or monthly time separation.
* Use earlier observations to forecast later months and compare forecasts on the same months.


## How this unit is organized

Start with [dates and times]({{ site.baseurl }}/unit09/unit09-01a_datetime.html). Use them to check the hourly calendar and calculate monthly means in the [temperature example]({{ site.baseurl }}/unit09/unit09-02_time_series.html). Then [compare temperature forecasts]({{ site.baseurl }}/unit09/unit09-03_arima.html) before applying the same workflow to [monthly precipitation]({{ site.baseurl }}/unit09/unit09-04_assignment.html).

## Time series data
The first plot shows one month of hourly temperatures in Cölbe. Notice how temperatures usually rise during the day and fall at night. Would you expect temperatures measured at the same hour on successive days to be similar?

{% include figure image_path="/assets/images/air_temperature.jpg" alt="Hourly temperatures in Cölbe in September 2012, with a rise and fall on most days." caption="Hourly air temperature at Cölbe in September 2012." %}

**Autocorrelation** measures how strongly values in the same time series are related at a given time separation. That separation is called a **lag**. With hourly observations, lag 1 compares temperatures one hour apart, and lag 24 compares temperatures at the same hour one day apart.

{% include figure image_path="/assets/images/air_temperature_auto-correlation.jpg" alt="Autocorrelation is high at one hour, falls below zero around half a day, and rises again near 24 hours." caption="Hourly temperature autocorrelation at Cölbe in September 2012." %}

The rise near lag 24 reflects the daily cycle. At roughly half a day apart, a warm afternoon can be paired with a cooler night.

**Take home:** Read the unit on the lag axis. A lag of 24 means one day here because the timestamps are one hour apart.

<!--
{% include figure image_path="/assets/images/air_temperature_partial_auto-correlation.jpg" alt="Illustration of auto correlation of time series data." %}

The above graphic shows the partial auto-correlation between the individual mean monthly air temperatures shown in the first graph.
-->

## Comments?
You can leave comments below if you have questions or remarks about any of the text or code in this unit. 
Please copy the corresponding line into your comment to make it easier to answer your question.

<script src="https://utteranc.es/client.js" repo="GeoMOER/moer-mpg-data-analysis" issue-term="moer-mpg-data-analysis_unit09" theme="github-light" crossorigin="anonymous" async> </script> 
