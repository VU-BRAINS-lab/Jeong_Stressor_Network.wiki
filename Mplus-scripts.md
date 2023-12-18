# Structural Equation Modeling (SEM): Associations between Environmental Stressor factors & Network Metrics
* In Mplus, use the [corresponding variable name].inp to run SEM and analyze the associations between environmental stressor factors and network metrics. 
  * Load the subject data from the .dat file
  * Specifies variable names in the .dat file in the correct order
  * Specifies which variables will be used in the analyses
  * Specifies which variables are categorical
  * Specifies notation for missing variables
  * Applies post-stratification weights to account for the stratification of the samples in data collection sites
  * Specifies ID variable
  * Accounts for clustering within families
  * Specifies the analysis estimator, iterations, and type
    * NOTE: If Mplus returns with an error stating that the minimum coverage was not met, edit a line into this section saying COVERAGE = 0.00001
  * Runs a bifactor analysis with environmental stressor variables
  * Runs SEM models according to the following formula:
  Network/Task/Threshold/Metric = general environmental stressor + family dynamics + interpersonal support + neighborhood SES deprivation + urbanity + sex + age + race/ethnicity + MRI Coils + psychopathology factors
* Use R script [link] to run FDR to correct for multiple tests of Shen networks