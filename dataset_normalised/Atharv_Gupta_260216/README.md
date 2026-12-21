## Contributor and allocation
- Contributor: Atharv Gupta (`atharvdebugs`)
- Assigned source groups: MBPWavs (keys 'c' and 'd')
- Notebook: Atharv_Gupta_zp_audio.ipynb

## Source and provenance
- Repository URL: https://github.com/JBFH-Dev/Keystroke-Datasets.git
- Commit hash: 2ecdc09b6d1868aae50813f6a6c842bdd52dab06
- Recording collection: `MBPWavs`
- Original filenames: `C.wav`, `D.wav`
- Attribution and license: recorded as part of "A Practical Deep Learning-Based Acoustic Side Channel Attack on Keyboards". Licensed under the MIT License — Copyright (c) 2023 Josh. Redistribution and modification are permitted provided the copyright and permission notices are retained.

## Inventory
- Source count: 2 recordings (`C.wav`, `D.wav`)
- Labels: `c`, `d`
- File properties & validation: Tracked in `metadata.csv` with 13 columns (`source_file`, `collection`, `label`, `output_file`, `sample_rate_hz`, `duration_s`, `array_shape`, `dtype`, `mean_before`, `peak_before`, `rms_before`, `rms_after`, `quality_status`).
- Missing or unreadable items: The files were found readable. They were guarded prior to CSV export via array validity, zero-RMS silence checks, and normalization-output checks; any rejected files concerns have been recorded in the metadata.

## Method and results
- Cell order: Sequential execution through cells 1-7: installed and imported libraries, accessed required input resources, plotted waveforms, rms normalised, metadata csv created
- Library versions: Python 3 (Colab runtime),
numpy: 2.4.6
matplotlib: 3.10.0
soundfile: 0.14.0
pandas: 2.2.3.
- Two stereo audio files were used as input. Their waveforms were analysed and the rms was normalised to 1. 
- Measured RMS before/after: The initial rms for the two audio datasets were approximately '0.044160' and '0.037428' which were normalised to '1.0' each with a tolerance of 10<sup>-6</sup>.

## Quality and reproducibility
- How to rerun: Open the notebook in Google Colab with CPU runtime, and run all the cells in order.
- Checks performed: The resultant normalised wav files were found to have the characteristics as expected and satisfied the rms tolerance rate.
- Observed issues: Addressed any observed issues and is currently working fine.
- Completion status: Complete with 2 output .wav files and metadata csv with 2 rows, along with the original IPython Notebook file.
