Sì, il README è una buona base per GitHub. I dati principali coincidono con la tesi: **59 partecipanti** (29 con ASD e 30 a sviluppo tipico) e, per la BiLSTM, **92% di accuracy, 0,96 di AUC e 0,94 di recall per la classe ASD**.

Cambierei soprattutto come presenti i risultati. La tesi descrive una validazione con **split stratificato 80/20 a livello di sequenze** e non documenta una separazione per partecipante. Quindi il 92% va presentato come **accuracy sul set di validazione**, senza estenderlo a nuovi pazienti. Sostituirei anche *“significantly outperformed”* con il confronto diretto delle metriche: la tesi riporta valori più alti per la BiLSTM, ma non un test di significatività statistica.

Questa è la versione che userei. Ho lasciato fuori l’istruzione sulla cartella `data/` perché il percorso effettivo dipende da come il notebook carica i CSV.

```markdown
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
```
