# Overview

The purpose of this is to provide the metrics for the validation and acceptance testing of the system designed. Additionally, this will describe how to collect and evaluate each metrics, why each metrics are selected, and what the effect of the metric on the overall project quality.

This document includes
* [Metrics Overview](#Metrics-Overview)
* [Metrics Lifecycle](#Metrics-Lifecycle)
* [Types of Software Testing Metrics](#Types-of-Software-Testing-Metrics)
* [Testing Metrics](#Testing-Metrics)
  * [Manual Testing Metrics](#Manual-Testing-Metrics)
  * [Performance Testing Metrics](#Performance-Testing-Metrics)
  * [Automation Testing Metrics](#Automation-Testing-Metrics)
  * [Common Metrics](#Common-Metrics)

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

-----------

**Test Execution Summary**

This metric is used to provide statistical measurement of the test cases with respect to the status. The status can be

* Pass
* Fail and reason for failure
* Unable to Test with reason

For example,

![TES Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/tes.png)

------------

**Test Case Coverage**

This metric is used to track the progress of the testing process. This measures the test cases executed versus the test cases left pending.

><img src="https://render.githubusercontent.com/render/math?math=TCC=(TotalNumberofExecutedTestCases/TotalNumberofTestCasesPlannedtobeExecuted)*100">

For example,

![TCC Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/tcc.png)

------------

**Defect Acceptance (DA)**

This metric is used to determine the number of valid defects versus the total number of defects identified.

><img src="https://render.githubusercontent.com/render/math?math=DA=(NumberofValidDefects/TotalNumberofDefects)*100">

Similar to TCP, one can use this data and draw conclusion based on trend. For example,

![DA Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/da.png)

------------

**Defect Rejection (DR)**

This metric is just the opposite of DA. It measures the number if rejected defects versus the total number of defects identified.

><img src="https://render.githubusercontent.com/render/math?math=DR=(NumberofRejectedDefects/TotalNumberofDefects)*100">

Similar to DA, one can use this data and draw conclusion based on trend. For example,

![DR Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/dr.png)

------------

**Bad Fix Defect**

This metric measures the percentage of defects that results to a new defect. It determines the efficacy of the defect resolution process.

><img src="https://render.githubusercontent.com/render/math?math=BFD=(NumberofBadFixDefects/TotalNumberofValidDefects)*100">

We can also use this data to draw conclusion.

![BFD Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/bfd.png)

------------

**Test Execution Productivity (TEP)**

This metric is used to measure the test execution productivity which can provide a more conclusive result with further analysis.

><img src="https://render.githubusercontent.com/render/math?math=TEP=[(TotalNumberofTestCasesExecuted*Te)/EffortsSpent]*8">

Where

><img src="https://render.githubusercontent.com/render/math?math=Te=BaseTestCase+[T(0.33)*0.33]+[T(0.66)*0.66]+[T(1)*1]">

><img src="https://render.githubusercontent.com/render/math?math=T(1)=numberoftestcasesretestedwith71to100percentoftotaltestcasesteps">

><img src="https://render.githubusercontent.com/render/math?math=T(0.66)=numberoftestcasesretestedwith41to70percentoftotaltestcasesteps">

><img src="https://render.githubusercontent.com/render/math?math=T(0.33)=numberoftestcasesretestedwith1to40percentoftotaltestcasesteps">

![TEP Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/tep.png)

--------------

**Test Efficiency (TE)**

This metric determines the team’s efficiency in detecting defects. This can also determine the defects missed during the testing phase and was left undetected until after the application’s release.

><img src="https://render.githubusercontent.com/render/math?math=TE=[NumberofValidDefectsIdentifiedDuringTesting/(No.ofValidDefectsIdentifiedDuringTesting+No.ofValidDefectsIdentifiedafterRelease)]*100">

![TE Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/te.png)

---------------

**Defect Severity Index (DSI)**

This metric measures the quality of the product.

><img src="https://render.githubusercontent.com/render/math?math=DSI=[sum(SeverityIndex*NumberofValidDefectsforthisSeverity)]/TotalNumberofValidDefects">

Severity index will be measured from 1 to 4, 1 being the low severity and 4 being critical. There can also be two parts of DSI:

* DSI for All Status Defects – determines the product quality under test.
* DSI for Open Status Defects – determines the product quality at the time of release

-------------

### Performance Testing Metrics

**Performance Scripting Productivity (PSP)**

This metric measures the performance test script’s scripting productivity where one can draw conclusion based on trend as well.

><img src="https://render.githubusercontent.com/render/math?math=PSP=[sum(OperationsPerformed)]/EffortsSpent(hours)">

Where Operations Performed is:

* Number of click
* Number of input parameter
* Number of correlation parameter

For example,

Operations Performed | Total
---------------------|------
Number of Clicks | 14
Number of Input Parameters | 5
Number of Correlation Parameters | 5
Total Operations Performed | 24

><img src="https://render.githubusercontent.com/render/math?math=PSP=24operations/10hours">

><img src="https://render.githubusercontent.com/render/math?math=PSP=2.4operations/hour">

![PSP Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/psp.png)

-------------

**Performance Execution Summary**

This metric is used to provide statistical measurement of the test cases conducted with status with respect to the difference types of performance testing. The different types of performance testing can be:

* Peak volume test
* Endurance or soak test
* Breakpoint or stress test
* Failover test

![PES Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/pes.png)

---------------

**Performance Test Efficiency (PTE)**

This metric measures the quality of the performance testing team in terms of meeting the requirements. This can be used for further improvement.

><img src="https://render.githubusercontent.com/render/math?math=PTE=[(Req.MetduringPT-Req.NotMetafterSignoffofPT)/Req.MetduringPT]*100">

Some of the requirements in performance testing are as follows:

* Average response time
* Transactions per second
* Server stability
* Max user load

-------------------

**Performance Severity Index (PSI)**

This metric measures the quality of the product based on performance criteria.

><img src="https://render.githubusercontent.com/render/math?math=PSI=[sum(SeverityIndex*NumberofRequirementsNotMetforthisSeverity)]/TotalNumberofRequirementsNotMet">

Severity index will be measured from 1 to 4, 1 being the low severity and 4 being the critical.

-----------------

### Automation Testing Metrics

**Automation Scripting Productivity (ASP)**

This metric measures the automation test script’s scripting productivity where one can draw conclusion based on trend as well.

><img src="https://render.githubusercontent.com/render/math?math=ASP=[sum(OperationsPerformed)]/EffortsSpent(hours)">

Where Operations Performed is:

* Number of click
* Number of input parameter
* Number of check point added

For example,

Operations Performed | Total
---------------------|-------
Number of Clicks | 10
Number of Input Parameters | 5
Number of Checkpoint Added | 8
Total Operations Performed | 23

><img src="https://render.githubusercontent.com/render/math?math=ASP=23operations/10hours">

><img src="https://render.githubusercontent.com/render/math?math=ASP=2.3operations/hour">

![ASP Trend](https://github.com/maryoohhh/NibbleBytes/blob/main/images/asp.png)

-------------

**Automation Test Execution Productivity (AEP)**

This metric is used to measure the automated test execution productivity which can provide a more conclusive result with further analysis. This is similar to the manual TEP

><img src="https://render.githubusercontent.com/render/math?math=AEP=[(TotalNumberofAutomatedTestCasesExecuted*ATe)/EffortsSpent]*8">

Where

><img src="https://render.githubusercontent.com/render/math?math=ATe=BaseTestCase+[T(0.33)*0.33]+[T(0.66)*0.66]+[T(1)*1]">

><img src="https://render.githubusercontent.com/render/math?math=T(1)=numberoftestcasesretestedwith71to100percentoftotaltestcasesteps">

><img src="https://render.githubusercontent.com/render/math?math=T(0.66)=numberoftestcasesretestedwith41to70percentoftotaltestcasesteps">

><img src="https://render.githubusercontent.com/render/math?math=T(0.33)=numberoftestcasesretestedwith1to40percentoftotaltestcasesteps">

---------------

**Automation Coverage**

This metric measures the percentage of manual test cases versus automated.

><img src="https://render.githubusercontent.com/render/math?math=AC=(TotalNumberofAutomatedTestCases/TotalnumberofManualTestCases)*100">

---------------

### Common Metrics

**Effort Variance (EV)**

This metric measures the variance of the estimated effort.

><img src="https://render.githubusercontent.com/render/math?math=EV=[(ActualEffort-EstimatedEffort)/EstimatedEfforts]*100">

-----------------

**Scope Change (SC)**

This metric measures the stability of the scope of testing.

><img src="https://render.githubusercontent.com/render/math?math=EV=[(ActualEffort-EstimatedEffort)/EstimatedEfforts]*100">

Where

Scope | Total scope
------|-------------
If scope increases | total scope = previous scope + new scope
If scope decreases | total scope = previous scope - new scope
