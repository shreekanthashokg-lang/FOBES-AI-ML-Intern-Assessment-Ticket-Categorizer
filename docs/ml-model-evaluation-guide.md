# Ticket Categorizer: Machine Learning Model Evaluation Guide

## Overview

The Ticket Categorizer is a multiclass NLP classification system that categorizes support tickets into:

- BILLING
- TECHNICAL
- HR
- GENERAL

The project uses:

- Text preprocessing
- TF-IDF feature extraction
- Multinomial Naive Bayes classification
- Confidence-based human review
- Keyword-based priority detection

This guide explains model evaluation metrics, dataset limitations, and recommended improvements.

## 1. Dataset Overview

The project description reports a custom synthetic dataset containing 80 support tickets.

| Category | Tickets |
|---|---|
| BILLING | 20 |
| TECHNICAL | 20 |
| HR | 20 |
| GENERAL | 20 |
| Total | 80 |

The dataset is balanced across four categories.

However, a balanced dataset does not automatically guarantee reliable model generalization.

## 2. Train/Test Split

The project uses a stratified split.

| Dataset Portion | Tickets |
|---|---|
| Training | 60 |
| Testing | 20 |
| Total | 80 |

Stratification helps preserve category proportions.

With four equally represented categories, a 20-ticket stratified test set contains approximately five examples per category.

## 3. Reported Model Accuracy

The project reports:

Accuracy: 75%

Test Samples: 20

Correct Predictions: 15

Incorrect Predictions: 5

Accuracy is calculated as:

Accuracy = Correct Predictions / Total Predictions

Accuracy = 15 / 20 = 0.75

Therefore:

Accuracy = 75%

This is a prototype evaluation result, not a production performance guarantee.

## 4. Precision

Precision measures how many predictions assigned to a particular category were correct.

Precision = TP / (TP + FP)

Where:

- TP = True Positives
- FP = False Positives

Precision is useful when incorrect ticket assignments are costly.

## 5. Recall

Recall measures how many actual tickets belonging to a category were correctly identified.

Recall = TP / (TP + FN)

Where:

- TP = True Positives
- FN = False Negatives

Recall is useful when missing tickets belonging to an important category creates operational problems.

## 6. F1-Score

F1-score combines precision and recall.

F1 = 2 × Precision × Recall / (Precision + Recall)

F1 is useful when both false positives and false negatives matter.

## 7. Classification Report

A classification report typically includes:

- Precision
- Recall
- F1-score
- Support

Support represents the number of actual examples belonging to each category.

The report helps identify category-specific weaknesses that overall accuracy may hide.

## 8. Confusion Matrix

A confusion matrix compares actual categories with predicted categories.

It helps identify which ticket categories are frequently confused.

The project description identifies confusion between BILLING and HR.

Potential reasons include:

- Similar request-oriented language
- Short ticket descriptions
- Limited category-specific vocabulary
- Small training dataset

The actual confusion matrix should be consulted before making detailed performance claims.

## 9. Small Dataset Limitations

The test set contains only 20 examples.

Each individual prediction represents:

1 / 20 = 5 percentage points

Therefore, a single additional incorrect prediction can reduce accuracy by five percentage points.

This makes the reported accuracy sensitive to individual examples.

## 10. Stratified K-Fold Cross-Validation

Stratified K-fold cross-validation divides the dataset into multiple folds while approximately preserving category proportions.

Example:

Five-fold cross-validation

1. Divide the dataset into five stratified folds.
2. Train on four folds.
3. Evaluate on the remaining fold.
4. Repeat until each fold has been used for evaluation.
5. Summarize the evaluation scores.

Cross-validation provides a broader view of model performance than one train/test split.

It does not replace evaluation on a representative independent test dataset.

## 11. Data Leakage Prevention

Feature extraction must be fitted only on training data within each evaluation split.

Recommended approach:

1. Split the dataset.
2. Fit TF-IDF using training data.
3. Train the classifier.
4. Transform test data using the fitted vectorizer.
5. Evaluate predictions.

During cross-validation, TF-IDF should be fitted separately within each training fold.

A scikit-learn Pipeline can help enforce this process.

## 12. Model Comparison

Potential baseline models include:

- Multinomial Naive Bayes
- Logistic Regression
- Linear Support Vector Classifier

Models should be evaluated using consistent data splits and metrics.

Recommended comparison factors include:

- Accuracy
- Macro F1-score
- Weighted F1-score
- Per-category recall
- Training time
- Prediction time

These comparisons are future experiments, not completed results.

## 13. Confidence Evaluation

The Ticket Categorizer uses a 60% confidence threshold.

Predictions below the threshold require human review.

Future evaluation should measure:

- Automatic assignment rate
- Accuracy among automatically assigned tickets
- Human review rate
- Errors among high-confidence predictions
- Probability calibration

Classification accuracy alone does not establish whether the confidence threshold is appropriate.

## 14. Reproducibility

Recommended reproducibility practices include:

- Fixed random seeds
- Dataset version tracking
- Dependency version tracking
- Saved model configurations
- Documented train/test splits
- Preserved evaluation outputs

## 15. Future Improvements

Recommended improvements include:

- Larger datasets
- Stratified cross-validation
- Model comparison
- Hyperparameter tuning
- Confidence calibration
- Error analysis
- Automated regression testing
- Independent test-set evaluation

## Conclusion

The Ticket Categorizer demonstrates a functional NLP classification pipeline with a reported 75% test accuracy.

However, the small synthetic dataset limits the strength of conclusions about real-world performance.

Cross-validation, additional labeled examples, model comparison, and confidence evaluation can support more reliable future development.
