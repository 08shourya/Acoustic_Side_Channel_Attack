# Audio processing learning path

[Project overview](../README.md) · [Next lesson](02_Machine_Learning_Foundations.md)

Start with the first topic you want to review. If you covered Python and Fourier analysis in Electroverse, jump to [STFT and Mel spectrograms](#stft-and-mel-spectrograms).

## Python essentials

Use the [Python refresher](https://www.youtube.com/watch?v=YYXdXT2l-Gg&list=PL-osiE80TeTskrapNbzXhwoFUiLCjGgY7) if you need a starting point. These four skills come up throughout the project.

| Resource | Application |
| --- | --- |
| [CSV handling](https://www.youtube.com/watch?v=q5uM4VKywbA&list=PL-osiE80TeTt2d9bfVyTiXJA-UTHn6WwU&index=28) | Read and write audio metadata. |
| [Regular expressions](https://www.youtube.com/watch?v=K8L6KVGG-7o&list=PL-osiE80TeTt2d9bfVyTiXJA-UTHn6WwU&index=30) | Parse filenames and check labels. |
| [NumPy](https://www.youtube.com/watch?v=QUT1VHiLmmI) | Work with arrays of audio samples. |
| [Matplotlib](https://www.youtube.com/playlist?list=PL-osiE80TeTvipOqomVEeZ1HRrcEvtZB_) | Plot waveforms, spectrograms and confusion matrices. |

## Audio fundamentals

[Audio basics in Python](https://www.youtube.com/watch?v=n2FKsPt83_A) introduces MP3, WAV and FLAC, sampling rates, microphone recording, waveform plots and Python’s `wave` module.

Use the [audio processing playlist](https://www.youtube.com/playlist?list=PL-wATfeyAMNqIee7cH3q1bh4QJFAaeNv0) as the main course. If you know the basics, start with videos 6–9 and pay particular attention to amplitude normalisation.

## Fourier analysis

[Visual introduction to the Fourier transform](https://www.youtube.com/watch?v=spUNpyF58BY) shows how a waveform can be described in terms of its frequency components.

![Fourier transform illustration](https://hackmd.io/_uploads/HJh9qY_xXl.jpg)

## STFT and Mel spectrograms

[Short-time Fourier transform and Mel spectrograms](https://www.youtube.com/watch?v=55QWsm1itKo) explores how frequency content changes over time. The STFT analyses successive windows of audio. A Mel spectrogram groups spectral energy into bands on the Mel scale.

For a refresher on sampling and Fourier analysis, watch the first three or four videos in [this mathematics playlist](https://www.youtube.com/playlist?list=PLx7-Q20A1VYJlVLBCkuOBoBnaUdd5Qyms).

![Spectrogram illustration](https://hackmd.io/_uploads/SJBa8YOgQe.jpg)

## Filtering and feature extraction

- [High-pass, low-pass and bandpass filters](https://www.youtube.com/watch?v=autPNZ9XMa4&list=PLbqhA-NKGP6Afr_KbPUuy_yIBpPR4jzWo&index=2) explain how to retain selected frequency ranges.
- [Mel-frequency cepstral coefficients (MFCCs)](https://www.youtube.com/watch?v=SJo7vPgRlBQ&t=135s) introduce a compact representation of the spectral envelope for classification.

## Preprocessing and denoising

Follow the sequence **resampling → amplitude normalisation → bandpass filtering** in [part one](https://www.youtube.com/watch?v=Oa_d-zaUti8) and [part two](https://www.youtube.com/watch?v=szyGiObZymo). Skip part one if you have covered it already.

Finish with [FFT-based denoising](https://www.youtube.com/watch?v=s2K1JfNR7Sc). Compare the waveform and spectrum before and after filtering. Which parts of the signal changed?
