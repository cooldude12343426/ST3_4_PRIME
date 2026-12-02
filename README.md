# ST3_4_PRIME
Predictive Biomarker Graphical Approach
# URL
https://github.com/AstraZeneca/r-package-prime
# Description/Abstract 
The PRIME (Predictive Biomarker Graphical Approach) method [1] can be used to identify a predictive biomarker and suggest a cut-off. The predicted lines from the model which includes treatment effect, biomarker effect, the interaction between treatment and biomarker, and prognostic factors showed whether a predictive biomarker exists by visualising the relationship between the endpoint and the biomarker by treatment [2]. The PRIME method uses the coefficients from the model with interaction to estimate the predicted risk. The predicted risk will be marginalised over the prognostic factors to estimate a predicted risk of the feature by treatment. When the treatment lines cross this will indicate a potential predictive feature and suggest a cut-off where the lines cross as the treatment benefit will change for the population at that feature value or cut-off. A p-value of the interaction term between the feature and treatment can also be used to confirm statistical significance of the feature being predictive.
# Authors
Xiaowen Tian, Gina D'Angelo
# Reference
D'Angelo G, Tian X, Deng C, Zhou X. Predictive Biomarker Graphical Approach (PRIME) for Precision Medicine. Pharm Stat. 2026 May-Jun;25(3):e70094. doi: 10.1002/pst.70094. PMID: 42050979.
