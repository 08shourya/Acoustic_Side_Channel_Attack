# ZeroPulse Assignment 1 — pranika

## Contributor and allocation
- Name/Handle: pranika
- Assigned collection and keys: MBPWavs — s, t (S.wav, T.wav)
- Notebook: pranika_zp_audio.ipynb

## Source and provenance
- Dataset repo: https://github.com/JBFH-Dev/Keystroke-Datasets
- Commit hash: 2ecdc09b6d1868aae50813f6a6c842bdd52dab06
- Collection: MBPWavs

## Inventory
- Inspected 2 stereo WAV files (S.wav and T.wav) at 44100 Hz without modifying raw files.

## Method and results
- Calculated one RMS across both stereo channels, scaled each file to unit RMS, saved as 32-bit float WAV preserving stereo channels, reloaded it, and verified reloaded RMS is within 1e-6 of 1.0.
- Saved measurements in metadata/metadata.csv.

## Quality and reproducibility
- Run notebook cells in order on a Colab CPU runtime.
