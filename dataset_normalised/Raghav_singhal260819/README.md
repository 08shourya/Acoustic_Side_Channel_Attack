# ZeroPulse — Dataset Preparation and Audio Normalization

## 1. Contributor and Allocation
- **Name:** Raghav Singhal
- **Roll Number:** 260819
- **Handle:** `raghav_singhal`
- **Track / Assignment:** ELECTROVERSE '26-27 / TRACK 1 / SP + ML + EMBEDDED SYSTEMS (`ZP01-ZP02`)
- **Assigned Recording Collection:** `MBPWavs` (Phone recording collection)
- **Assigned Source Groups (Keys):** `o` and `p` (2 complete original recordings)
- **Notebook Filename:** `raghav_singhal_zp_audio.ipynb`
- **Submission Folder:** `raghav_singhal_zp/`

## 2. Source and Provenance
- **Repository URL:** `https://github.com/JBFH-Dev/Keystroke-Datasets`
- **Git Commit Hash (`HEAD`):** `2ecdc09b6d1868aae50813f6a6c842bdd52dab06`
- **Recording Collection:** `MBPWavs` (Phone recording collection — recorded using an iPhone 13 mini placed next to a 16-inch M1 Pro MacBook Pro on top of a microfibre cloth, 25 presses per key)
- **Original Filenames:** `MBPWavs/O.wav`, `MBPWavs/P.wav`
- **Attribution:**
  - Dataset: *Keystroke-Datasets* (`JBFH-Dev`, Harrison, Toreini, and Mehrnezhad, 2023, *"A Practical Deep Learning-Based Acoustic Side Channel Attack on Keyboards"*).
  - Waveform theory reference: Compagno, Conti, Lain, and Tsudik (2017), *"Don't Skype & Type! Acoustic Eavesdropping in Voice-Over-IP"*, Section 4.1.1, p. 4, Figure 3.
- **License & Redistribution:** **MIT License** (`LICENSE` in repository root). Raw repository files were kept completely unchanged. Normalized audio files are included only where redistribution is permitted under the MIT License with attribution retained.

## 3. Inventory
- **Actual Source Count:** 2 assigned original WAV recordings
- **Labels (lowercase):** `o`, `p`
- **Missing or Unreadable Items:** None (`2/2` recordings are readable, finite, and non-silent)

| Source File | Label | Sample Rate (Hz) | Channels | Frame Count | Duration (s) | WAV Format / Subtype | Loaded Array Shape | Loaded Dtype |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `MBPWavs/O.wav` | `o` | 44100 | 2 (Stereo) | 932,712 | 21.149932 | WAV / `FLOAT` (32-bit IEEE float) | `(932712, 2)` | `float64` |
| `MBPWavs/P.wav` | `p` | 44100 | 2 (Stereo) | 952,337 | 21.594943 | WAV / `FLOAT` (32-bit IEEE float) | `(952337, 2)` | `float64` |

## 4. Method and Results

### Cell Execution Order
1. **Cell 1 (`Install and import tools` — starter code as given):** Install `soundfile`, import `Path`, `sys`, `numpy`, `pandas`, `soundfile`, and `matplotlib.pyplot`, and print working directory and Python executable.
2. **Cell 2 (`Clone directly from GitHub` — starter code as given):** Clone `https://github.com/JBFH-Dev/Keystroke-Datasets.git` into `/content/Keystroke-Datasets`, list files (`LICENSE`, `MBPWavs`, `README.md`, `Zoom`), and print `HEAD` commit hash (`2ecdc09b6d1868aae50813f6a6c842bdd52dab06`).
3. **Cell 3 (`Inspect the repository` — starter code as given):** List repository entries, count `.wav` files in `MBPWavs` and `Zoom`, and print the first 1,200 characters of `README.md`.
4. **Cell 4 (`Inspect the file information` — starter code as given):** Run `sf.info(path)` on each assigned original recording (`MBPWavs/O.wav` and `MBPWavs/P.wav`).
5. **Cell 5 (`Inspect complete recordings` — independent implementation):** Load assigned original WAVs unmodified as `float64`, check finiteness/non-silence, measure `mean_before`, `peak_before`, and `rms_before`, display summary table, and plot complete waveforms alongside zoomed ~0.30 s qualitative burst views.
6. **Cell 6 (`Normalization and verification` — independent implementation):** Sanity-check against the PDF worked example, apply unit-RMS normalization ($x_{\text{norm}} = x / \text{RMS}(x)$) with zero/non-finite guards, verify $|\text{RMS} - 1.0| \le 10^{-6}$, plot original vs. normalized waveforms, export 32-bit floating-point WAVs (`subtype='FLOAT'`) at 44,100 Hz, reload from disk to measure `rms_after`, write `metadata/metadata.csv`, and validate CSV/WAV consistency.
7. **Cell 7 (`Validate and export` — starter code as given):** Archive `/content/raghav_singhal_zp` as `raghav_singhal_zp.zip` via `shutil.make_archive` and download via `google.colab.files.download`.

### Environment & Library Versions
- **Execution Environment:** Google Colab CPU runtime (Python 3.x) with `soundfile` (installed via `%pip install -q soundfile`), `numpy`, `pandas`, and `matplotlib`.
- **Verification Environment:** Python `3.10.16`, NumPy `1.26.3`, pandas `2.0.0`, Matplotlib `3.6.0`.

### Waveform Observations & DSP Explanation
- **Press/Release Peak Structure:** Both recordings contain 25 cleanly separated repeated keystroke bursts spaced ~0.82–0.84 s apart over ~21.15–21.59 s against a low background floor (quiet-segment RMS ~0.00038 for `o` and ~0.00101 for `p`). In zoomed ~0.30 s views (qualitative inspection only; no segmentation performed), each burst begins with a crisp, high-amplitude **press transient** followed by ~150–200 ms of damped low-frequency chassis/surface oscillation, while a separate discrete **release peak** is subtle and partially blended into the decay tail (consistent with the caveat in Compagno et al. 2017, Section 4.1.1 that press/release separation can be less distinct under phone recording conditions).
- **DC Offset & Channel Balance:** Near-zero means (`0.0000184025` for `o`, `0.0000879985` for `p`) confirm negligible DC offset. Both recordings are true stereo (inter-channel correlation ~0.80–0.82) with Channel 0 slightly louder than Channel 1 due to microphone geometry.
- **Unit-RMS Scaling & Float32 Storage:** Scaling each complete recording by $1 / \text{RMS}_{\text{before}}$ ($23.7185\times$ for `o`, $15.4868\times$ for `p`) preserves exact timing, relative waveform shape, and stereo channel ratio. Because keystroke bursts have a high crest factor, unit-RMS peak amplitudes reach **12.9631** (`o`) and **10.2199** (`p`), well beyond $\pm 1.0$. Storing outputs as 32-bit IEEE float WAV (`subtype='FLOAT'`) prevents the severe clipping that integer PCM would cause.

### Measured Results (`metadata/metadata.csv`)

| Source File | Collection | Label | Output File | Sample Rate (Hz) | Duration (s) | Array Shape | Dtype | Mean Before | Peak Before | RMS Before | RMS After (Reloaded) | Peak After | `|RMS_after - 1|` | Quality Status |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `MBPWavs/O.wav` | `MBPWavs` | `o` | `audio/MBPWavs_O_norm.wav` | 44100 | 21.149932 | `(932712, 2)` | `float64` | 0.0000184025 | 0.5465396643 | 0.0421612098 | 1.0000000001 | 12.963093 | `7.15e-11` | `ok` |
| `MBPWavs/P.wav` | `MBPWavs` | `p` | `audio/MBPWavs_P_norm.wav` | 44100 | 21.594943 | `(952337, 2)` | `float64` | 0.0000879985 | 0.6599082947 | 0.0645710176 | 0.9999999999 | 10.219884 | `1.08e-10` | `ok` |

### Limitations
- Global scalar RMS normalization preserves the natural inter-channel amplitude difference between stereo channels rather than normalizing each channel independently.
- No denoising, DC-offset removal, filtering, or keystroke segmentation was applied, in accordance with the assignment scope.
- Press/release peak visibility is documented qualitatively only and does not independently identify key labels.

## 5. Quality and Reproducibility

### How to Rerun the Notebook
1. Upload `raghav_singhal_zp_audio.ipynb` to Google Colab and connect to a standard **CPU runtime** (no GPU required).
2. Execute **Runtime -> Run all** (Cells 1 through 7 sequentially).
3. Place `README.md` and the executed `raghav_singhal_zp_audio.ipynb` into `/content/raghav_singhal_zp/`, then run Cell 7 to download `raghav_singhal_zp.zip`.

### Verification Checks Performed
- **Worked-Example & Math Verification:** Verified `compute_rms()` and `unit_rms_normalize()` against the assignment's Page 5 worked example (`[0.2, -0.2, 0.4, -0.4]`).
- **Exact CSV Schema:** Verified single-line 13-column header (`source_file,collection,label,output_file,sample_rate_hz,duration_s,array_shape,dtype,mean_before,peak_before,rms_before,rms_after,quality_status`), Unix LF line endings, and properly quoted array shapes (`"(932712, 2)"`, `"(952337, 2)"`).
- **Reloaded Unit-RMS Accuracy:** Both normalized WAVs were saved as 32-bit IEEE float (`FLOAT`), reloaded from disk, and verified within $|\text{RMS} - 1.0| \le 10^{-6}$ (actual errors: `7.15e-11` and `1.08e-10`, sample-level correlation `1.000000000000000`).
- **Inventory & Integrity:** Confirmed 2 output WAVs for 2 assigned inputs, lowercase labels, no duplicate CSV rows, all samples finite, and original recordings kept strictly unchanged.
- **Observed Issues:** None.
- **Completion Status:** Complete and verified.