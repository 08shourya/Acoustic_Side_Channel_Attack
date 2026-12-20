# ZeroPulse – Audio Dataset Preparation

## 1. Contributor and Allocation

- **Contributor:** Meha Jain
- **Collection:** Zoom
- **Assigned recordings:** u.wav, v.wav
- **Labels:** u, v

## 2. Dataset Source and Provenance

- **Repository:** https://github.com/JBFH-Dev/Keystroke-Datasets
- **Commit hash:** 2ecdc09b6d1868aae50813f6a6c842bdd52dab06
- **Collection used:** Zoom
- **Original recordings:** u.wav, v.wav
- **Attribution:** Dataset obtained from the repository linked above.
- **License:** Refer to the LICENSE file in the original repository.

## 3. Dataset Inventory

Two recordings from the Zoom collection were assigned and processed.

| Original file | Label | Sample rate | Duration | Array shape | Data type |
|---|---|---|---|---|---|
| u.wav | u | 32000 Hz | 24.480 s | (783360,) | float64 |
| v.wav | v | 32000 Hz | 24.032 s | (769024,) | float64 |

Both recordings are mono audio files, represented by one-dimensional arrays.

## 4. Method and Results

### 4.1 Audio Inspection

Both original WAV files were loaded using the SoundFile library as float64 arrays.

For each recording, the following properties were inspected:
- Sample rate
- Duration
- Array shape and data type
- Mean amplitude
- Peak absolute amplitude
- Root Mean Square (RMS) amplitude

Complete waveform plots were generated for both recordings to visually inspect their amplitude variations over time. The original recordings were kept unchanged.

### 4.2 RMS Normalization

Each recording was normalized independently using unit-RMS normalization.

The normalization formula used was:

    normalized_audio = audio / RMS(audio)

where:

    RMS(audio) = sqrt(mean(audio ** 2))

The normalized recordings were saved as 32-bit floating-point WAV files using their original sampling rates.

### 4.3 Results

| Recording | RMS before | RMS after normalization |
|---|---:|---:|
| u.wav | 0.0016932387 | 0.9999999999 |
| v.wav | 0.0016719296 | 0.9999999993 |

Both recordings achieved an RMS value within the required absolute tolerance of 0.000001 from 1.

The normalized waveform plots retained the overall shape and timing of the original recordings, while showing a larger amplitude scale.

The small differences between the expected RMS value of 1 and the measured saved values are due to floating-point precision during file storage.

## 5. Quality Checks and Reproducibility

- Both assigned recordings were successfully loaded and inspected.
- Neither recording was found to be silent or invalid.
- Each recording was normalized independently.
- The saved WAV files were reloaded to verify their RMS values.
- Both recordings passed the RMS verification tolerance of 0.000001.
- Original recordings were not modified.
- Normalized recordings were saved separately in the audio directory.
- Metadata for both recordings was exported to metadata.csv.

The processing was performed in Google Colab using Python, NumPy, Pandas, SoundFile, and Matplotlib.

The notebook contains the code and intermediate results required to reproduce the processing steps.

### 5.1 Library Versions

- **numpy:** 2.4.6
- **pandas:** 2.2.3
- **soundfile:** 0.14.0
- **matplotlib:** 3.10.0
