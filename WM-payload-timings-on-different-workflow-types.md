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

### ReReco
