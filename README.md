# Sleep Stage Classification from EEG with a TCN

A Temporal Convolutional Network in PyTorch that classifies sleep stages (Wake, N1, N2, N3, REM) from a single EEG channel.

- Input: Fpz-Cz channel at 100 Hz, split into 30-second epochs (2,829 labelled epochs from one recording)
- Model: stacked causal, dilated 1-D convolutions, adaptive pooling and a linear classifier
- Preprocessing: MNE for loading and annotations, normalization, train/validation/test split

| Test metric (425 epochs) | Value |
|---|---|
| Accuracy | 0.93 |
| Macro F1 | 0.70 |
| Weighted F1 | 0.93 |

Accuracy is helped by the dominant Wake class. N1 is rare and the hardest stage, which is why macro F1 is lower. The data comes from one recording, so the result does not measure performance on new people.

## Data

Not included. Download the Sleep-EDF Expanded recordings from PhysioNet and set the file paths in the notebook.

Requirements: `torch mne numpy scikit-learn matplotlib`
