# Electroverse Project

## Contributor and allocation
Sambhav Surana (@sambhavs-vra)
- Assigned Source groups: MBPWavs {g, h}
- Notebook Name: sambhavs-vra_zp_audio.ipynb

## Source and provenance
- Repository: [click](https://github.com/JBFH-Dev/Keystroke-Datasets)
- Commit hash: 2ecdc09b6d1868aae50813f6a6c842bdd52dab06
- Recording Collection: MBPWavs
- Original Filenames: G.wav, H.wav
- Attribution and License:
  Source data: MIT License


## Inventory
- **Source Count:** 2
- **Labels:** `g`, `h`
- **File Properties (before normalization):**

| Source File | Label | Sample Rate (Hz) | Channels | Duration (s) | Type | Readable? |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `MBPWavs/G.wav` | `g` | `44100` | `2` | `21.774` | `float64` | Yes |
| `MBPWavs/H.wav` | `h` | `44100` | `2` | `22.073` | `float64` | Yes |

- **Missing Items:** None

## Method and Results

- **Notebook Cell Order:**
  1. **Cell 1:** Installed `soundfile` and imported core libraries
  2. **Cell 2:** Cloned repo into `/content` and recorded the commit hash
  3. **Cell 3:** Inspected the repository structure.
  4. **Cell 4:** Inspected some metadata.
  5. **Cell 5:** Loaded both complete original WAV files as `float64` arrays, measured initial mean (DC offset), peak absolute amplitude, and RMS, and plotted full waveforms to inspect press/release activity.
  6. **Cell 6:** Applied independent full-recording unit-RMS normalization. Saved normalized outputs as 32-bit floating-point WAVs at the original sample rate to prevent clipping peaks beyond $\pm 1.0$. Reloaded each saved WAV to verify that the measured post-reload RMS is within 10^-6 of `1.0`, plotted before/after waveform comparisons, and logged all measurements to `metadata/metadata.csv`.
  7. **Cell 7:** Validated outputs and packaged `/content/sambhavs-vra_zp` as a `.zip` archive for download.

- **Measured Results (Before -> After Reload):**

| Source File | Label | Mean Before | Peak Before | RMS Before | RMS After |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `G.wav` | `g` | `-0.000113` | `0.805620` | `0.060008` | `1.000000` |
| `H.wav` | `h` | `-0.000039` | `0.834124` | `0.050075` | `1.000000` |

## Quality and reproducibility
1. Upload the notebook into Google Colab and run.
2. A zip file with exported audio and metadata will be downloaded.