# Ticket Categorizer: Confidence-Based Human Review

## Overview

The Ticket Categorizer is an NLP-based machine learning system designed to classify incoming support tickets into four categories:

- BILLING
- TECHNICAL
- HR
- GENERAL

The system uses TF-IDF feature extraction and Multinomial Naive Bayes for multiclass text classification.

To reduce unreliable automatic routing, the project includes a confidence-based human review mechanism.

## 1. Prediction Confidence

Multinomial Naive Bayes produces estimated probabilities for each supported category.

Example:

| Category | Predicted Probability |
|---|---|
| BILLING | 0.78 |
| TECHNICAL | 0.12 |
| HR | 0.06 |
| GENERAL | 0.04 |

The predicted category is BILLING because it has the highest estimated probability.

Prediction confidence is:

78%

However, model probabilities are not necessarily calibrated estimates of real-world correctness.

## 2. Confidence Threshold

The current project uses a confidence threshold of 60%.

The documented decision rules are:

- Confidence >= 60%: AUTO-ASSIGNED
- Confidence < 60%: NEEDS HUMAN REVIEW

The threshold is a prototype design choice.

It has not been established as an optimal production threshold.

## 3. Automatic Assignment

Example:

Ticket:
"I was charged twice for my subscription."

Predicted Category:
BILLING

Confidence:
85%

Decision:
AUTO-ASSIGNED

The confidence exceeds the configured threshold.

## 4. Human Review

Example:

Ticket:
"I need help with my account."

Predicted Category:
BILLING

Confidence:
48%

Decision:
NEEDS HUMAN REVIEW

The ticket contains insufficient context for reliable automatic assignment.

A human reviewer should examine the ticket before final routing.

## 5. Ambiguous Ticket Handling

Ambiguous tickets may contain vocabulary shared across multiple categories.

Examples:

- "I need help with my account."
- "Please resolve my request."
- "I am having an issue with my service."
- "Can someone assist me?"

Such tickets may require additional information.

## 6. Empty Ticket Handling

The project description specifies safe handling of empty or missing ticket text.

Expected behavior includes:

- Avoid application crashes.
- Identify missing ticket content.
- Avoid automatic assignment.
- Request human review or additional information.

## 7. Confidence Calibration

A predicted probability of 80% does not automatically mean the prediction will be correct 80% of the time.

Calibration should be evaluated using suitable validation data.

Potential evaluation methods include:

- Reliability diagrams
- Brier score
- Log loss
- Calibration curves

## 8. Threshold Optimization

Different thresholds produce different automation and review workloads.

Example thresholds:

| Threshold | Expected Tradeoff |
|---|---|
| 50% | More automatic assignments |
| 60% | Current prototype threshold |
| 70% | More human reviews |
| 80% | More conservative automation |

These are qualitative expectations, not measured experimental results.

A suitable threshold should be selected using validation data and operational requirements.

## 9. Human-in-the-Loop Benefits

Human review helps:

- Prevent uncertain automatic routing.
- Handle ambiguous tickets.
- Correct classification errors.
- Collect feedback.
- Improve future training datasets.

## 10. Future Improvements

Recommended enhancements include:

- Confidence calibration
- Threshold optimization
- Human review dashboards
- Reviewer feedback collection
- Model monitoring
- Automated regression testing
- Category-specific confidence thresholds

These are proposed improvements, not existing features.

## Conclusion

Confidence-based human review is an important safety mechanism in the Ticket Categorizer.

The system combines automated classification with human oversight to support more reliable ticket routing.

The current 60% threshold provides a simple prototype decision rule that can be evaluated and improved using additional validation data.
