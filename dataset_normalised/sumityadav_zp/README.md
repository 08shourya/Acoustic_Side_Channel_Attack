# ZeroPulse audio assignment

## 1. Contributor and allocation
Name: Sumit Yadav
Collection: MBPWavs, keys M and N
Notebook: sumityadav_zp_audio.ipynb

## 2. Source and provenance
Repository: https://github.com/JBFH-Dev/Keystroke-Datasets
Commit: 2ecdc09b6d1868aae50813f6a6c842bdd52dab06
libraries version: 3.13.18 (main, Oct 26 2026, 15:28:15) [GCC 13.3.0]
2.4.6 2.2.3 0.14.0 3.10.0
 
Original files: M.wav,N.wav
License: MIT, Copyright (c) 2023 Josh (see LICENSE_dataset.txt)
The audio in audio/ is derived from the original recordings (unit-RMS scaled). Originals were not modified.

## 3. Inventory
2 source files, labels m and n. 44100 Hz, stereo.
M shape (914294, 2), N shape (836932, 2). No missing or unreadable files.

## 4. Method and results
Cell order: install/imports, clone, inspect, load and measure, normalize, save and reload, CSV.
RMS is computed over both channels together.
M: rms_before =0.06564463896991946 , rms_after = 1.0000000000609344
N: rms_before =0.04892298401613402 , rms_after = 0.9999999999823185
Saved as 32-bit float WAV at the original sample rate, because peaks go above 1 after scaling.
Limitations: no segmentation, press/release peaks described qualitatively only.

## 5. Quality and reproducibility
To rerun: open the notebook in Google Colab and run all cells in order.
Checks: RMS after reload within 1e-6 of 1, sample rate unchanged, CSV matches saved files.
Issues observed: None
Status: complete
