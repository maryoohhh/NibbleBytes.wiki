# Overview

The purpose of this is to provide the metrics for the validation and acceptance testing of the system designed. Additionally, this will describe how to collect and evaluate each metrics, why each metrics are selected, and what the effect of the metric on the overall project quality.

This document includes
* [Metrics Overview](#Metrics-Overview)
* [Metrics Lifecycle](#Metrics-Lifecycle)
* [Types of Software Testing Metrics](#Types-of-Software-Testing-Metrics)
* [Testing Metrics](#Testing-Metrics)
  * [Manual Testing Metrics](#Manual-Testing-Metrics)

## Metrics Overview

Software testing metric is quantitative measures of the quality of the application testing process previously developed. The goal of testing metrics is to improve the efficiency and effectiveness in the software testing process and to help make better decisions for further testing process by providing reliable data about the testing process.

In order for the metrics to be developed correctly, there are some factors that needs to be considered:

* Target audience
* Goal of the metric
* All relevant metrics

## Metrics Lifecycle

The metrics lifecycle is as follows:
![Metrics Lifecycle](https://github.com/maryoohhh/NibbleBytes/blob/main/images/metricslifecycle.jpg)

## Types of Software Testing Metrics

There are also different types of software testing metrics to be used. Based on the test plan developed, the following types of metrics shall be used:

* Manual testing metrics
* Performance testing metrics
* Automation testing metrics
* Common metrics

From the different types of testing metrics, we will have different metrics. This will be as follows:

![Metrics](https://github.com/maryoohhh/NibbleBytes/blob/main/images/metrics.jpg)

## Testing Metrics

### Manual Testing Metrics

**Test Case Productivity (TCP)**

This metric measures the number of test cases prepared versus the efforts invested in the process. This metric is to be used for future measurement and estimation.

><img src="https://render.githubusercontent.com/render/math?math=TCP=(NumberofTestCases)/(EffortsSpent(hours))">

For example, in unit testing, we have five different test cases developed in 10 hours, therefore

><img src="https://render.githubusercontent.com/render/math?math=TCP=5testcases/10hours">

><img src="https://render.githubusercontent.com/render/math?math=TCP=0.5testcase/hour">

One can also use this TCP value with previous releases and draw conclusions based on trend. For example,

![TCP Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/tcp.png)