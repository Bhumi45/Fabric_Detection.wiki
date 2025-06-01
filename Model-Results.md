# Evaluating Model Performance

The classification report of our final Random Forest model trained on the full training data is given below.<br>


```
              precision    recall  f1-score   support

    corduroy       0.97      0.77      0.86      1095
    denim          0.80      0.98      0.88      1045

    accuracy                           0.87      2140
   macro avg       0.89      0.87      0.87      2140
weighted avg       0.89      0.87      0.87      2140
```


From the provided classification report, we can draw several insights regarding the model’s performance on distinguishing between the two classes: **corduroy** and **denim**.

### Class-wise Performance:

#### 1. **Corduroy**:
- **Precision (0.97)**: The model is very precise when it predicts corduroy, meaning that 97% of the predicted corduroy samples are truly corduroy. This high precision indicates the model makes very few false positive errors for this class.
- **Recall (0.77)**: The recall is somewhat lower at 77%, meaning the model correctly identifies 77% of the actual corduroy samples, but misses 23% of them (false negatives).
- **F1-Score (0.86)**: The F1-score, which balances precision and recall, is 0.86 for corduroy, indicating a fairly balanced performance but somewhat limited by the lower recall.

#### 2. **Denim**:
- **Precision (0.80)**: The precision for denim is lower at 80%, meaning that out of all predicted denim samples, 20% are actually corduroy (false positives).
- **Recall (0.98)**: The recall for denim is excellent at 98%, meaning that almost all actual denim samples are correctly identified by the model.
- **F1-Score (0.88)**: The F1-score is 0.88, indicating strong overall performance for this class with slightly better balance compared to corduroy due to its high recall.

### Overall Model Performance:
- **Accuracy (0.87)**: The overall accuracy of 87% means that the model correctly classifies 87% of all samples across both classes.
  
### Average Metrics:
- **Macro Average**:
   - **Precision (0.89), Recall (0.87), F1-score (0.87)**: The macro average treats both classes equally, regardless of class imbalance. The average precision, recall, and F1-scores are in the high 80s, suggesting that the model performs fairly well across both classes, although there's a noticeable difference in how well it handles each class.
   
- **Weighted Average**:
   - The weighted average accounts for the number of instances in each class (support). Since the support is almost equal for both classes (1095 for corduroy and 1045 for denim), the weighted average values are quite similar to the macro average values. It confirms the model performs similarly across both classes.

### Imbalance Observation:
- The model is slightly better at identifying **denim** than **corduroy**, as indicated by the higher recall for denim (0.98 vs. 0.77 for corduroy). This suggests that the model is more cautious when predicting corduroy, leading to higher precision but lower recall for this class.




