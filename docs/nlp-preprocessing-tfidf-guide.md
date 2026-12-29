# Ticket Categorizer: NLP Preprocessing and TF-IDF Feature Engineering

## Overview

The Ticket Categorizer uses Natural Language Processing (NLP) to convert support-ticket text into numerical features suitable for machine learning classification.

The documented pipeline consists of:

1. Raw ticket input
2. Text preprocessing
3. TF-IDF feature extraction
4. Multinomial Naive Bayes classification
5. Prediction confidence evaluation
6. Human review or automatic assignment

This guide explains the preprocessing and feature engineering stages.

## 1. Why Text Preprocessing Matters

Real-world support tickets may contain:

- Inconsistent capitalization
- URLs
- Punctuation
- Extra whitespace
- Informal language
- Spelling mistakes
- Abbreviations
- Missing information

Text preprocessing helps create a more consistent representation of incoming tickets.

## 2. Lowercase Conversion

Lowercase conversion reduces differences caused by capitalization.

Example:

Original:
"URGENT SERVER ERROR"

Normalized:
"urgent server error"

This helps the model treat differently capitalized versions of the same word consistently.

## 3. URL Removal

Support tickets may contain website links that are not directly relevant to classification.

Example:

Original:
"Please check https://example.com because the server is down."

After URL removal:
"Please check because the server is down."

Removing URLs can reduce irrelevant vocabulary.

However, URL information may sometimes contain useful diagnostic context.

## 4. Punctuation Handling

Punctuation may be removed during basic text normalization.

Example:

Original:
"Payment failed!!! Please help."

Normalized:
"payment failed please help"

Punctuation removal should be evaluated carefully because some symbols may carry useful meaning.

## 5. Whitespace Normalization

Text may contain repeated spaces or line breaks.

Example:

Original:
"Payment    failed     yesterday"

Normalized:
"payment failed yesterday"

Whitespace normalization helps maintain consistent text formatting.

## 6. TF-IDF Feature Extraction

TF-IDF stands for Term Frequency-Inverse Document Frequency.

It transforms text into numerical features.

TF-IDF considers:

- How frequently a term appears in a document.
- How common the term is across the document collection.

Terms that help distinguish documents can receive higher weights.

## 7. Unigram Features

Unigrams represent individual words.

Example:

"payment failed"

Possible unigram features:

- payment
- failed

Unigrams help capture important individual keywords.

## 8. Bigram Features

Bigrams represent pairs of consecutive words.

Example:

"payment failed"

Possible bigram feature:

- payment failed

Other examples include:

- server down
- login error
- refund request
- salary issue

Bigrams can capture short phrases that are more informative than individual words.

## 9. English Stopword Removal

Stopwords are frequently occurring words that may provide limited classification information.

Examples include:

- the
- is
- and
- a
- an

Removing stopwords may reduce noise.

However, stopword removal can also remove useful contextual information.

For example:

"not working"

Removing "not" may change the meaning of the phrase.

Stopword settings should therefore be evaluated against classification performance.

## 10. TF-IDF Configuration

The project description specifies:

- Unigrams
- Bigrams
- English stopword removal

Potential future parameters to evaluate include:

- ngram_range
- min_df
- max_df
- max_features
- sublinear_tf

These settings can affect vocabulary size and classification performance.

## 11. Training and Inference Consistency

The same preprocessing and TF-IDF transformation must be applied during training and prediction.

A recommended approach is to save the complete preprocessing and classification pipeline.

This helps prevent inconsistencies between training and inference.

## 12. Data Leakage Prevention

TF-IDF vocabulary and document-frequency statistics should be learned only from training data.

The recommended evaluation process is:

1. Split the dataset into training and testing subsets.
2. Fit the TF-IDF vectorizer using training data.
3. Transform training data.
4. Train the classifier.
5. Transform test data using the fitted vectorizer.
6. Evaluate predictions on the test set.

Fitting TF-IDF on the complete dataset before splitting can introduce information leakage.

## 13. Multinomial Naive Bayes Integration

The numerical TF-IDF features are passed to the Multinomial Naive Bayes classifier.

The classifier estimates category probabilities for:

- BILLING
- TECHNICAL
- HR
- GENERAL

The predicted category corresponds to the highest estimated probability.

## 14. Preprocessing Limitations

Basic preprocessing may struggle with:

- Spelling mistakes
- Mixed-language tickets
- Slang
- Abbreviations
- Negation
- Multiple issues in one ticket
- Very short descriptions
- Domain-specific terminology

These limitations should be considered when evaluating classification performance.

## 15. Future Improvements

Potential enhancements include:

- Improved tokenization
- Domain-specific vocabulary handling
- Spelling normalization
- Lemmatization
- Character-level n-grams
- Multilingual preprocessing
- Feature selection
- Preprocessing ablation studies

These are proposed improvements rather than claims of existing functionality.

## Conclusion

Text preprocessing and TF-IDF feature engineering are essential components of the Ticket Categorizer's NLP classification pipeline.

Clear documentation supports reproducibility, maintainability, and future experimentation.

Preprocessing choices should be evaluated using validation data rather than assumed to improve performance automatically.
