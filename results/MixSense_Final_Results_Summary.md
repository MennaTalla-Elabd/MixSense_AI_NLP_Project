
# MixSense AI - Experimental Results Summary

## 1. Project Tasks
- Word-level Language Identification (Arabic, English, Other)
- Franco-Arabic normalization
- Downstream sentiment classification
- Comparison of three model architectures

## 2. Model 1 - Custom Transformer
- Task: Language Identification
- Accuracy: 85.49%
- Macro-F1: 82.90%

## 3. Model 2 - XLM-R
### Language Identification
- Accuracy: 97.81%
- Macro-F1: 96.66%
- Evaluated words: 6,447
- Correct predictions: 6,306
- Incorrect predictions: 141
- Error rate: 2.19%

### Performance by Source
- BAEC Accuracy: 97.69%
- BAEC Macro-F1: 94.10%
- Arabizi Accuracy: 97.95%
- Arabizi Macro-F1: 97.37%

### Error Analysis
- Arabic-script error rate: 0.65%
- Latin-script error rate: 2.09%
- Punctuation error rate: 5.42%
- Number error rate: 18.18%

Most frequent confusion:
- English -> Other: 41
- Other -> Arabic: 26
- Other -> English: 24
- English -> Arabic: 19
- Arabic -> Other: 16
- Arabic -> English: 15

### Franco Normalization Ablation
- Baseline Accuracy: 97.81%
- Normalized Accuracy: 97.81%
- Baseline Macro-F1: 96.66%
- Normalized Macro-F1: 96.66%
- Normalized tokens: 37
- No measurable change was observed.

## 4. Model 2 - Sentiment
- Dataset: ASTD (Arabic sentiment)
- Accuracy: 62.46%
- Macro-F1: 48.91%

## 5. Model 3 - Multitask XLM-R
### Language Identification
- Accuracy: 98.12%
- Macro-F1: 97.30%

### Sentiment
- Accuracy: 62.61%
- Macro-F1: 47.06%

## 6. Important Limitations
1. LID evaluation coverage differs across models due to sequence truncation and processing differences. Therefore, LID scores should not be interpreted as a strictly controlled ranking.
2. Sentiment results were evaluated on ASTD, an Arabic-only dataset. They do not establish performance on mixed-language sentiment.
3. Franco normalization used a limited manually reviewed dictionary and gold Arabic labels to select tokens. It is a controlled experiment, not a fully automatic normalization system.
4. Character-level feature ablation was not implemented.
5. The self-annotated sample still requires human verification. Automatically suggested labels must not be described as confirmed human annotations.
6. Punctuation and number labels in the source datasets may affect token-level LID error analysis.

## 7. Conclusion
XLM-R-based models achieved strong word-level language identification performance.
The custom Transformer provides a from-scratch baseline, while the multitask model jointly learns language identification and sentiment representations.
Sentiment classification remains more challenging than language identification, particularly for minority classes.
