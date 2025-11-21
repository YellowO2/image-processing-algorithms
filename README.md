# Image Processing & Computer Vision Algorithms

This repository contains my implementations/experiments with basic computer vision techniques. The goal was to understand how different algorithms handle dirty real-world data (noise, uneven lighting, and distortion).

## Project Structure

### 1. Adaptive Document Segmentation (OCR Pre-processing)
**File:** `01_Adaptive_Thresholding_OCR.ipynb`

Comparison of Standard global thresholding (Otsu) vs. Local Adaptive for text extraction.
*   **Methods:** Otsu, Niblack, and Sauvola Thresholding.

### 2. Stereo Vision & Depth Estimation
**File:** `02_Stereo_Depth_Estimation.ipynb`

Implemented a block-matching algorithm to generate disparity maps from stereo image pairs (Left/Right), enabling depth estimation.
*   **Algorithm:** Sum of Squared Differences (SSD) with a sliding window.

### 3. Noise Filtering & Frequency Domain Analysis
**File:** `03_Noise_Filtering_Analysis.ipynb`

An analysis of how different filters handle specific types of image noise.
*   **Spatial Filtering:** Compared **Gaussian** vs. **Median** filters.
*   **Frequency Domain (FFT):** Used Fourier Transform to visualize and remove periodic interference patterns (diagonal lines) by masking specific peaks in the frequency spectrum.

## Tech Stack
Python, OpenCV, NumPy, Matplotlib (for histogram and signal visualization), Scikit-Image