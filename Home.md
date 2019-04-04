# Welcome to Unity

Unity is a benchmarking system that allows user-supplied scientific analyses to be assessed against a reference scientific analysis using a custom benchmarking script. Reference analyses use an orchestration WDL to chain together a scientific analysis WDL and a benchmarking analysis WDL. Curators add reference analyses so that Unity users can benchmark new scientific analyses against a fixed reference scientific analysis.

![](./images/unity_overview.svg)

## Reference Scientific Analysis

Curator-provided scientific analysis that users will be comparing their own analysis against. 

## Unity User's Scientific Analysis

User-supplied analyses are expected to accept the same inputs and generate the same outputs as the reference scientific analysis.

## Benchmarking Analysis

The analysis that performs the comparison between the reference scientific analysis output and the user-supplied scientific analysis output.

## Orchestration WDL
Provided that the reference scientific analysis and the user-supplied scientific analysis have identical input parameters, Unity substitutes the reference scientific analysis in the curator-supplied orchestration WDL with the user-supplied scientific analysis, the output is then fed into  to the benchmarking analysis for comparison.

### Contact
To contact the Unity team, please send an email to [unity@broadinstitute.org](mailto:unity@broadinstitute.org).