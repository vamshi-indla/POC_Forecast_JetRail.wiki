
## Problem Statement

Unicorn Investors are considering making an investment in a new form of transportation - JetRail. JetRail uses Jet propulsion technology to run rails and move people at a high speed! While JetRail has mastered the technology and they hold the patent for their product, the investment would only make sense, if they can get more than 1 Million monthly users with in next 18 months.
 
In order to help Unicorn Ventures in their decision, forecast the traffic on JetRail for the next 7 months. You are provided with traffic data of JetRail since inception in the test file.

### Data Source: https://datahack.analyticsvidhya.com/contest/mini-datahack/
### Evaluation Metric:
### Root Mean Squre Error (RMSE) is the evaluation metric for this contest
 
## Reading Time Series Data

```{r}
setwd("/Users/vamshi294/Downloads/Kaggle/R_Mini_Datahack_Forecasting")
train <- read.csv("train.csv")
str(train)

library(Hmisc)
library(xgboost)
library(SuperLearner)
library(Matrix)
library(data.table)
library(ROCR)
library(h2o)
library(h2oEnsemble)
library(DMwR)
library(mlr)

```

## Check for any missing values  
### Create Date and Time as separate variables to check, if there are any missing values

```{r}
train$Date <- format(as.Date(train$Datetime,"%d-%m-%Y"),"%d-%m-%Y") 
nrow(train) 
table(train$Date)
```

### Each day has 24 occurrences, i.e There is no missing data
### Data is captured from 25th August 2012 to 25th Sep 2014

### Plotting Time Series

Convert the data into time series and next step is to plot the data.

```{r}
traints <- ts(train$Count,frequency=365*24)
head(traints)
```

We can see from the time plot that this time series could probably be described using a multiplicative model, since the random fluctuations in the data are roughly constant in size over time.

## Decomposing Time Series - Nonseasonal data

Decomposing a time series means separating it into its constituent components, which are usually a trend component and an irregular component, and if it is a seasonal time series, a seasonal component.

```{r}
library("TTR")
trainSMA <- SMA(traints,n=24*7*2*2)
plot.ts(trainSMA)
```

When Simple Moving average of monthly data is used, i.e 24*7*4, time series got smoothed.
Looking at the plot, there is an absolute trend in the time series


## Decomposing Time Series - seasonal data

To estimate the trend component and seasonal component of a seasonal time series that can be described using an additive model, we can use the “decompose()” function in R. This function estimates the trend, seasonal, and irregular components of a time series that can be described using an additive model.

The function “decompose()” returns a list object as its result, where the estimates of the seasonal component, trend component, and irregular component are stored in named elements of that list objects, called “seasonal”, “trend”, and “random” respectively.

```{r} 
traindecomposeadd <- decompose(traints,type="additive")
plot(traindecomposeadd)
```

Seasonality is distorted at 2 instances in the data.
It suggests that the model might be following multiplicative.

```{r}
traindecomposemul <- decompose(traints,type="multiplicative")
plot(traindecomposemul)
```

plot(traints - traindecomposemul$seasonality)
# Randomness decreased with time. Trend still continues with a magnifying factor.

# Forecasts using Exponential Smoothing
trainforecast <- HoltWinters(traints)
trainforecast
plot(trainforecast)

Smoothing parameters:
 alpha: 0.6430421
 beta : 0
 gamma: 0.1831402


#  Looking at the smoothing parameters, trend is not found, whereas seasonality exists
trainforecast$SSE

library(forecast)
trainforecasts2 <- forecast.HoltWinters(trainforecast, h=24)
trainforecasts2
plot.forecast(trainforecasts2)

References
http://a-little-book-of-r-for-time-series.readthedocs.io/en/latest/src/timeseries.html
