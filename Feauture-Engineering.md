# Feature Engineering

In this project we have used the following feature engineering techniques:
- Principal Component Analysis(PCA)
- Standardization


## Principal Component Analysis

- In the initial stage, the feature size was 49612 and the total number of samples was 17780. We needed to reduce the feature size to train our models efficiently with our limited compute. We decide to go with Principal Component Analysis to perform dimensionality reduction and still capture the important features.
- In the later stages, when we decided to go only with corduroy and denim the sample size was reduced to 7175 but the feature size remained the same. So we still needed dimensionality reduction.


## Standardization

There are two reasons behind using Standardization:

1. Principal Component Analysis
- PCA works by identifying the directions (principal components) that capture the most variance in the data. If the features are on different scales, features with larger scales will dominate the variance and influence the principal components disproportionately.
- Standardization (also called z-score normalization) ensures that all features contribute equally to the analysis. It does this by centering the data around zero and scaling it so that each feature has a unit variance.
- This way, PCA will treat all features as equally important, allowing it to capture meaningful patterns based on their relationships, not their magnitudes.

2. Support Vector Machines:
- SVM works by finding a hyperplane that best separates the classes of data. The distances between data points and the hyperplane are critical in determining the support vectors. If features have different scales, those with larger magnitudes will disproportionately influence the distance calculation, potentially distorting the decision boundary.
- Standardizing the data ensures that each feature contributes equally to the model, regardless of its original scale. This leads to more consistent and reliable results, where the SVM focuses on the structure and relationships between features, rather than their raw magnitudes.






