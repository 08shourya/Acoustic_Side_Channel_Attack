# Acoustic Side-Channel Attacks on Keyboards

**Electronics Club, IIT Kanpur · Electroverse 2026–27**<br>
Track 1 · Signal Processing, Machine Learning and Embedded Systems

How much information about a keystroke survives when its sound passes through a video call? This project studies keyboard acoustics under two recording conditions and examines what the differences mean for typing privacy.

## Dataset and license

We use a subset of [JBFH-Dev/Keystroke-Datasets](https://github.com/JBFH-Dev/Keystroke-Datasets), released alongside [*A Practical Deep Learning-Based Acoustic Side Channel Attack on Keyboards*](https://arxiv.org/abs/2308.01074) by Joshua Harrison, Ehsan Toreini and Maryam Mehrnezhad (2023).

The [normalised dataset](data_normalised/) contains **43 WAV recordings**. Each recording contains repeated presses of one key. The file count therefore differs from the number of individual keystrokes.

| Collection | Recording condition | WAV files | Sample rate | Channels |
| --- | --- | ---: | ---: | --- |
| MBPWavs | Local microphone | 25 | 44.1 kHz | Stereo |
| Zoom | Video call | 18 | 32 kHz | Mono |

Each file has a root mean square (RMS) amplitude of 1 across all samples and channels. Peak amplitude can exceed 1 after RMS normalisation. The [metadata CSV](data_normalised/metadata.csv) records the current repository-relative path, sample rate, channel count, duration in seconds, RMS, absolute peak and mean amplitude for each file.

## Research plan

| Phase | Research question | Planned methods |
| --- | --- | --- |
| ZeroPulse | How do the recordings differ in time and frequency? | Examine waveforms, Fourier spectra, short-time Fourier transforms, Mel spectrograms and MFCCs. |
| LockIn | How do classical and neural models compare? | Establish a random forest baseline and compare it with a compact convolutional neural network (CNN). |
| Endgame | Does additional model capacity justify its cost? | Compare compact and larger CNNs under clean, noisy and reverberant conditions. Evaluate privacy countermeasures. |

For the model comparison, we plan to vary network depth and width and report the trainable parameter count, peak memory use and inference time alongside accuracy. We will use the same evaluation data and hardware for each comparison. If two models perform similarly, we will prefer the smaller model for embedded use.

## Accuracy targets and evaluation

Our proposed goal is to match the [published study](https://arxiv.org/abs/2308.01074) under comparable conditions. These figures are **research targets**. The team has yet to report test results.

| Recording condition | Published accuracy | Proposed top-1 accuracy target |
| --- | ---: | ---: |
| Local microphone | 95% | ≥ 95% |
| Zoom | 93% | ≥ 93% |

Top-1 accuracy is the percentage of test keystrokes for which the model’s first prediction matches the recorded key. We will also report macro F1 and per-key sample counts so that performance on less frequent keys remains visible.

The current subset covers different keys in each collection. A direct comparison of the two scores could therefore reflect differences in key coverage as well as recording conditions. We need matching key sets and independent test recordings for each key before drawing conclusions about the effect of Zoom. Until then, results on this subset will be labelled exploratory.

## Helpful Resources

1. [Audio processing learning path](Lecture_Notes/01_Audio_Processing.md) — Python, Fourier analysis, spectrograms, filtering and denoising.
2. [Machine learning foundations](Lecture_Notes/02_Machine_Learning_Foundations.md) — softmax and cross-entropy homework, gradient descent, KNN and SVMs.

## Tasks & Background Reading

- [Task 1 — Audio preparation](Task_1/ZeroPulse_Assignment.pdf)
- [Task 2 — Iris classification exercise](Task_2/ZeroPulse_Week2_Iris_Task.pdf)
- [Background reading](Research_paper/)

The planned Python stack includes NumPy, SciPy, librosa, pandas, Matplotlib, scikit-learn and PyTorch.

## Responsible use

Use public research datasets or recordings made with informed consent. Keep passwords, private messages and other sensitive input out of recordings and demonstrations.
