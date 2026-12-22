# ZeroPulse: Dataset preparation and audio normalisation

## Contributor and allocation
- Contributor: Saksham Awasthi (Roll No. 260901, GitHub: sakshamawasthi2610)
- Assigned source groups: Phone recordings (MBPWavs), keys 3, 4 and 5
- Notebook: `saksham_awasthi_zp_audio.ipynb` (Google Colab, CPU runtime)

## Source and provenance
- Repository: https://github.com/JBFH-Dev/Keystroke-Datasets
- Commit hash: `2ecdc09b6d1868aae50813f6a6c842bdd52dab06`
- Collection: MBPWavs (phone recordings made with an iPhone 13 mini placed next to a 16-inch M1 Pro MacBook Pro on a microfibre cloth)
- Original files used: `MBPWavs/3.wav`, `MBPWavs/4.wav`, `MBPWavs/5.wav`
- Attribution: the recordings come from the Keystroke-Datasets repository, which accompanies the paper "A Practical Deep Learning-Based Acoustic Side Channel Attack on Keyboards".
- License: MIT License, Copyright (c) 2023 Josh. The MIT license permits copying, modification and distribution as long as the copyright and permission notice are kept, so the normalised audio, which is derived from these recordings, is included here with this attribution.

## Inventory
Three original recordings were assigned. All were readable and none were rejected. All are stereo (2 channels), 44100 Hz, 32-bit float WAV.

| File | Duration | Frames | Peak before | RMS before | RMS after |
|------|----------|--------|-------------|------------|-----------|
| 3.wav | 21.4744 s | 947021 | 0.800907 | 0.052436 | 1.0 |
| 4.wav | 20.8765 s | 920652 | 0.763919 | 0.053049 | 1.0 |
| 5.wav | 21.8951 s | 965575 | 0.483553 | 0.034413 | 1.0 |

## Method and results
- Cell order: install and imports, clone the dataset, inspect the repository, list the files, inspect file information, inspect the recordings (mean, peak, RMS and full waveform plots), normalise and verify, check results, license and library versions.
- Library versions: Python 3.13.18, NumPy 2.4.6, pandas 2.2.3, SoundFile 0.14.0, Matplotlib 3.10.0.
- Each recording was loaded in full and its mean, peak and RMS were measured. Unit-RMS normalisation divides every sample by the original RMS. Because the files are stereo, one RMS was computed over both channels and the same factor was applied to both, so the channel balance is unchanged.
- Scale factors were roughly 19.1 (3.wav), 18.9 (4.wav) and 29.1 (5.wav). After normalisation the largest peaks are about 14 to 15 in absolute value, so values exceed +/-1; this is allowed because the output is a 32-bit float WAV at the original 44100 Hz sample rate.
- Each output was saved, reloaded from disk and its RMS measured again. All three reloaded RMS values were 1.0 within the 0.000001 tolerance.
- Press and release peaks are not clearly resolved in the full-length plots; each keystroke appears as one burst.

## Quality and reproducibility
- To rerun: open the notebook in Google Colab on a CPU runtime and run all cells in order. The dataset is cloned directly from GitHub, so no upload is needed, and the raw repository is never modified. Outputs are written to `/content/saksham_awasthi_zp`.
- Checks performed: all assigned files exist and read correctly; sample rate and array shape of each output match the original; the RMS after reloading is within 0.000001 of 1; `metadata.csv` has one row per original file.
- Observed issues: none. No files were empty, unreadable or rejected.
- Limitations: the before/after comparison plots show channel 0 only for these stereo files.
- Status: complete. All three assigned recordings were normalised and verified.

## Contents
- `audio/`: normalised full recordings (`MBPWavs_3_norm.wav`, `MBPWavs_4_norm.wav`, `MBPWavs_5_norm.wav`)
- `metadata/metadata.csv`: one measurement row per original file
- `saksham_awasthi_zp_audio.ipynb`: the Colab notebook