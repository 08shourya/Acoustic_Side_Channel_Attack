# ZeroPulse — Dataset Preparation and Audio Normalization

## 1. Contributor and Allocation

* **Name / GitHub Handle:** Tejas Raj (`tejasraj787-hue`)
* **Assigned Collection:** `MBPWavs` (Phone recording collection)
* **Assigned Keys:** `u`, `v`
* **Notebook Name:** `TejasRaj_zp_audio.ipynb`
* **Submission Folder:** `TejasRaj_zp/`

## 2. Source and Provenance

* **Repository URL:** https://github.com/JBFH-Dev/Keystroke-Datasets
* **Commit Hash:** `2ecdc09b6d1868aae50813f6a6c842bdd52dab06`
* **Recording Collection:** `MBPWavs` (iPhone 13 mini placed next to a 16-inch M1 Pro MacBook Pro on top of a microfibre cloth)
* **Original Filenames:**
  * Key `u`: `MBPWavs/U.wav`
  * Key `v`: `MBPWavs/V.wav`
* **Attribution & License:** Dataset sourced from `JBFH-Dev/Keystroke-Datasets` (see repository `LICENSE` and `README.md`). Methodology references Section 4.1.1 of *Don't Skype & Type! Acoustic Eavesdropping in Voice-Over-IP* (Compagno, Conti, Lain, and Tsudik, 2017). Original raw recordings were kept unmodified.

## 3. Inventory

* **Repository Counts:** 36 WAV files in `MBPWavs`, 36 WAV files in `Zoom`.
* **Total Assigned Source Files:** 2
* **Labels:** `u`, `v`
* **Missing or Unreadable Items:** None (both assigned WAV files verified readable via `soundfile.info`).

| Label | Source File | Sample Rate (Hz) | Channels | Frame Count | Duration (s) | Array Shape | File Subtype / Loaded Dtype | Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `u` | `U.wav` | `44100` | `2` | `961306` | `21.798322` | `(961306, 2)` | `FLOAT` (32-bit) / `float64` | Readable |
| `v` | `V.wav` | `44100` | `2` | `865943` | `19.635896` | `(865943, 2)` | `FLOAT` (32-bit) / `float64` | Readable |

## 4. Method and Results

### Notebook Cell Order

1. **Cell 1:** Install `soundfile` and import Python tools (`pathlib`, `sys`, `numpy`, `pandas`, `soundfile`, `matplotlib.pyplot`).
2. **Cell 2:** Clone `JBFH-Dev/Keystroke-Datasets` into `/content` and record the Git commit hash (`2ecdc09b6d1868aae50813f6a6c842bdd52dab06`).
3. **Cell 3:** Inspect repository structure, count WAV files in `MBPWavs` and `Zoom`, and preview the dataset `README.md`.
4. **Cell 4:** Inspect header metadata (`sf.info`) for `MBPWavs/U.wav` and `MBPWavs/V.wav`.
5. **Cell 5:** Load full waveforms, verify finite sample values, report sample rate, duration, array shape, and dtype, measure pre-normalization mean, peak amplitude, and RMS, and plot the original stereo waveforms.
6. **Cell 6:** Apply unit-RMS amplitude normalization ($x_{\text{norm}} = x / \text{RMS}(x)$) with a zero-RMS guard, save outputs as 32-bit floating-point WAV (`subtype='FLOAT'`) at `44100 Hz`, reload saved WAVs to verify $\vert{}\text{RMS}_{\text{after}} - 1.0\vert{} \le 10^{-6}$, plot before/after comparisons, and export `metadata/metadata.csv`.
7. **Cell 7:** Archive `/content/TejasRaj_zp` into `TejasRaj_zp.zip` and download it via `google.colab.files`.

### Normalization Results

| Label | Source File | Output File | Mean Before | Peak Before | RMS Before | Peak After | RMS After (Reloaded) | Quality Status |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `u` | `U.wav` | `audio/MBPWavs_U_norm.wav` | `-0.00001811` | `0.74375021` | `0.04406024` | `16.880304` | `1.00000000` | `pass` |
| `v` | `V.wav` | `audio/MBPWavs_V_norm.wav` | `-0.00005370` | `0.63004595` | `0.05322814` | `11.836709` | `1.00000000` | `pass` |

### Observations and Limitations

* **Amplitude Scaling:** Unit-RMS normalization scales the effective amplitude (RMS) of both recordings to `1.0` (within the $10^{-6}$ tolerance) while preserving the timing and relative shape of the waveforms.
* **Floating-Point Representation:** Because unit-RMS scaling increased the peak amplitudes well beyond $\pm 1.0$ (`16.880304` for `U.wav` and `11.836709` for `V.wav`), outputs were saved as 32-bit floating-point WAVs (`subtype='FLOAT'`) to prevent clipping that would occur in integer PCM storage.
* **DC Offset:** Both original recordings have near-zero mean values (`-0.00001811` for `U.wav`, `-0.00005370` for `V.wav`), indicating negligible DC offset.
* **Scope:** Complete recordings remain intact; no segmentation, event extraction, filtering, or denoising was performed.

## 5. Quality and Reproducibility

* **How to Rerun:** Open `TejasRaj_zp_audio.ipynb` in Google Colab (CPU runtime, `/usr/bin/python3`) and execute Cells 1 through 7 in sequential order.
* **Checks Performed:**
  * Verified repository clone and commit hash.
  * Confirmed both assigned files exist, are readable, non-empty, and contain only finite values.
  * Applied zero-RMS guard before division.
  * Reloaded both saved normalized WAVs and confirmed RMS tolerance ($\vert{}\text{RMS}_{\text{after}} - 1.0\vert{} \le 10^{-6}$).
  * Verified `metadata/metadata.csv` headers and row count (2 rows matching 2 source WAVs).
* **Observed Issues:** None.
* **Completion Status:** Complete (`TejasRaj_zp.zip` generated and downloaded).