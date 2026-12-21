# ZeroPulse — Dataset Preparation and Audio Normalization

## Contributor and allocation
- **Handle:** `08shourya` (Shourya Bansal)
- **Assigned source groups (2):** `Zoom` collection — keys `q` and `r` (`Zoom/q.wav`, `Zoom/r.wav`)
- **Notebook:** `08shourya_zp_audio.ipynb`

## Source and provenance
- **Repository:** https://github.com/JBFH-Dev/Keystroke-Datasets
- **Commit hash:** `2ecdc09b6d1868aae50813f6a6c842bdd52dab06`
- **Collection:** `Zoom` (recorded using Zoom's built-in meeting recorder)
- **Original filenames:** `Zoom/q.wav`, `Zoom/r.wav`
- **Attribution & license:** JBFH-Dev `Keystroke-Datasets` (*"A Practical Deep Learning-Based Acoustic Side Channel Attack on Keyboards"*), MIT License (redistribution permitted with attribution).

## Inventory
- **Source count:** 2 complete recordings (kept intact, no segmentation)
- **Labels:** `q`, `r`
- **Missing or unreadable items:** None
- `Zoom/q.wav` — 32,000 Hz, 1 channel (mono), 747,520 frames, 23.36 s, `PCM_16`, loaded shape `(747520,)`, `float64`
- `Zoom/r.wav` — 32,000 Hz, 1 channel (mono), 777,216 frames, 24.288 s, `PCM_16`, loaded shape `(777216,)`, `float64`

## Method and results
- **Cell order:** Cell 1 (install/import libraries) -> Cell 2 (sparse-clone repo and record commit hash) -> Cell 3 (check repo files and README) -> Cell 4 (inspect headers with `sf.info`) -> Cell 5 (load raw audio, measure mean/peak/RMS, plot original waveforms) -> Cell 6 (unit-RMS scaling `x / RMS`, check `|RMS - 1| <= 0.000001`, save 32-bit `FLOAT` WAVs, reload and re-measure RMS, plot comparisons, export `metadata/metadata.csv`) -> Cell 7 (zip and download submission folder).
- **Environment:** Google Colab CPU runtime — Python 3, NumPy, pandas, SoundFile, Matplotlib.
- **Measured results:**
  - `Zoom/q.wav` -> `audio/zoom_q_norm.wav`
    - Mean before: `-7.689407427017002e-07` | Peak before: `0.101318359375`
    - RMS before: `0.0013529006754193316` | RMS after (reloaded): `1.0000000013855865`
  - `Zoom/r.wav` -> `audio/zoom_r_norm.wav`
    - Mean before: `-1.3813121202592007e-06` | Peak before: `0.03350830078125`
    - RMS before: `0.001705704211633865` | RMS after (reloaded): `1.000000000355996`
- **Notes and limitations:** Dividing by RMS brings each recording to unit RMS while keeping timing and relative waveform shape unchanged. Because transient peaks exceed `±1.0` after unit-RMS scaling, outputs were saved as 32-bit `FLOAT` WAVs to avoid integer PCM clipping. Full recordings were kept unsegmented with no denoising or key inference.

## Quality and reproducibility
- **How to rerun:** Open `08shourya_zp_audio.ipynb` in Google Colab (CPU runtime) and run Cells 1–7 in order.
- **Checks performed:** Verified file readability, non-empty finite arrays, non-zero RMS before scaling, duplicate-free CSV with exact required header, 32-bit `FLOAT` output subtype, preserved 32,000 Hz sample rate, and reloaded RMS within `0.000001` of `1.0`. The raw cloned repository was not modified.
- **Observed issues:** None.
- **Completion status:** Complete.