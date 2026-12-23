# 🌊 Underwater Image Enhancement and Restoration

## 📌 Project Overview

Underwater images often suffer from poor visibility, color distortion, reduced contrast, and loss of fine details due to light absorption and scattering by water particles.

This project implements a Python-based **Underwater Image Enhancement and Restoration Pipeline** that aims to improve image visibility, restore natural colors, and enhance local contrast using depth-aware image processing techniques.

The pipeline combines depth estimation, backscatter removal, attenuation estimation, radiance recovery, and post-processing techniques to produce enhanced underwater images.

## 🎯 Objectives

- Reduce the effects of underwater backscatter.
- Estimate scene depth for depth-aware restoration.
- Recover original scene colors by compensating for light attenuation.
- Improve image contrast and brightness.
- Enhance visibility and preserve underwater image details.

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Python | Core programming |
| OpenCV | Image processing and enhancement |
| NumPy | Numerical computations |
| SciPy | Nonlinear curve fitting |
| Matplotlib | Image visualization |
| MiDaS | Monocular depth estimation |

## ⚙️ Methodology

The project follows a multi-stage image restoration pipeline.

### 1. Image Acquisition and Preprocessing

- Load underwater images using OpenCV.
- Convert BGR images to RGB format.
- Normalize pixel intensities to the range [0, 1].

### 2. Depth Estimation

Depth information is used to estimate the distance of scene objects from the camera.

The project supports:
- MiDaS-based monocular depth estimation.
- A lightweight depth proxy for cases where a pretrained model is not used.

### 3. Backscatter Estimation and Removal

Backscatter occurs when light is scattered by suspended particles and reaches the camera without reflecting from the objects.

The backscatter component is estimated using an exponential model:

\[
B(z)=B_{\infty}(1-e^{-\beta z})
\]

Where:
- \(B(z)\): Estimated backscatter at depth \(z\).
- \(B_{\infty}\): Maximum backscatter intensity.
- \(\beta\): Backscatter model coefficient.
- \(z\): Scene depth.

Depth-based pixel grouping and percentile estimation are used to obtain fitting samples. Nonlinear curve fitting estimates the model parameters for individual RGB channels.

The estimated backscatter is subtracted from the input image:

\[
D=I-B
\]

### 4. Local Illumination Estimation

Local illumination is estimated using Gaussian smoothing to obtain a spatially varying illumination approximation.

This helps in estimating the direct-light component used during attenuation estimation.

### 5. Attenuation Estimation

Light intensity decreases as it travels through water due to absorption and scattering.

The attenuation coefficient is estimated using the direct signal, local illumination, and depth information.

\[
\beta=-\frac{\ln(D/E)}{z}
\]

Where:
- \(D\): Direct signal.
- \(E\): Estimated local illumination.
- \(z\): Scene depth.

### 6. Scene Radiance Recovery

The original scene radiance is approximated by compensating for attenuation:

\[
J=D \times e^{\beta z}
\]

This helps recover image information lost during underwater light transmission.

### 7. Image Enhancement and Post-processing

The recovered image undergoes additional enhancement operations:

**Gray-World White Balancing**
- Corrects underwater color casts.
- Balances the average RGB channel intensities.

**CLAHE (Contrast Limited Adaptive Histogram Equalization)**
- Enhances local image contrast.
- Improves visibility of underwater details.
- Limits excessive contrast amplification.

**Gamma Correction**
- Adjusts image brightness using a nonlinear power-law transformation.
- Improves visibility in darker regions.

## 🔄 Overall Pipeline

```text
       Input Underwater Image
                 |
                 v
       Image Preprocessing
                 |
                 v
          Depth Estimation
                 |
                 v
        Backscatter Estimation
                 |
                 v
         Backscatter Removal
                 |
                 v
      Local Illumination Estimation
                 |
                 v
         Attenuation Estimation
                 |
                 v
       Scene Radiance Recovery
                 |
                 v
         Gray-World White Balance
                 |
                 v
                 CLAHE
                 |
                 v
          Gamma Correction
                 |
                 v
          Enhanced Image
```

## 📂 Project Structure

```text
Underwater-Image-Enhancement/
│
├── underwater_enhance_pro.py
│
├── input/
│   └── underwater_image.jpg
│
├── output/
│   └── enhanced_image.jpg
│
├── depth_map.jpg
│
├── notebooks/
│   └── underwaterimgproject.ipynb
│
└── README.md
```

*The structure above is a suggested organization; adjust filenames and folders to match your repository.*

## 💻 Installation

Clone the repository:

```bash
git clone <YOUR_REPOSITORY_URL>
cd Underwater-Image-Enhancement
```

Install the required dependencies:

```bash
pip install numpy opencv-python scipy matplotlib pillow
```

For optional MiDaS-based depth estimation, install a compatible PyTorch version.

## ▶️ Execution

### Without MiDaS

```bash
python underwater_enhance_pro.py \
    --input input/underwater_image.jpg \
    --output output/enhanced_image.jpg \
    --visualize
```

### With MiDaS

```bash
python underwater_enhance_pro.py \
    --input input/underwater_image.jpg \
    --output output/enhanced_image.jpg \
    --use-depth \
    --visualize
```

Note: MiDaS may require an internet connection to download pretrained model files on the first run.

## 📊 Results

The pipeline aims to improve:
- Underwater color balance.
- Image contrast and brightness.
- Visibility of objects and background details.
- Overall visual quality of underwater images.

Add your original and enhanced image comparisons below.

### Before Enhancement

![Original Underwater Image](images/before.png)

### After Enhancement

![Enhanced Underwater Image](images/after.png)

## ⚠️ Limitations

- Monocular depth estimation provides relative depth rather than guaranteed metric depth.
- The depth proxy is heuristic and does not represent physically accurate scene geometry.
- Backscatter estimation relies on assumptions about the darkest pixels at different depths.
- Attenuation and illumination estimates may be sensitive to depth-map quality and scene lighting.
- Results may vary depending on water conditions, image quality, and scene characteristics.

## 🚀 Future Improvements

- Improve depth estimation using more accurate depth models.
- Implement more robust physical parameter estimation.
- Incorporate underwater datasets for quantitative evaluation.
- Compare results using PSNR, SSIM, and underwater image quality metrics.
- Explore deep-learning-based underwater image enhancement.
- Optimize the pipeline for real-time underwater image processing.

## 👩‍💻 Author

**Ananya Gore**

Underwater Image Processing | Computer Vision | Python

