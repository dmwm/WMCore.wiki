# WM payload timings on different workflow types

[The following github issue](https://github.com/dmwm/WMCore/issues/11604) added some time metrics at the payload level. This wiki presents work on reading these metrics in different workflows, in order to address: https://github.com/dmwm/WMCore/issues/11746

## Some timing related definitions

First, let's define the metrics used from the JobArchiver reports that we use.

### WMTiming.WMTotalWallClockTime
This is the wallclock time measured from the [job wrapper](https://github.com/dmwm/WMCore/blob/a3a2b0c6b90ee374d220c2af91242a4b65048e8d/etc/submit_py3.sh#L219)
 
### Step wallclock times
Each workflow step (e.g.: cmsRun1, StageOut1, etc) in the JobArchives report has a [stopTime](https://github.com/dmwm/WMCore/blob/a3a2b0c6b90ee374d220c2af91242a4b65048e8d/src/python/WMCore/WMSpec/Steps/ExecuteMaster.py#L154) and [startTime](https://github.com/dmwm/WMCore/blob/a3a2b0c6b90ee374d220c2af91242a4b65048e8d/src/python/WMCore/WMSpec/Steps/ExecuteMaster.py#L140). We use this to measure the wallclock time spent in each step.

### cmsRun times
There are two that we use in this wiki:
- WMCMSSWSubprocess.wallClockTime: This is the wallclock time of the subprocess call in the [cmssw executor](https://github.com/dmwm/WMCore/blob/a3a2b0c6b90ee374d220c2af91242a4b65048e8d/src/python/WMCore/WMSpec/Steps/Executors/CMSSW.py#L321). The starting and stopping times are define [HERE](https://github.com/dmwm/WMCore/blob/a3a2b0c6b90ee374d220c2af91242a4b65048e8d/src/python/WMCore/WMSpec/Steps/Executors/CMSSW.py#L276-L292)
- performance.cmssw.Timing.TotalJobTime: This is also wallclock time coming from the performance metrics in FWCore. This is set [HERE](https://github.com/cms-sw/cmssw/blob/895df58e36cff1d7dc27b1bf37aee7f604adc704/FWCore/Services/plugins/Timing.cc#L555). The starting and stopping times are defined around [HERE](https://github.com/cms-sw/cmssw/blob/895df58e36cff1d7dc27b1bf37aee7f604adc704/FWCore/Services/plugins/Timing.cc#L483-L495)

## Payload timing evaluation on different workflow types
Using the reports from JobArchiver from different workflows, the metrics from above were collected and roughly studied to check for runtime efficiency.

The following efficiency values are defined for this test:

### Efficiency of SumOfAllSteps vs Wrapper (WC time)
If a workflow is composed of the following steps:

- cmsRun1
- stageOut1
- logArch1

Then, we add up the wallclock times of all these steps and compare it to the overall wallclock time from the wrapper (WMTiming.WMTotalWallClockTime). 

```
Eff_sumAllSteps_vs_wrapper = (wcTime[cmsRun1] + wcTime[stageOut1] + wcTime[logArch1]) / WMTiming.WMTotalWallClockTime * 100%
```

### Total Efficiency of cmsRuns totalJobTime vs Wrapper WC Time

This value compares the sum of all cmsRun steps TotalJobTime (performance.cmssw.Timing.TotalJobTime) compared to the overall wallclock time from the wrapper. It is useful to see how much we spend in actual data processing vs other things (stageout, log archiving, etc). 

```
Eff_AllcmsRuns_vs_wrapper = (TotalJobTime[cmsRun1] + TotalJobTime[cmsRun2] + ... ) / WMTiming.WMTotalWallClockTime * 100%
```

So, in the example above, with only a single cmsRun1 executable, we simply have:

``` 
Eff_AllcmsRuns_vs_wrapper = TotalJobTime[cmsRun1] / WMTiming.WMTotalWallClockTime * 100%
```

### Total Efficiency of cmsRuns SubProcess WC Times vs Wrapper WC Time

This value is very similar to the above one, but it uses the subprocess wallclock time of each cmsRun step, rather than the TotalJobTime that comes from the performance report.

###  Efficiency of cmsRun step TotalJobTime vs WMCMSSWSubprocess

This value compares (for a single cmsRun step) the totalJobTime vs the subprocess call wallclock time.

```
Eff_cmsRun_vs_wrapper = TotalJobTime[cmsRun1] / WMCMSSWSubprocess[cmsRun1]


### ReReco
