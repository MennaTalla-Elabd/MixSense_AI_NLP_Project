# MixSense AI – Cross-Lingual Code-Switching Analyzer

## Overview
An NLP project for analyzing Arabic-English code-switched text.

## Tasks
- Word-level Language Identification (Arabic, English, Other).
- Analysis of Arabic-English code-switching.
- Franco-Arabic and script variation exploration.
- Sentiment classification.

## Datasets
- BAEC: https://github.com/TaghreedT/BAEC
- Arabizi: https://github.com/HaifaCLG/Arabizi
- ASTD: https://github.com/mahmoudnabil/ASTD

Please check the original dataset repositories for their licenses.

## Models
1. Custom Transformer implemented from scratch.
2. Fine-tuned XLM-R for LID and sentiment.
3. Multitask XLM-R with shared encoder and separate task heads.

## Main Results

| Model | Task | Accuracy | Macro F1 |
|---|---|---:|---:|
| Model 1 | LID | 85.49% | 82.90% |
| Model 2 | LID | 97.81% | 96.66% |
| Model 3 | LID | 98.12% | 97.30% |
| Model 2 | Sentiment | 62.46% | 48.91% |
| Model 3 | Sentiment | 62.61% | 47.06% |

Note: LID models were evaluated on different token counts due to
sequence truncation and processing differences. Their scores are not
a strictly controlled comparison.

Sentiment experiments used ASTD, an Arabic-only dataset. They do
not establish performance on mixed-language sentiment data.

## Repository Structure
- notebooks/: Main project notebook.
- results/: Evaluation metrics and analysis.
- figures/: Training curves and comparison plots.
- docs/: Project documentation.

## Limitations
- Franco normalization experiment used a limited dictionary.
- Character-level ablation remains future work.
- The self-annotation worksheet requires human verification.
- Independent mixed-language sentiment evaluation remains future work.

## Technologies
Python, PyTorch, Hugging Face Transformers, XLM-RoBERTa,
Pandas, NumPy, Scikit-learn, Matplotlib.
