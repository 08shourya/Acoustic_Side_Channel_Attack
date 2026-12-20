# ZeroPulse Audio Preprocessing

## 1. Contributor Details
- Name: Kartik Kumar
- Roll Number: 260520
- Assigned Collection: MBPWavs
- Assigned Keys: 9, a, b

## 2. Source and Provenance
- Dataset: JBFH-Dev/Keystroke-Datasets
- Repository: https://github.com/JBFH-Dev/Keystroke-Datasets
- Commit: 2ecdc09b6d1868aae50813f6a6c842bdd52dab06
- Collection: MBPWavs
- Original Files: 9.wav, A.wav, B.wav

## 3. Audio Inventory
- 9.wav: 44100 Hz, stereo, 22.923469 seconds
- A.wav: 44100 Hz, stereo, 21.531497 seconds
- B.wav: 44100 Hz, stereo, 20.879728 seconds

## 4. Processing Method
- Loaded complete original WAV recordings without segmentation.
- Measured mean, peak amplitude and RMS.
- Visualized original waveforms.
- Applied independent unit-RMS normalization to each recording.
- Preserved the original sample rate and stereo channel count.
- Saved normalized audio as 32-bit floating-point WAV files.
- Verified saved-file RMS with an absolute tolerance of 0.000001.

## 5. Results
All three recordings passed RMS verification.

- MBPWavs_9_norm.wav: RMS approximately 1.0
- MBPWavs_A_norm.wav: RMS approximately 1.0
- MBPWavs_B_norm.wav: RMS approximately 1.0

## 6. Quality Status
- All three recordings were accepted.
- No silent or unreadable recordings were encountered.
- Original dataset files were not modified.

## 7. Reproducibility
The notebook kartik_kumar_zp_audio.ipynb contains the audio loading,
inspection, visualization, normalization, verification and metadata
generation steps.

## 8. Attribution and License
Source dataset and its attribution/license terms are those provided
by JBFH-Dev/Keystroke-Datasets at the commit listed above.
Please consult the source repository for the applicable license
and redistribution conditions.
