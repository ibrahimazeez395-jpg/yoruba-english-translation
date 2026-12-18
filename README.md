# Yoruba-to-English Speech Translation

An ongoing machine learning project focused on developing a system that translates spoken Yoruba into English.

The project explores a pipeline combining Automatic Speech Recognition (ASR), Neural Machine Translation (NMT), and Text-to-Speech (TTS).

## Project Overview

The long-term goal is to build a system that can:

1. Accept spoken Yoruba audio.
2. Convert the Yoruba speech into text.
3. Translate the Yoruba text into English.
4. Generate spoken English audio from the translated text.

The project is being developed incrementally, starting with pretrained models and evaluating their performance before further fine-tuning.

## Project Pipeline

**Yoruba Audio → Yoruba ASR → Yoruba Text → English Translation → English TTS → English Audio**

## Technologies Used

- Python
- Hugging Face Transformers
- PyTorch
- PEFT / LoRA
- Hugging Face Datasets
- NLTK / SacreBLEU
- Google Colab and Kaggle Notebooks

## Datasets and Models

### Speech Recognition

- Dataset: [Google FLEURS](https://huggingface.co/datasets/google/fleurs)
- Language configuration: `yo_ng`
- ASR model: `NCAIR1/Yoruba-ASR`

Initial evaluation was conducted on 367 validation recordings.

| Metric | Result |
|---|---:|
| Word Error Rate (WER) | 64.64% |
| Diacritic-free diagnostic WER | 33.99% |

### Machine Translation

- Dataset source: `Bloomcode/fleurs_yo_en`
- Base translation model: `facebook/nllb-200-distilled-600M`
- Fine-tuning approach: Low-Rank Adaptation (LoRA)

The translation dataset was cleaned to address duplicate examples and cross-split leakage.

Final cleaned dataset:

| Split | Examples |
|---|---:|
| Training | 1,438 |
| Validation | 181 |
| Test | 182 |

### Initial Translation Results

The first LoRA fine-tuning experiment was conducted for three epochs.

| Metric | Baseline | LoRA Fine-tuned |
|---|---:|---:|
| BLEU | 19.05 | 20.34 |
| chrF | 41.98 | 44.25 |

Paired bootstrap evaluation indicated positive improvements for both BLEU and chrF on the test set.

Further experiments, including human-corrected training data and additional fine-tuning runs, are also included in the project files.

## Repository Contents

The repository contains:

- `notebooks/` — Experimentation notebooks.
- `data/` — Dataset files, cleaned data, annotations, and corrections.
- `models/` — Fine-tuned LoRA adapters and model checkpoints.
- `results/` — Evaluation results, predictions, and training records.
- `src/` — Source code.
- `docs/` — Supporting project materials.

Additional experiment files and backups may also be present in the repository.

## Current Status

This project is still under development.

Completed work includes:

- Initial Yoruba ASR evaluation.
- Translation dataset cleaning and splitting.
- Translation baseline evaluation.
- Initial LoRA fine-tuning.
- Evaluation of fine-tuned translation models.
- Human review and correction of translation examples.
- Additional model comparison experiments.

## Future Work

Planned development includes:

- Further improvement of Yoruba-to-English translation quality.
- Evaluation of human-corrected training data.
- Additional model experiments and comparisons.
- Integration of the ASR, translation, and TTS components.
- Development of an application for audio-based translation.
- End-to-end evaluation of the complete speech translation pipeline.

## Important Note

This repository is an experimental project and should not be considered a finished production-ready translation system.

Dataset files, model checkpoints, and adapters are retained to support continued experimentation and development. Please check the original dataset and model licences before redistributing or using their contents commercially.

## Author

**Ibrahim Abdulazeez**

GitHub: [@ibrahimazeez395-jpg](https://github.com/ibrahimazeez395-jpg)

---

*This project is an ongoing exploration of machine learning and language technology for Yoruba, with the broader goal of contributing to speech and translation technologies for underrepresented African languages.*
