# Introduction
Back in 2017, a set of physics task types was defined in order to be tracked by our condor monitoring tools. The categories were:

physics task types: ["GENSIM", "GEN", "DIGI", "RECO", "DIGIRECO", "MINIAOD"]

and defined at the monit level in the [Github Monit Commit](https://github.com/dmwm/cms-htcondor-es/commit/305830da3029e78dfaff467f18ef221617494282).

and the current code can be seen in:

https://github.com/dmwm/cms-htcondor-es/blob/3aac5110fe4a195b23e704d6ce5ddbdf5ec2b30a/src/htcondor_es/convert_to_json.py#L1019-L1059

The logic above is based on the`WMAgent_RequestName` and `WMAgent_SubTaskName` classads attributes. This logic has unfortunately not aged well  and we have found a series of issues:

- Misidentification of types: Since this is a string parsing based logic, when strings are updated, the logic gets outdated.
- New types not recognized: New types like NANOAOD has not been added to this logic
- No stepChain support: The workflow system is able to run many physics steps within the same job in stepChain workflows. Hence, a single job could be "GEN,SIM,DIGI,RECO,MINIAAOD,NANOAOD", but this is not supported by the logic above.

Hence, the motivation to use a different source to characterize these physics task types and the root source of the physics types produced lies within the cmsDriver command line arguments.

The following wiki documents how to characterize a physics job task type, based on the cmsDriver command line arguments used to produce such production/processing job.

## cmsDriver command line arguments structure


Related issues:
[11711](https://github.com/dmwm/WMCore/issues/11711)
