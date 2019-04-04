# Reference Analysis requirements

A submission-ready reference analysis must be in a FireCloud workspace (aka. reference workspace) that has:
1. __reference scientific analysis WDL__ public in FireCloud
    * used to check that pipelines brought to Unity for benchmarking against this WDL are using the same inputs and generating the same outputs.	
1. __reference scientific analysis output__ in the reference workspace Google bucket
    * The analysis WDL must be the WDL that was used to generate the reference scientific analysis output. Please note that the reference scientific analysis WDL is not run while in Unity.
1. __benchmarking WDL__ public in FireCloud
    * that accepts as input:
      * reference scientific analysis output from the workspace google bucket
      * analysis results from a separate analysis pipeline that generates results in the same format as the original reference scientific analysis
    * Output from the benchmarking WDL should include a machine-readable file that contains the key metrics used to compare analysis results. 
1. __orchestration WDL__ public in FireCloud
    * Defines all inputs that will be immutable for all analysis runs (input data set, reference data files, docker image, key analysis type parameters that should not change)
    * Has import statements for the public reference scientific analysis and benchmarking WDLs
    * calls the reference scientific analysis WDL followed by the benchmarking WDL
    * maps the output from the scientific analysis WDL to be the non-reference input data set for the benchmarking WDL
1. __orchestration WDL configuration__ that has successfully been used in FireCloud
    * Sets all input values that will be immutable for all analysis runs (input data set, reference data files, docker image, key analysis type parameters that should not change)
