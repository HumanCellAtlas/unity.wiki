# Overview
Unity is a benchmarking system that allows user-supplied scientific analyses to be assessed against a reference scientific analysis using a custom benchmarking script. A reference analysis chain together a scientific analysis WDL and a benchmarking analysis WDL via an 'orchestration' WDL that calls each analysis WDL in series. Administrators add reference analysis so that users can benchmark new scientific analyses against a fixed reference scientific analysis. 

In order to add a new reference analysis, an administrator will to have the following prerequisites already completed and ready for use:

## Scientific Analysis
This is the reference scientific analysis that users will be comparing their own analysis against.  It must be added to the FireCloud Methods Repository, and be publicly visible.  There is no restriction on the kind of analysis that can be added, provided it will run with the benchmarking analysis.

Provide the Scientific Analysis WDL information in the following format:  
\<FireCloud namespace\>/\<Method name\>/\<Snapshot ID\>

User-supplied analyses are expected to accept the same inputs and generate the same outputs as the reference scientific analysis.

## Benchmark Analysis
This is the analysis that performs the comparison between the reference scientific analysis and the user-supplied scientific analysis.  It must be added to the FireCloud Methods Repository, and be publicly visible.  It must accept as one of the inputs the output from an existing run of the reference scientific analysis (as the benchmark data set), and then accept the corresponding output from the user-supplied scientific analysis.  There are no requirements on the kind of comparison/benchmarking performed, provided it outputs a report or QC matrix that can be understood by the user.

Provide the Benchmark Analysis WDL information in the following format:  
\<FireCloud namespace\>/\<Method name\>/\<Snapshot ID\>

## Orchestration WDL
This is the WDL that the Unity user submits (to FireCloud via Unity) to benchmark their scientific analysis against the reference scientific analysis.  The orchestration WDL must be added to the FireCloud Methods Repository, and be publicly visible.  The orchestration WDL should call the scientific analysis, and relate the outputs of the scientific analysis as inputs to the benchmarking analysis along and provide the outputs from the reference scientific analysis to use as the reference analysis data.  Provided that the reference scientific analysis and the user-supplied scientific analysis have identical input parameters, Unity will be able to substitute the user-supplied scientific analysis in this WDL with the reference scientific analysis, and then pipe the outputs to the benchmarking analysis.

Provide the Orchestration WDL information in the following format:  
\<FireCloud namespace\>/\<Method name\>/\<Snapshot ID\>

## Method Configuration for Orchestration WDL
The configuration for the Orchestration method must be stored inside the FireCloud workspace.  This configuration will have links to the existing output(s) from a previous run of the reference analysis, and any other files that are required by either the reference or benchmarking analysis.

## FireCloud Workspace 
This workspace is where the configuration for the orchestration WDL will be saved, along with any necessary input/outputs files required by any of the aforementioned analyses.  This workspace should be visible to the Unity Google service account by granting writer access on either the workspace or billing project. The Unity Google service account can be found under Admin Control Panel -> Other Actions -> Unity Project Owner.