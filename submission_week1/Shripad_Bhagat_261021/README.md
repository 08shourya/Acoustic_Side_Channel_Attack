# ZeroPulse: Dataset preparation and audio normalization (ZP01-ZP02)

## Contributor and allocation
- Name: Shripad Bhagat (Roll No. 261021), GitHub: shri-labs123
- Allocation: Phone recordings (MBPWavs), source keys y and z (2 source groups)
- Notebook: `shripad_bhagat_zp_audio.ipynb`

## Source and provenance
- Repository: https://github.com/JBFH-Dev/Keystroke-Datasets
- Commit hash: `2ecdc09b6d1868aae50813f6a6c842bdd52dab06`
- Collection: MBPWavs (phone recordings)
- Original files: `MBPWavs/Y.wav`, `MBPWavs/Z.wav`
- Attribution: dataset recorded for "A Practical Deep Learning-Based Acoustic Side Channel Attack on Keyboards" (JBFH-Dev). Per the dataset README, the phone recordings were made with an iPhone 13 mini placed next to a 16-inch M1 Pro MacBook Pro.
- License: MIT License, Copyright (c) 2023 Josh. Only the normalized derivatives are included here; the original recordings are not redistributed. The copyright and permission notice apply to the source data.

## Inventory
| Source file | Label | Sample rate | Channels | Frames | Duration | Subtype |
|---|---|---|---|---|---|---|
| Y.wav | y | 44100 Hz | 2 | 975961 | 22.131 s | 32-bit float |
| Z.wav | z | 44100 Hz | 2 | 920840 | 20.881 s | 32-bit float |

Both assigned files were found and readable. There were no missing, empty, unreadable, silent or non-finite files. Each file is a complete recording of repeated presses of one documented key.

## Method and results
Cell order: (1) install and import, (2) clone dataset, (3) inspect repository, (4) `sf.info` for the assigned files, (5) load, measure and plot the original recordings, (6) normalize, save, reload, verify and write the CSV.

- Both recordings are stereo and the channels were preserved. One RMS was computed over all samples of both channels, and the same gain (1 / RMS) was applied to both channels.
- Output: 32-bit float WAV at the original 44100 Hz sampling rate. Each output was reloaded and its RMS re-measured (tolerance 0.000001).

| File | Mean before | Peak before | RMS before | RMS after (reloaded) |
|---|---|---|---|---|
| Y.wav | -5.57e-05 | 0.7405 | 0.049646 | 0.99999999996 |
| Z.wav | -1.08e-05 | 0.5118 | 0.035668 | 0.99999999996 |

- Peaks rise to about 15 (Y) and 14 (Z) after normalization. Unit RMS is not unit peak, and the float WAV stores these values without clipping.
- Library versions: Python 3.13.18, numpy 2.4.6, pandas 2.2.3, soundfile 0.14.0, matplotlib 3.10.0.
- Limitations: normalization changes amplitude only (no denoising or filtering). Waveform observations are qualitative; no letter was inferred from the signal and no individual keystrokes were isolated.

## Quality and reproducibility
- To rerun: open the notebook in Google Colab on a CPU runtime and run all cells in order. The dataset is cloned from GitHub, so no manual upload is needed.
- Checks: RMS after reloading is within 1e-6 of 1; sample rate, channel count and array shape match the originals; CSV rows match the saved WAV files.
- Observed issues: none.
- Status: complete. 2 normalized WAVs and 2 CSV rows.
