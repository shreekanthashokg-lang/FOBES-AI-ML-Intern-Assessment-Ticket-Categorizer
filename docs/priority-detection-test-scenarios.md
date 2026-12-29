# Ticket Categorizer: Priority Detection Test Scenarios

## Overview

The Ticket Categorizer uses keyword-based priority detection to classify support tickets into:

- URGENT
- NORMAL

Priority detection operates independently from the machine learning category classifier.

This document defines test scenarios, expected behavior, known limitations, and recommended improvements.

## 1. Current Priority Detection Approach

The project description identifies urgent keywords such as:

- urgent
- critical
- down
- crashed
- failure
- failed
- error 500
- not working
- outage
- production down

If an urgent indicator is detected, the system may classify the ticket as URGENT.

Otherwise, the ticket is classified as NORMAL.

## 2. Active Incident Test Cases

### Test Case 1: Production Server Outage

Input:
"The production server is down and customers cannot access the application."

Expected Priority:
URGENT

Reason:
The ticket describes an active production outage.

### Test Case 2: Critical Application Failure

Input:
"URGENT: The application crashed and users cannot log in."

Expected Priority:
URGENT

Reason:
The ticket describes a critical service failure.

### Test Case 3: Payment Processing Failure

Input:
"Payment processing has failed for all customers."

Expected Priority:
URGENT

Reason:
The ticket describes a potentially widespread payment failure.

### Test Case 4: General Information Request

Input:
"Please provide information about your subscription plans."

Expected Priority:
NORMAL

Reason:
The ticket does not describe an active critical incident.

### Test Case 5: Employee Information Update

Input:
"I would like to update my employee contact information."

Expected Priority:
NORMAL

Reason:
The request does not indicate immediate operational impact.

## 3. Historical Incident Test Cases

### Test Case 6: Resolved Server Outage

Input:
"The server was down yesterday, but it is working now."

Desired Priority:
NORMAL

Reason:
The incident is described as resolved.

Current Limitation:
A simple keyword-based detector may incorrectly classify the ticket as URGENT.

### Test Case 7: Historical Payment Failure

Input:
"Last month, a payment failed. I need a copy of the transaction record."

Desired Priority:
NORMAL

Reason:
The request concerns a historical transaction rather than an active outage.

Current Limitation:
The word "failed" may trigger an urgent classification.

## 4. Negation Test Cases

### Test Case 8: No Current Outage

Input:
"The website is not down. I only need account information."

Desired Priority:
NORMAL

Reason:
The ticket explicitly states that no outage is occurring.

Current Limitation:
Keyword matching may detect "down" without understanding negation.

### Test Case 9: No Critical Error

Input:
"There is no critical error. I want to update my profile."

Desired Priority:
NORMAL

Reason:
The ticket negates the existence of a critical error.

Current Limitation:
The word "critical" may incorrectly trigger urgency.

## 5. False-Positive Scenarios

A false positive occurs when a NORMAL ticket is incorrectly classified as URGENT.

Examples include:

- Historical incidents
- Resolved issues
- Negated urgency statements
- General questions containing urgent keywords
- Quoted error messages without current impact

False positives may increase unnecessary support escalations.

## 6. False-Negative Scenarios

A false negative occurs when an urgent ticket is incorrectly classified as NORMAL.

Example:

"Customers are unable to complete purchases across the entire platform."

Desired Priority:
URGENT

Potential Limitation:
The sentence may not contain a configured urgent keyword.

False negatives may delay important support responses.

## 7. Category and Priority Independence

Ticket category and priority represent different classification objectives.

Example:

Ticket:
"The production server is down."

Category:
TECHNICAL

Priority:
URGENT

Another example:

Ticket:
"Please explain the latest subscription charges."

Category:
BILLING

Priority:
NORMAL

A ticket's category should not automatically determine its priority.

## 8. Recommended Testing Strategy

Priority detection should be evaluated using:

- Positive test cases
- Negative test cases
- Boundary cases
- Historical incident examples
- Negation examples
- Mixed-context examples
- Regression tests

The test dataset should include both urgent and normal tickets.

## 9. Recommended Future Improvements

Potential enhancements include:

### Context-Aware Rules

Consider whether an incident is active, historical, or resolved.

### Negation Handling

Recognize phrases such as:

- not down
- no outage
- no critical error
- already resolved

### Dedicated Priority Classifier

Train a separate machine learning model to classify:

- URGENT
- NORMAL

### Human Review

Escalate ambiguous or high-impact tickets for human assessment.

### Priority Monitoring

Track false positives, false negatives, and escalation outcomes.

## 10. Implementation Considerations

Future changes should:

- Preserve existing category classification behavior.
- Keep priority detection logically separate.
- Avoid silently changing ticket-routing policies.
- Include automated regression tests.
- Document any new urgency rules.
- Evaluate changes against labeled priority examples.

## 11. Testing Status

This document defines proposed test scenarios and expected behavior.

It does not establish that these tests have been executed or that all desired behaviors are currently implemented.

## Conclusion

Reliable priority detection requires more than identifying urgent keywords.

Historical context, negation, and operational impact should be considered when improving the Ticket Categorizer.

These documented scenarios provide a foundation for future automated testing and context-aware priority classification.
