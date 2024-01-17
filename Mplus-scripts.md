# Structural Equation Modeling (SEM): Associations between Environmental Stressor factors & Network Metrics
* In Mplus, use the [corresponding variable name.inp](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network) to run SEM and analyze the associations between environmental stressor factors and network metrics. Examples are provided for average shortest path metric during resting condition at threshold 10 for bifactor modeling [Rest10_ASP_Bifactor_fixed.inp](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/Rest10_ASP_Bifactor_fixed.inp) and second-order modeling [Rest10_ASP_SecondOrder_General_fixed.inp](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/Rest10_ASP_SecondOrder_General_fixed.inp), [Rest10_ASP_SecondOrder_Subfactors_fixed.inp](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/Rest10_ASP_SecondOrder_Subfactors_fixed.inp)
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
  * Runs a hierarchical model analysis with environmental stressor variables
  * Regress covariates out of environmental stressor (latent) variables 
  * Runs SEM models according to the following formula:
     * Bifactor modeling: Network/Task/Threshold/Metric = general environmental stressor + family dynamics + interpersonal support + neighborhood SES deprivation + urbanity + sex + age + race/ethnicity + MRI Coils + psychopathology factors
     * Second-order modeling, general factor: Network/Task/Threshold/Metric = general environmental stressor + sex + age + race/ethnicity + MRI Coils + psychopathology factors
     * Second-order modeling, subfactors: Network/Task/Threshold/Metric = family dynamics + interpersonal support + neighborhood SES deprivation + urbanity + sex + age + race/ethnicity + MRI Coils + psychopathology factors

* Use R script [FDR_ShenNetwork_Corrections_Bifactor.R](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/FDR_ShenNetwork_Corrections_Bifactor.R) to run FDR to correct for multiple tests of Shen networks for bifactor results and [FDR_ShenNetwork_Corrections_SecondOrder_General.R](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/FDR_ShenNetwork_Corrections_SecondOrder_General.R) and [FDR_ShenNetwork_Corrections_SecondOrder_Subfactors.R](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/FDR_ShenNetwork_Corrections_SecondOrder_Subfactors.R) for second-order results.

# Structural Equation Modeling (SEM): Associations between Environmental Stressor factors & Task Performance
* In Mplus, use [BehavioralAnalysis_Bifactor_fixed.inp](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/BehavioralAnalysis_Bifactor_fixed.inp), [BehavioralAnalysis_SecondOrder_General_fixed.inp](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/BehavioralAnalysis_SecondOrder_General_fixed.inp), and [BehavioralAnalysis_SecondOrder_Subfactors_fixed.inp](https://github.com/VU-BRAINS-lab/Jeong_Stressor_Network/blob/main/BehavioralAnalysis_SecondOrder_Subfactors_fixed.inp) to run SEM and analyze the associations between environmental stressor factors and task performance.
  * Load the subject data from the .dat file
  * Specifies variable names in the .dat file in the correct order
  * Specifies which variables will be used in the analyses
  * Specifies which variables are categorical
  * Specifies notation for missing variables
  * Applies post-stratification weights to account for the stratification of the samples in data collection sites
  * Specifies ID variable
  * Accounts for clustering within families
  * Specifies the analysis estimator, iterations, and type
  * Runs a hierarchical model analysis with environmental stressor variables
  * Regress covariates out of environmental stressor (latent) variables 
  * Runs SEM models according to the following formula:
     * Bifactor modeling: task performance index = general environmental stressor + family dynamics + interpersonal support + neighborhood SES deprivation + urbanity + sex + age + race/ethnicity + psychopathology factors
     * Second-order modeling, general factor: task performance index = general environmental stressor + sex + age + race/ethnicity + psychopathology factors
     * Second-order modeling, subfactors: task performance index = family dynamics + interpersonal support + neighborhood SES deprivation + urbanity + sex + age + race/ethnicity + psychopathology factors
* Use R to run FDR correction
  > p.adjust([obtained p values from Mplus output for all task performance indices], methods="fdr")