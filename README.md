# Multimodal EEG-EMG Gait Speed Decoding for Non-Invasive BCI Research

Can walking speed be decoded from brain and muscle signals recorded during treadmill gait? This project builds a reproducible pipeline comparing EEG-only, EMG-only, and EEG+EMG feature representations for classifying three treadmill walking speeds (0.5, 0.75, 1.0 m/s) in 59 healthy young adults.

**Key finding:** EMG-only classification (97.5%) substantially outperformed EEG-only (89.5%), while EEG+EMG fusion with Random Forest achieved the highest accuracy (98.8%). Fusion gains were model-dependent, highlighting that effective multimodal integration requires careful model selection.

## Why This Project Matters

Non-invasive EEG-based brain-computer interfaces (BCIs) are increasingly relevant for neurorehabilitation, wearable sensing, and mobility monitoring. Walking speed is a clinically meaningful proxy for lower-limb motor state, and decoding it from neural and muscular signals could support future closed-loop rehabilitation systems.

This project follows the standard BCI pipeline — signal acquisition, preprocessing, feature extraction, classification, and interpretation — using a public multimodal gait dataset with synchronized EEG, EMG, IMU, and force-plate recordings.

## Dataset

**A multimodal gait dataset of brain activity, muscle activity, kinematics and ground forces in young adults**

- Source: [PhysioNet](https://doi.org/10.13026/r0ea-7161) (version 1.0.0, April 2026)
- 59 healthy young adults (22 male, 37 female, mean age 24 +/- 5 years)
- Three controlled treadmill speeds: 0.5, 0.75, 1.0 m/s
- Modalities: EEG (19-channel dry-electrode DSI-24, 300 Hz), EMG (12 lower-limb muscles, Delsys Trigno), IMU (17 Xsens sensors, 60 Hz), force plates (Bertec split-belt treadmill, 1000 Hz)
- License: Creative Commons Attribution 4.0 International

## Methods

### BCI Pipeline Mapping

| BCI Stage | This Project |
|-----------|-------------|
| Signal acquisition | Public PhysioNet multimodal gait dataset |
| Preprocessing | 1 Hz high-pass filter, within-subject z-score normalization |
| Feature extraction | EEG bandpower (delta/theta/alpha/beta), EMG statistical features (mean/std/rms/range) |
| Classification | Logistic Regression, SVM, Random Forest, Gradient Boosting |
| Evaluation | Leave-One-Out Cross-Validation, accuracy, macro-F1, confusion matrix |

### EEG Features

- 18 scalp EEG channels (10-20 system, Pz reference)
- 4 frequency bands: delta (1-4 Hz), theta (4-8 Hz), alpha (8-13 Hz), beta (13-30 Hz)
- Band power computed via Welch's PSD + trapezoidal integration
- 72 features total (18 channels x 4 bands)

### EMG Features

- 12 lower-limb muscles (bilateral: tibialis anterior, vastus lateralis, rectus femoris, gastrocnemius medial/lateral, semitendinosus)
- 4 statistical features per muscle: mean, standard deviation, RMS, range
- 48 features total (12 muscles x 4 features)
- Data was pre-processed as Mean Absolute Value (MAV) at ~16 Hz

### Normalization

Within-subject z-score normalization was applied to address the dominant inter-subject variability. Without normalization, raw bandpower values differ by 5-10x across subjects, causing models to learn subject identity rather than walking speed.

## Results

### Model Comparison: EEG vs EMG vs EEG+EMG

| Model | EEG-only | EMG-only | EEG+EMG |
|-------|----------|----------|---------|
| Logistic Regression | 86.4% | 91.4% | **94.4%** |
| SVM (RBF) | 89.5% | 97.5% | 97.5% |
| Random Forest | 88.9% | 97.5% | **98.8%** |
| Gradient Boosting | 88.3% | 93.8% | 92.6% |

- **Best overall:** Random Forest + EEG+EMG fusion = **98.8% accuracy** (LOOCV, 54 subjects, 162 samples)
- **EMG consistently outperforms EEG** by 5-9 percentage points across all models
- **Fusion gains are model-dependent:** Logistic Regression (+3.0%), Random Forest (+1.2%), SVM (no change), Gradient Boosting (-1.2%)

### Key Figures

**EEG Baseline Confusion Matrix**

![Confusion Matrix](results/confusion_matrix_rf_loocv.png)

**Model Comparison (EEG-only)**

![EEG Model Comparison](results/model_comparison.png)

**EMG Waveforms Across Speeds**

![EMG Waveforms](results/emg_waveform_s1.png)

**Multimodal Comparison**

![Modality Comparison](results/modality_comparison.png)

### Interpretation

1. **EMG is the primary signal for gait-speed decoding.** Peripheral muscle activity directly reflects locomotor output, making it more reliable than cortical EEG during walking.

2. **EEG provides complementary information.** In models robust to noise (Logistic Regression, Random Forest), adding EEG features improved accuracy over EMG alone, suggesting that cortical signals carry some speed-related information not fully captured by muscle activity.

3. **Fusion effectiveness depends on model choice.** Naive feature concatenation does not guarantee improvement. Gradient Boosting, which is sensitive to noisy features, degraded with EEG addition, while Random Forest's ensemble averaging naturally downweighted noisy EEG features.

4. **Subject-level normalization is essential.** Without within-subject z-score normalization, inter-subject variability dominates and classification collapses to chance (0% accuracy on raw features).

## Limitations

- **Healthy subjects only.** The dataset contains 59 healthy young adults (mean age 24). Results do not directly generalize to clinical populations with neurological or musculoskeletal disorders.
- **Dry-electrode EEG during walking.** EEG signals are highly susceptible to motion artifacts, electrode-skin impedance variation, and muscle contamination. Classification performance should be interpreted as a research benchmark, not a clinical-grade BCI result.
- **Sample-level cross-validation.** The reported LOOCV operates at the sample level, meaning samples from the same subject can appear in both training and test sets. This may slightly inflate accuracy compared to a stricter Leave-One-Subject-Out evaluation.
- **Pre-processed EMG.** The EMG data was provided as Mean Absolute Value (MAV) at ~16 Hz, not raw EMG. Feature extraction options were limited to statistical summaries of the pre-processed signal.
- **Offline decoding only.** This project does not implement real-time or closed-loop BCI control.

## Future Work

- **Leave-One-Subject-Out validation** to test cross-subject generalizability
- **Feature importance analysis** to identify which muscles and EEG bands contribute most to classification
- **Advanced fusion strategies** such as attention-based weighting or late fusion
- **Brain-muscle connectivity** analysis (e.g., corticomuscular coherence) to examine EEG-EMG coupling across walking speeds
- **Deep learning models** (CNN, LSTM) for end-to-end decoding from raw signals
- **Window-size optimization** to explore the impact of temporal resolution on classification

## Project Structure

```
04_project_repo/
  README.md              # This file
  requirements.txt       # Python dependencies
  data_notes.md          # Dataset documentation
  data/
    raw/                 # PhysioNet dataset (not committed to GitHub)
  notebooks/
    01_eeg_exploration.ipynb    # EEG EDA: waveforms, PSD, bandpower, initial classification
    02_baseline_modeling.ipynb  # EEG baseline: 59 subjects, 4 models, LOOCV
    03_emg_exploration.ipynb    # EMG exploration + EMG-only + EEG+EMG fusion
  results/               # Generated figures
  src/                   # (placeholder for reusable modules)
```

## Requirements

```
numpy
pandas
scipy
scikit-learn
mne
matplotlib
seaborn
```

## How to Run

1. Download the dataset from [PhysioNet](https://doi.org/10.13026/r0ea-7161)
2. Extract to `data/raw/`
3. Install dependencies: `pip install -r requirements.txt`
4. Run notebooks in order: `01` -> `02` -> `03`

## Citation

If you use this project or dataset, please cite:

Katmah, R., AlShehhi, A., Kosaji, D., Al-Rahmani, N., Abdullah, M., Hulleck, A. A. V., & Khalaf, K. (2026). A multimodal gait dataset of brain activity, muscle activity, kinematics and ground forces in young adults (version 1.0.0). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/r0ea-7161

Goldberger, A., Amaral, L., Glass, L., Hausdorff, J., Ivanov, P. C., Mark, R., ... & Stanley, H. E. (2000). PhysioBank, PhysioToolkit, and PhysioNet: Components of a new research resource for complex physiologic signals. Circulation, 101(23), e215-e220. RRID:SCR_007345.
