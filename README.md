# Loom Vibration Fault Classification

## Project Overview
This project classifies loom vibration recordings into four conditions: normal, bearing wear, belt slip and misalignment. It uses vibration features extracted from WAV recordings and a Random Forest classifier.

## Data Cleaning
- Ignored 1 unlisted WAV file.
- Excluded 2 recordings with missing WAV files.
- Removed 6 duplicate recordings, keeping the earlier IDs.
- Held aside 6 recordings with missing labels for prediction.
- Removed 4 flat and 5 saturated recordings.
- Standardized technician labels.
- Final labelled dataset: 201 recordings.

## Feature Extraction
Extracted RMS, peak acceleration, crest factor, kurtosis, running speed, spectral centroid, four frequency-band energy shares, zero-crossing rate and peak-to-peak acceleration.

The two additional features are:
- Zero-crossing rate: captures how frequently the signal changes sign, which can reflect rapid vibration fluctuations.
- Peak-to-peak acceleration: measures the full amplitude range of vibration.

## Model and Validation Results

Random Forest classifier with 300 trees and balanced class weights.

| Evaluation | Macro-F1 |
|---|---:|
| Most-frequent baseline | 0.191 ± 0.002 |
| Scheme A: Stratified 5-fold | 0.964 ± 0.023 |
| Scheme B: GroupKFold by loom_id | 0.847 ± 0.097 |

Scheme A randomly splits recordings and can place recordings from the same loom in both training and testing sets. Scheme B keeps each loom within one fold, providing a more realistic estimate of performance on unseen looms. Engineers should place greater trust in Scheme B.

## Important Features
1. Running speed (23.89%): captures differences in dominant operating frequency.
2. Energy from 500–1000 Hz (15.18%): may capture higher-frequency vibration activity.
3. Zero-crossing rate (13.36%): reflects rapid signal fluctuations.

## Error Analysis
The review of 15 misclassified recordings showed overlapping waveform and spectral patterns between normal and faulty conditions. Belt-slip recordings were frequently classified as normal. Some normal recordings were classified as bearing wear.

## Unlabelled Predictions
Predictions were generated for six unlabelled recordings and saved in `uninspected_predictions.csv`.

## Limitations and Future Work
The dataset is relatively small and class-imbalanced. Some fault patterns overlap with normal vibration. More labelled recordings, additional time-domain features and further validation on unseen looms could improve reliability.
