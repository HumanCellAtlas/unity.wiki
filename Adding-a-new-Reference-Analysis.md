# Overview
Reference analyses are analyses that administrators can add to Unity that users can then benchmark their own analyses against.  This is made possible through Unity (and the underlying FireCloud API) by chaining together an analysis and a benchmarking script via an 'orchestration' analysis that calls each analysis in series.

In order to add a new reference analysis to Unity, an administrator will to have the following prerequisites already completed and ready for use.

## Reference Analysis
This is the analysis that users will be comparing their own analyses against.  It must be added to the FireCloud Methods Repository, and be publicly visible.  There is no restriction on the kind of analysis that can be added, provided it will run with the benchmarking analysis.
## Benchmark Analysis
This is the analysis that actually performs the comparison between the reference analysis and the user-supplied analysis.  It must be added to the FireCloud Methods Repository, and be publicly visible.  At a minimum, it must accept as one of the inputs the output from an existing run of the reference analysis (as the control), and then the corresponding output from a new submission of the user-supplied analysis.  There are no requirements on the kind of comparison/benchmarking performed, provided it outputs a report or QC matrix that can be understood by the user.
## Orchestration WDL
This is the WDL that will actually be submitted by the user benchmarking their analysis against the reference.  It must be added to the FireCloud Methods Repository, and be publicly visible.  The orchestration WDL should call the user-supplied analysis, and then pipe the outputs to the benchmarking analysis along with the outputs from the reference analysis.  Provided that the reference analysis and the user-supplied analysis have identical input parameters, Unity will be able to substitute the user-supplied analysis in this WDL with the reference analysis, and then pipe the outputs to the benchmarking analysis.
## Orchestration configuration
This configuration matches with the orchestration WDL, and must be stored inside the FireCloud workspace.  This configuration will have links to the existing output(s) from a previous run of the reference analysis, and any other files that are required by either the reference or benchmarking analysis.
## FireCloud Workspace
This workspace is where the configuration for the orchestration WDL will be saved, along with any necessary input/outputs files required by any of the aforementioned analyses.  This workspace should be placed inside a billing project that is owned by the Google service account that is configured in the installation of Unity to which it is paired.