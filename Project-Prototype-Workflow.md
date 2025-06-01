# Project Prototyping Workflow

This project was first prototyped in Jupyter Notebooks and Google Colab Notebooks. The code for the Jupyter notebooks and Colab notebooks are available in the `laptop_notebooks_branch` and `colab_notebooks_branch` respectively.

**_This page describes the workflow that we followed while prototyping our model. Later this same workflow was implemented in modular code structure with minor changes but the steps remained the same.:_**


## 1. Data Preparation and Understanding

### 1.1. Collect and Label Data
- **Fabric Images**:
  - Classes: cotton, corduroy, denim, linen and wool. (_Initially we had kept these categories_)
- **Data Augmentation**:
  - Apply augmentation techniques (e.g., rotations, flips).
  - Important: Keep track of original images and their augmented versions to assign group labels.

### 1.2. Assign Group Labels
- **Grouping Variable**:
  - Assign a unique group ID to each original image and its augmented versions.
  - **Purpose**: Prevent data leakage by ensuring images from the same group are not split between training and validation/test sets.

---

## 2. Feature Extraction

- **Techniques**:
  - Canny edge detection.
  - Local Binary Pattern (LBP).
  - Gabor filters. 

---

## 3. Initial Data Splitting

### 3.1. Split Data into Training and Test Sets
- Use **GroupShuffleSplit**:
  - Split data while keeping groups intact.

- **Why GroupShuffleSplit?**
  - GroupShuffleSplit ensured that images from the same group (original image and its augmented versions) are not split between the training and test sets _preventing data leakage_ and providing _reliable performance estimation_ .
  - Data Leakage: When original images are augmented (e.g., by rotating, flipping), the augmented images retain key characteristics of the original. If an original image is placed in the training set and its augmented version is placed in the test set, the model could "learn" from the original image and perform better on the augmented one in the test set. This would artificially inflate performance, leading to data leakage.
  - Group Integrity: By assigning a unique group ID to the original image and its augmented versions and then using GroupShuffleSplit ensures that all images in a group stay together. This maintains the integrity of the groups, ensuring a fair split between training and test sets.
  - Reliable Performance Estimation: Since no group appears in both the training and test sets, the model is evaluated on truly unseen data, leading to a more reliable and realistic estimate of its performance.

- **Outcome**:
  - 80% training data, 20% test data.
  - No groups overlap between training and test sets.

---



## 4. Nested Cross-Validation Setup

### 4.1. Define Outer Cross-Validation Loop
- Use **GroupKFold** to split training data into outer folds for model evaluation.

---

## 5. Outer Loop: Model Evaluation

### 5.1. Split Training Data into Outer Training and Validation Folds
- Split indices for outer training and validation folds using **GroupKFold**.
- Grouped K-Fold  ensures that the data is split into K subsets (folds), where all members(images) of the same group stay in the same fold (either training or validation).

---

## 6. Inner Loop: Hyperparameter Tuning

### 6.1. Define Inner Cross-Validation Loop
- Use **GroupKFold** for hyperparameter tuning within the outer training fold.

### 6.2. Create Pipelines Including Preprocessing and Classifier
- Create pipelines for **SVM** and **Random Forest** separately.
- **Preprocessing Steps**:
  - Scaling (e.g., StandardScaler).
  - PCA (number of components as a hyperparameter).

### 6.3. Define Hyperparameter Grid
- For **PCA**: `pca__n_components`
- For **SVM**: parameters like `C`, `kernel`, and `gamma`.
- For **Random Forest**: parameters like `n_estimators`, `max_depth`, and `min_samples_split`.

### 6.4. Perform Grid Search with Cross-Validation for Hyperparameter Tuning
- Use **GridSearchCV** to tune hyperparameters and select the best model based on inner cross-validation.

---

## 7. Model Evaluation on Outer Validation Fold

### 7.1. Evaluate Best Model from Grid Search on Outer Validation Fold
- Use the best model from grid search to predict and evaluate performance on the outer validation fold.
- **Record Results**:
  - Store validation accuracy and best hyperparameters.

### 7.2. Repeat Steps 5-7 for Each Outer Fold
- **Purpose**: Obtain a robust estimate of model performance and prevent hyperparameter tuning from biasing evaluation.

---

## 8. Model Selection

### 8.1. Analyze Cross-Validation Results
- For both **SVM** and **Random Forest**:
  - Compare average validation accuracies across outer folds.
  - Consider variability (standard deviation) in performance.

### 8.2. Select Best Model and Hyperparameters
- **Criteria**:
  - Higher average validation accuracy.
  - Consistency across folds.

---

## 9. Final Model Training on Entire Training Data

### 9.1. Fit Preprocessing Steps and Classifier
- Use selected hyperparameters for both preprocessing (e.g., number of PCA components) and classifier.

### 9.2. Create Pipeline with Best Hyperparameters
- Fit the final pipeline on the entire training data.

---

## 10. Evaluate Final Model on Test Set

### 10.1. Predict on Test Data
- Use the final pipeline to predict on test data.

### 10.2. Compute Performance Metrics
- Compute performance metrics such as accuracy and classification report to obtain an unbiased estimate of model performance on unseen data.

---

## 11. Preventing Data Leakage Throughout the Workflow

### 11.1. Data Splitting
- **Groups Kept Intact**:
  - At each splitting stage, ensure that images from the same group are not split between training and validation/test sets.

### 11.2. Preprocessing Within Pipelines
- **Pipeline Usage**:
  - Preprocessing steps (e.g., scaling, PCA) are included in pipelines to ensure they are fitted only on training data within each fold.

### 11.3. Cross-Validation Splits
- **Group-Aware Cross-Validation**:
  - Use **GroupKFold** and provide groups to prevent data leakage.

---

This workflow ensures robustness by preventing data leakage, optimizing hyperparameters through nested cross-validation, and using well-structured pipelines to manage preprocessing and classification tasks.






