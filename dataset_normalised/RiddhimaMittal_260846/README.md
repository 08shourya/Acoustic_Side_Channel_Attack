# ZeroPulse Audio Dataset Preparation

## 1. Contributor and Allocation

Contributor: Riddhima Mittal

Assigned source group: Zoom

Assigned recordings:
- m.wav (label: m)
- n.wav (label: n)

Notebook: riddhima_zp_audio.ipynb

## 2. Source and Provenance

Repository:
https://github.com/JBFH-Dev/Keystroke-Datasets

Git commit hash:
2ecdc09b6d1868aae50813f6a6c842bdd52dab06

Recording collection: Zoom
Original files: m.wav, n.wav

## 3. Inventory

Assigned recordings:
- m.wav
- n.wav

Both recordings were successfully loaded and inspected.

Original recording properties:
- Sample rate: 32000 Hz
- Format: WAV

| File | Duration (s) | Array Shape |
|------|-------------|-------------|
| m.wav | 24.128 | (772096,) |
| n.wav | 22.464 | (718848,) |

## 4. Method and Results

The notebook follows the procedure given in the assignment.

Normalization was performed using:

    x_normalized = x / RMS(x)

Measured results:

| File | RMS Before | RMS After |
|------|------------|-----------|
| m.wav | 0.00156224 | 1.00000000 |
| n.wav | 0.00180640 | 1.00000000 |

Normalization was applied to the complete recordings.

## Cell 5

*01*

*File: m.wav*
- Sample rate: 32000
- Duration: 24.128 seconds
- Array shape: (772096,)
- Data type: float64

*File: n.wav*
- Sample rate: 32000
- Duration: 22.464 seconds
- Array shape: (718848,)
- Data type: float64

*02*

*File: m*
- Mean: -8.284571316261191e-08
- Peak amplitude: 0.02978515625
- RMS: 0.0015622423155772591

<img width="1331" height="393" alt="image" src="https://github.com/user-attachments/assets/bf398f89-fd37-427e-841b-4d529f36809e" />

*File: n*
- Mean: -1.1886117125508453e-06
- Peak amplitude: 0.0379638671875
- RMS: 0.0018063959142237934

<img width="1331" height="393" alt="image" src="https://github.com/user-attachments/assets/52b62b78-7b2a-4447-822a-615669595305" />


*03*

As we can see from the plots, both recordings show clearly distinguishable keystrokes. n.wav has a higher peak amplitude (0.03796 compared to 0.02979) and RMS (0.001806 compared to 0.001562) than m.wav.

Libraries and versions:

- Python: 3.13.18
- NumPy: 2.4.6
- Pandas: 2.2.3
- SoundFile: 0.14.0
- Matplotlib: 3.10.0
- Librosa: 0.11.0

## 5. Quality and Reproducibility

Quality checks performed: Both original WAV files were successfully loaded.
- Both recordings were mono with a sample rate of 32000 Hz and contained visible keystroke activity.
- Saved WAV files were reloaded for verification.

Completion status:
Both assigned recordings were successfully processed,
normalized, saved and verified.
