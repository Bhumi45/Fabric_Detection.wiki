## Problem with normal hyperparameter optimization techniques(RandomizedSearchCV & GridSearchCV) without nested cross validation
1. **Cross-Validation Process**
- Single Level of Cross-Validation:
   - Both tools perform hyperparameter tuning and model evaluation using the same cross-validation procedure.
   - The data is split into k folds, and for each hyperparameter combination, the model is trained and evaluated across these folds.
- Process Flow:
   - For each hyperparameter combination:
      -  For each fold:
           - Train the model on k-1 folds.
	   - Evaluate the model on the remaining fold (validation set).
      - Compute average performance across all folds.
   - Select the hyperparameters with the best average performance.

2. **Potential Issues**
- Optimistic Performance Estimates:
   - Since the same data is used for both hyperparameter tuning and performance estimation, the reported performance may be optimistically biased.
   - The model may overfit to the validation folds used during cross-validation.
- No Separate Test Set:
   - Without an additional hold-out test set, the performance metrics may not accurately reflect how the model will perform on new, unseen data.


## The Solution: **Nested Cross Validation**
We have performed nested cross validation to perform hyperparameter tuning and model evaluation simultaneously,
to avoid data leakage and provides an unbiased estimate of the model's generalization performance.

**In nested cross-validation, there are two loops**:
1. **Outer Loop (Model Evaluation Loop)**:
- Splits the data into training and validation sets to evaluate the performance of the model.
- This loop assesses how well the model generalizes to unseen data.
2. **Inner Loop (Hyperparameter Tuning Loop)**:
- Within the training data from the outer loop, further splits are made to tune hyperparameters.
- This loop finds the best hyperparameters without biasing the model evaluation.

**Important Note**: <br>
- Our project contains **grouped data**. Augmented images from an original image form a single group ( original image + augmented images).<br>
- Grouped Data requires that splitting at any part of the loop (outer or inner loop) requires that images belonging to the same group go either to the training fold or to the validation fold.<br>
- If images from the same group are present in both the training and validation fold, this leads to **data leakage**. **Data leakage allows the model tolearn specific patterns from that group and achieve an artificially high accuracy, since the images in the validation set would be very similar to those in the training set.**


## Nested Cross Validation step by step

#### Step 1: Data Splitting
- **Initial Split:**
  - Use `GroupShuffleSplit` to split your data into training and test sets, ensuring that images from the same group are not split between the two. (_We could have simply done `train_test_split` if our data was not grouped_)
  - **Purpose:** Hold out the test set for final evaluation after all model training and hyperparameter tuning are complete.

#### Step 2: Outer Cross-Validation Loop (Model Evaluation Loop)
- **Purpose:** Assess the generalization performance of the model.
- **Method:**
  - Use `GroupKFold` to split the training data into multiple folds. (_We could have simply done KFold if our data was not grouped_)
  - Each fold consists of a training fold and a validation fold.
  - **Groups:** Ensure that images from the same group are not split between the training and validation folds.

For each fold in the outer loop:

1. **Split Data:**
   - **Training Fold:** Used to train the model and tune hyperparameters.
   - **Validation Fold:** Used to evaluate the model's performance.
2. Proceed to the **Inner Loop (Hyperparameter Tuning)** using only the Training Fold from this outer fold.

#### Step 3: Inner Cross-Validation Loop (Hyperparameter Tuning Loop)
- **Purpose:** Find the best hyperparameters for the model without biasing the evaluation.
- **Method:**
  - Use another `GroupKFold` or other cross-validation strategy on the training fold from the outer loop.
    (_We could have simply done KFold if our data was not grouped_)
  - **Important:** Groups should be preserved to prevent data leakage.

Within the inner loop:

1. **Further Split the Training Fold:**
   - **Inner Training Fold:** Used to train the model.
   - **Inner Validation Fold:** Used to evaluate hyperparameter settings.
2. **Hyperparameter Tuning:**
   - Try different combinations of hyperparameters.
   - For each combination:
     - Fit the model on the inner training fold.
     - Evaluate it on the inner validation fold.
   - Select the hyperparameters that yield the best performance on average across the inner folds.
3. **Result:**
   - Best hyperparameters found without using the outer validation fold.

#### Step 4: Model Training and Evaluation in the Outer Loop

1. **Train the Model with Best Hyperparameters:**
   - Fit the model using the best hyperparameters on the entire training fold from the outer loop.
2. **Evaluate on the Outer Validation Fold:**
   - Use the trained model to predict labels for the validation fold.
   - Record the performance metrics (e.g., accuracy, precision, recall).
3. **Record Results:**
   - Store the performance metrics and the best hyperparameters for this outer fold.

#### Step 5: Repeat Steps for All Outer Folds
- **Purpose:** Ensure that the model evaluation is robust and generalizes well.
- **Outcome:** You get performance metrics for each outer fold.


#### Step 6: Train the final best model selected from the outer loop on the whole training data.

#### Step 7: Evaluate this model on the test set from Step 1 to evaluate the model.


## Feature Engineering Pipeline

When applying nested cross validation feature engineering pipeline needs to be applied in a way that does not lead to data leakage.

#### 1. Outer Loop Iteration:
- **Data Split:**
  - Outer Training Data
  - Outer Validation Data
- **Inner Loop for Hyperparameter Tuning:**
  - Within Outer Training Data
  - **Pipeline Used:** Yes, includes preprocessing and classifier.
  - **Preprocessing Fitted On:** Inner training folds only.
  - **Hyperparameters Tuned:** Both preprocessing and classifier hyperparameters.
- **After Inner Loop:**
  - Best Hyperparameters Selected

#### 2. Model Training and Evaluation in Outer Loop:
- **Pipeline with Best Hyperparameters:**
  - **Preprocessing Steps:** Now have fixed hyperparameters (e.g., number of PCA components).
- **Fit Pipeline on Outer Training Data:**
  - **Preprocessing Fitted On:** Entire outer training data.
- **Evaluate on Outer Validation Data:**
  - **Preprocessing Applied To:** Outer validation data (transformation only, no fitting).
- **Record Performance Metrics**


#### 3. Final Model Training & Evluation on Test Data from Step 1
- **Pipeline with Best Hyperparameters:**
  - **Preprocessing Steps:** Now have fixed hyperparameters (e.g., number of PCA components).
- **Fit Pipeline on the whole Training Data:**
  - **Preprocessing Fitted On:** The whole Training Data.
- **Evaluate on Test Data:**
  - **Preprocessing Applied To:**Test data (transformation only, no fitting).
- **Record Performance Metrics** 




