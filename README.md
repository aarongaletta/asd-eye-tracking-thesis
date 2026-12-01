# Eye Tracking and Deep Learning for ASD Classification

This repository contains the code and documentation for my bachelor's
thesis in Medical Systems Engineering at Politecnico di Bari,
*Artificial Intelligence to Support the Diagnosis of Autism Spectrum Disorder*.

## Project Overview

This project explores whether eye-tracking data can help distinguish
participants with autism spectrum disorder (ASD) from typically developing
(TD) participants. An initial multilayer perceptron (MLP) served as the
baseline. The final model, a bidirectional LSTM (BiLSTM), used overlapping
windows of 10 consecutive eye-tracking observations to capture temporal
patterns.

## Dataset

The study used eye-tracking recordings from 59 participants: 29 with ASD
and 30 with typical development.

[Eye-Tracking Dataset to Support ASD Research on Kaggle](https://www.kaggle.com/datasets/imtkaggleteam/eye-tracking-autism)

## Methods

- **Preprocessing:** feature standardization, label encoding, and temporal
  windowing.
- **Model:** BiLSTM with dropout and batch normalization, trained with
  class weights.
- **Tools:** Python, Pandas, NumPy, scikit-learn, and TensorFlow/Keras.

## Results

| Metric | MLP baseline | BiLSTM |
| --- | ---: | ---: |
| Accuracy | 88% | 92% |
| ROC AUC | 0.90 | 0.96 |
| Recall (ASD class) | 0.86 | 0.94 |
| Recall (TD class) | 0.90 | 0.90 |

The BiLSTM achieved higher accuracy, ROC AUC, and ASD recall, while
TD recall was unchanged. These are validation results from a single
dataset. The BiLSTM evaluation used a stratified 80/20 split at the
sequence level. Performance on unseen participants remains to be established.

## Thesis

[Read the full thesis in Italian (PDF)](./docs/Tesi_Galetta_Aaron_GitHub.pdf)
