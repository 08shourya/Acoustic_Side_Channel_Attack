# ZeroPulse – Acoustic Side Channel Attack

## 1. Contributor and Allocation

- **Contributor:** Vaagmee
- **Student ID:** 260255
- **Assigned collection:** Zoom
- **Assigned recordings:** 0.wav, 1.wav, 2.wav
- **Notebook:** vaagmee_zp_audio.ipynb

## 2. Source and Provenance

- **Source repository:** https://github.com/JBFH-Dev/Keystroke-Datasets
- **Commit hash:** 2ecdc09b6d1868aae50813f6a6c842bdd52dab06
- **Collection:** Zoom
- **Original files:** 0.wav, 1.wav, 2.wav
- **Attribution and license:** Original recordings are from the Keystroke-Datasets repository. Refer to its LICENSE file for licensing information.

## 3. Inventory

Three original WAV recordings were inspected.

All three files were readable and had a sample rate of 32000 Hz. The recordings were mono.

| Source file | Duration (s) | Sample rate (Hz) |
|---|---:|---:|
| 0.wav | 24.832 | 32000 |
| 1.wav | 22.912 | 32000 |
| 2.wav | 23.328 | 32000 |

## 4. Method and Results

The following steps were performed in the Python notebook:

1. Imported the required Python libraries.
2. Cloned and inspected the source repository.
3. Inspected the assigned WAV recordings.
4. Loaded the original audio and calculated mean, peak amplitude and RMS.
5. Plotted the original waveforms.
6. Applied unit-RMS normalization independently to each recording.
7. Saved the normalized recordings as 32-bit floating-point WAV files.
8. Reloaded the normalized files and measured their RMS.
9. Generated a metadata CSV containing the measured values.

The normalization formula used was:

`normalized_audio = audio / rms_before`

The measured RMS after normalization was approximately 1 for all three recordings.

## 5. Quality and Reproducibility

The notebook can be rerun in Google Colab from the first cell to the last.

**Libraries used:**
- NumPy
- pandas
- SoundFile
- Matplotlib
- pathlib

The original recordings were kept unchanged. Normalized recordings and metadata were stored separately.

**Completion status:** Update this section after completing all final checks.
