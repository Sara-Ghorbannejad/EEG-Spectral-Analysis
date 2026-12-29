# EEG Spectral Analysis: Eyes-Open vs. Eyes-Closed

## Project Overview

This project investigates EEG spectral characteristics under eyes-open and eyes-closed conditions using Python and MNE-Python.

The analysis focuses on alpha (8–13 Hz) and theta (4–8 Hz) power across 64 EEG channels.

## Research Objective

To compare alpha and theta power between eyes-open and eyes-closed conditions and explore their topographical distribution across the scalp.

## Dataset

- Source: EEG Motor Movement/Imagery Dataset (EEGBCI), PhysioNet
- Participant: Subject 1
- Recordings: S001R01 and S001R02
- EEG channels: 64
- Sampling frequency: 160 Hz

## Preprocessing

- Loaded EDF recordings using MNE-Python.
- Applied a 1–30 Hz band-pass filter.
- Standardized channel names.
- Applied a standard electrode montage for topographical visualization.

## Spectral Analysis

Power Spectral Density (PSD) was estimated using Welch's method.

- Alpha band: 8–13 Hz
- Theta band: 4–8 Hz
- Band power was calculated using numerical integration with NumPy's trapezoidal integration method.

## Results

### Alpha Power

Alpha power was higher in the eyes-closed condition across all 64 channels.

The largest difference was observed at PO8.

The topographical distribution showed a more prominent increase over posterior scalp regions, consistent with the expected alpha attenuation associated with eye opening.

### Theta Power

Theta power showed a heterogeneous pattern across channels.

The mean difference (eyes-closed minus eyes-open) was approximately -3.12 × 10⁻¹¹.

Higher theta power in the eyes-closed condition was observed in 22 of 64 channels (34.375%).

The topographical map showed negative differences over frontal regions and positive differences over occipital regions, particularly over the right posterior scalp.

## Visualizations

- Alpha power difference topomap
- Theta power difference topomap

## Limitations

This exploratory analysis was based on one participant and short EEG recordings.

Standard electrode positions were used instead of individually digitized electrode coordinates.

The findings should not be generalized to clinical populations or interpreted as evidence of insomnia-related hyperarousal.

## Tools and Libraries

- Python
- MNE-Python
- NumPy
- Pandas
- Matplotlib
- Google Colab
## Temporal Analysis and Alpha Power Variability

To investigate temporal variability in alpha-band power, continuous EEG recordings were divided into fixed-length epochs of 2 seconds, resulting in 30 epochs per condition (Eyes Open and Eyes Closed).

Alpha power was estimated separately for each epoch and EEG channel using Welch's method. Channel-wise mean, standard deviation (SD), and coefficient of variation (CV) were then calculated across the 30 epochs.

### Variability Measures

- **Mean Alpha Power:** Average alpha-band power across epochs for each channel.
- **Standard Deviation (SD):** Absolute variability of alpha power across epochs.
- **Coefficient of Variation (CV):** Relative variability, calculated as SD divided by mean alpha power and multiplied by 100.

### Main Findings

- SD was higher in the Eyes Closed condition across all 64 channels.
- The largest absolute SD difference was observed at O1, with greater differences generally visible over posterior scalp regions.
- CV differences showed a different spatial pattern: higher relative variability in fronto-central regions during Eyes Closed, while posterior regions showed higher relative variability during Eyes Open.

### Visualizations

- `alpha_sd_difference.png`: Topographic distribution of the difference in alpha-power SD (Eyes Closed − Eyes Open).
- `alpha_cv_difference.png`: Topographic distribution of the difference in alpha-power CV (Eyes Closed − Eyes Open).

### Methodological Considerations and Limitations

The two conditions were recorded in separate EEG runs from a single participant. Therefore, corresponding epoch indices should not be interpreted as temporally paired observations. The analysis is descriptive and exploratory and does not support population-level statistical inference or causal conclusions.

CV should also be interpreted alongside mean and SD because small mean values can inflate the coefficient of variation.

These findings describe within-recording variability in this dataset and should not be interpreted as direct evidence of clinical hyperarousal or insomnia-related mechanisms.
