# Dataset Notes: PhysioNet Multimodal Gait Dataset

This note records the dataset currently being considered for the BCI RA portfolio project. The final research question is not fixed yet. This dataset can support several possible directions, including gait-speed decoding, multimodal EEG-EMG fusion, brain-muscle connectivity, and rehabilitation-oriented gait analysis.

## Dataset

**A multimodal gait dataset of brain activity, muscle activity, kinematics and ground forces in young adults**

Authors:

Rateb Katmah, Aamna AlShehhi, Doua Kosaji, Nour Al-Rahmani, Muhammad Abdullah, Abdul Aziz Vaqar Hulleck, Kinda Khalaf

Published:

April 30, 2026

Version:

1.0.0

Source:

PhysioNet

DOI:

https://doi.org/10.13026/r0ea-7161

Latest-version DOI:

https://doi.org/10.13026/f7ez-gr08

License:

Creative Commons Attribution 4.0 International Public License

## Required Citation

Katmah, R., AlShehhi, A., Kosaji, D., Al-Rahmani, N., Abdullah, M., Hulleck, A. A. V., & Khalaf, K. (2026). A multimodal gait dataset of brain activity, muscle activity, kinematics and ground forces in young adults (version 1.0.0). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/r0ea-7161

Also include the standard PhysioNet citation:

Goldberger, A., Amaral, L., Glass, L., Hausdorff, J., Ivanov, P. C., Mark, R., ... & Stanley, H. E. (2000). PhysioBank, PhysioToolkit, and PhysioNet: Components of a new research resource for complex physiologic signals. Circulation, 101(23), e215-e220. RRID:SCR_007345.

## Why This Dataset Matters

This dataset is useful because it combines synchronized neural, muscular, kinematic, and kinetic recordings during treadmill walking. Many public gait datasets focus on a single modality. This dataset is more suitable for studying brain-body interaction and multimodal computational modeling.

For this portfolio project, the dataset can help connect data science and machine learning skills to BCI-related research questions.

Relevant framing:

- non-invasive BCI-related analysis
- wearable EEG
- dry-electrode EEG during walking
- EEG-EMG fusion
- gait-speed decoding
- neuromechanical control of gait
- neurorehabilitation-oriented computational modeling

## Participants

- 59 healthy adults.
- 22 males and 37 females.
- Mean age: 24 +/- 5 years.
- Participants had no self-reported neurological, musculoskeletal, or cardiovascular disorders.
- Participants were grouped by BMI category: normal weight, overweight, and obese.

Important limitation:

This is not a clinical patient dataset. It should not be described as evidence for diagnosis or clinical treatment. Any rehabilitation framing should be written as potential application or baseline modeling.

## Experimental Protocol

Participants walked on a treadmill at three controlled speeds:

- 0.5 m/s
- 0.75 m/s
- 1.0 m/s

Each speed condition lasted three minutes:

- first minute: acceleration / adaptation
- middle minute: continuous recorded data
- last minute: deceleration

The full session lasted about 45 minutes.

## Modalities

### EEG

System:

- 19-channel dry-electrode DSI-24 headset.
- Standard 10-20 electrode placement.
- Pz reference.
- Ground connected to the earlobes.
- Sampling frequency: **300 Hz** (verified from EDF headers; some earlier notes incorrectly stated 250 Hz).
- Raw signals are provided without software filtering.
- Files are available in `.csv` and `.edf`.

EEG files:

- 177 `.csv` files.
- 177 `.edf` files.
- Naming pattern: `S[subjectID]_[speed]_raw`.
- Example: `S1_0.5_raw`.
- Each recording: **58 seconds**, **17400 samples** (300 Hz × 58 s).

Channels (verified via MNE):

- 25 channels total in EDF files.
- 18 scalp EEG channels (already referenced to Pz): P3, C3, F3, Fz, F4, C4, P4, Cz, Fp1, Fp2, T3, T5, O1, O2, F7, F8, T6, T4.
- 2 earlobe reference electrodes: A1, A2.
- 3 unused auxiliary channels: X1, X2, X3.
- 1 common mode channel: CM.
- 1 trigger channel.
- Channel names in EDF: `EEG [electrode]-Pz` format (e.g., `EEG Cz-Pz`).

Project implication:

EEG is the most BCI-relevant modality, but it is also the noisiest during gait. Preprocessing should include artifact-aware quality checks, filtering, and careful interpretation.

### EMG

System:

- Delsys Trigno Wireless EMG.
- Surface EMG from 12 lower-limb muscles.

Muscles:

- right tibialis anterior
- left tibialis anterior
- right vastus lateralis
- left vastus lateralis
- right rectus femoris
- left rectus femoris
- right gastrocnemius medial head
- left gastrocnemius medial head
- right semitendinosus
- left semitendinosus
- right gastrocnemius lateral head
- left gastrocnemius lateral head

Files:

- 169 `.csv` recordings.
- Naming pattern: `EMG_S[subjectID]_[speed]`.
- Some files are missing due to technical issues.

Project implication:

EMG can support comparisons between EEG-only, EMG-only, and EEG+EMG models. It may also support later brain-muscle connectivity analysis.

### IMU

System:

- Xsens MVN Awinda.
- 17 wireless IMU sensors.
- Sampling frequency: 60 Hz.

Archive:

- `IMU.tar.gz`.
- Contains 170 subfolders.
- Naming pattern: `IMU_S[subjectID]_[speed]`.
- Some folders are missing due to technical issues.

Measurements include:

- segment orientation
- segment position
- segment velocity
- segment acceleration
- segment angular velocity
- segment angular acceleration
- joint angles
- center of mass
- sensor free acceleration
- sensor magnetic field

Project implication:

IMU can support gait-kinematics analysis or multimodal fusion, but it may be more complex than EEG/EMG for a first version.

### Force Plates

System:

- Bertec split-belt instrumented treadmill.
- Bilateral embedded six-component force plates.
- Sampling frequency: 1000 Hz.

Measurements:

- ground reaction forces: Fx, Fy, Fz
- moments: Mx, My, Mz
- center of pressure: COPx, COPy

Files:

- 173 `.csv` files.
- Naming pattern: `FP_S[subjectID]_[speed]`.
- Some files are missing due to technical issues.

Project implication:

Force plate data can support gait-event or biomechanics analysis, and may serve as a strong reference modality. For the first project version, it may be optional unless the research question needs kinetic features.

## Metadata

The metadata file `subject-info.csv` includes:

- subject ID
- gender / sex
- BMI category
- body segment dimensions
- anthropometric measurements

Potential use:

- subject-level analysis
- BMI-stratified exploratory analysis
- demographic or anthropometric covariates

## Missing Data

The dataset includes a small number of missing recordings due to technical interruptions.

Known examples:

- EMG missing files include `S3_0.75`, `S3_1`, `S8_0.5`, `S11_1`, `S43_1`, `S50_0.5`, `S50_0.75`, `S50_1`.
- IMU missing folders include `S2_0.75`, `S2_1`, `S3_0.75`, `S3_1`, `S24_0.5`, `S24_0.75`, `S24_1`.
- Force plate missing files include `S3_0.75`, `S3_1`, `S8_0.75`, `S45_1`.

Project implication:

Any preprocessing pipeline should explicitly check file availability instead of assuming every subject-speed pair exists for every modality.

## Possible Research Directions

These are possible directions, not final decisions.

### Direction 1: EEG-Based Gait-Speed Decoding

Question:

Can walking speed be decoded from non-invasive dry-electrode EEG recorded during treadmill gait?

Possible first version:

- use EEG only
- classify 0.5 vs 1.0 m/s, then extend to three speeds
- extract bandpower features
- evaluate subject-level performance

### Direction 2: EEG-EMG Multimodal Fusion

Question:

Does adding EMG improve gait-speed classification compared with EEG alone?

Possible comparison:

- EEG-only
- EMG-only
- EEG+EMG

### Direction 3: Brain-Muscle Connectivity During Gait

Question:

How do EEG-EMG relationships vary across walking speeds?

Possible methods:

- EEG bandpower vs EMG activation envelope
- correlation
- coherence or corticomuscular coherence as an advanced extension

### Direction 4: Multimodal Benchmarking for Gait Classification

Question:

How do different modality combinations perform for gait-speed classification?

Possible comparison:

- EEG
- EMG
- IMU
- force plate
- selected multimodal combinations

## Known Limitations

- Participants are healthy young adults, not patients.
- Clinical generalization is limited.
- EEG during walking is susceptible to motion artifacts.
- Some modality files are missing.
- Modalities have different sampling frequencies.
- Full dataset size is large: about 6.5 GB uncompressed and 4.5 GB as ZIP.
- The project should start with a manageable subset before scaling to all subjects.

## First Implementation Notes

Recommended conservative starting point:

1. Start with a subset of subjects.
2. Start with EEG and walking-speed labels.
3. Build a robust file-loading and availability-checking script.
4. Add preprocessing and windowing.
5. Extract simple bandpower features.
6. Train baseline classifiers.
7. Report limitations clearly.
8. Add EMG only after the EEG baseline is reproducible.

The final research question should be chosen after checking data accessibility, preprocessing difficulty, baseline signal quality, and what best supports Max's RA application story.

## EDA Results (2026-05-08)

Exploratory analysis was performed in `notebooks/01_eeg_exploration.ipynb` on 5 subjects (S1, S2, S4, S5, S6).

### Signal Quality

- Raw EEG shows slow drift (baseline drift), effectively removed by 1 Hz high-pass filter.
- Beginning of each recording has transient artifacts (device settling).
- Cz-Pz channel has largest amplitude and most motion artifact (expected: motor cortex + maximum motion exposure).
- No clear alpha peak in raw PSD (expected during walking).

### Speed-Dependent PSD Differences

- 4/5 subjects show: faster speed → higher PSD power (1.0 > 0.75 > 0.5).
- S1 is exception: 0.75 > 1.0 > 0.5 (possible artifact or individual variation).
- Differences span all frequency bands, most prominent in delta and theta.

### Baseline Classification

- Features: 18 channels × 4 bands (delta/theta/alpha/beta) = 72 band power features.
- Without normalization: 0% LOOCV accuracy (model learns subject identity, not speed).
- **With within-subject z-score normalization: 100% LOOCV accuracy (5 subjects, 15 samples).**
- Critical insight: subject-level normalization is essential; raw band power values differ by 5-10x across subjects.

### Practical Implications

- EEG band power features contain speed-discriminating information.
- Subject variability is the dominant source of variance; must be addressed before classification.
- Next steps: expand to more subjects, add EMG features, explore cross-subject validation.

## EEG Baseline Results (2026-05-23)

Formal modeling in `notebooks/02_baseline_modeling.ipynb` on all 59 subjects (177 samples).

### EEG-Only Model Comparison (LOOCV)

| Model | Accuracy | Macro F1 |
|-------|----------|----------|
| Logistic Regression | 86.4% | 86.4% |
| SVM (RBF) | 89.5% | 89.5% |
| Random Forest | 87.6% | 87.6% |
| Gradient Boosting | 89.3% | 89.3% |

### Confusion Matrix (Random Forest)

- 0.5 m/s: 50/59 correct (84.7%) — hardest to classify
- 0.75 m/s: 54/59 correct (91.5%)
- 1.0 m/s: 54/59 correct (91.5%)
- Errors mostly between adjacent speeds

## EMG & Fusion Results (2026-05-23)

Analysis in `notebooks/03_emg_exploration.ipynb` on 54 subjects with complete EMG data (162 samples).

### EMG Data Notes

- 12 lower-limb muscles, pre-processed as MAV at ~16 Hz
- 5 subjects have missing EMG files (S3, S8, S11, S43, S50)
- Features: 48 (12 muscles x 4 stats: mean/std/rms/range)

### Full Model x Modality Comparison (LOOCV)

| Model | EEG-only | EMG-only | EEG+EMG |
|-------|----------|----------|---------|
| Logistic Regression | 86.4% | 91.4% | 94.4% |
| SVM (RBF) | 89.5% | 97.5% | 97.5% |
| Random Forest | 88.9% | 97.5% | **98.8%** |
| Gradient Boosting | 88.3% | 93.8% | 92.6% |

### Key Findings

- EMG-only substantially outperforms EEG-only (5-9% gap across models).
- Best result: Random Forest + EEG+EMG = 98.8% (only 2 errors out of 162).
- Fusion gains are model-dependent: LR (+3.0%), RF (+1.2%), SVM (0%), GB (-1.2%).
- Gradient Boosting is sensitive to noisy EEG features; Random Forest naturally downweights them.
- Current LOOCV is sample-level; Leave-One-Subject-Out validation is recommended as future work.
