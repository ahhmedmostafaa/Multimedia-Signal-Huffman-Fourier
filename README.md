# Multimedia Signal Processing: Huffman Coding & Fourier Analysis

Two independent multimedia/signal processing implementations: a lossless data compression algorithm (Huffman Coding) and an interactive frequency-domain signal analyzer (Fourier Transform).

## 1. Huffman Coding — Lossless Compression
A from-scratch implementation of Huffman's classic compression algorithm:
- Builds a frequency table of input symbols using `Counter`
- Constructs a binary Huffman tree via a min-heap (lower-frequency symbols merged first)
- Generates variable-length binary codes (shorter codes for more frequent symbols)
- Encodes input data into a compressed bitstring and decodes it back losslessly

## 2. Interactive Fourier Transform Analyzer
A GUI tool for exploring signals in the frequency domain:
- User inputs a sample rate, amplitude, and frequency for a synthetic sine wave
- Computes the **Fast Fourier Transform (FFT)** of the generated signal via SciPy
- Plots the resulting frequency spectrum interactively

## Tech Stack
- Python
- NumPy, SciPy (`scipy.fft`)
- Matplotlib
- Tkinter (GUI for the Fourier analyzer)
- Jupyter Notebook

## Files
- `Huffman multimedia project.ipynb`
- `FourierTransformAnalyzer.ipynb`

## How to Run
```bash
pip install numpy scipy matplotlib
jupyter notebook
```

## Roadmap
- [ ] Add a compression ratio benchmark for Huffman coding (original size vs encoded size)
- [ ] Let the Fourier analyzer accept real audio/image input instead of only a synthetic sine wave
- [ ] Merge both tools into a single "multimedia toolkit" with a simple CLI or unified GUI
