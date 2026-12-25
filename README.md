# 🌊 Underwater Image Enhancement

## 📌 Overview

Water absorbs red light first and scatters light, which leaves underwater photographs tinted and low in contrast. This project is a Python image processing pipeline that adapts its corrections to how much red an image has lost.

## ⚙️ Methodology

The image is loaded with OpenCV, converted to RGB and scaled to [0, 1]. A **cast strength** between 0 and 1 is computed from the ratio of red to the stronger of green and blue.

**Strongly tinted images (cast strength above 0)**
1. Red channel compensation using the green channel.
2. Limited gray-world white balancing.
3. A shared contrast stretch across all channels.
4. CLAHE on the lightness channel.

**Other images (cast strength of 0)**
1. Relative depth estimate from colour-channel differences.
2. Backscatter reduction, fitting `B(z) = B∞ (1 − e^(−βz))` per channel with SciPy.
3. Small depth-dependent boost to the red and green channels.
4. Limited gray-world white balancing.
5. CLAHE on the lightness channel.

## 📊 Results

Average scores on a sample of 20 images (higher is usually better):

| Metric | Original | Enhanced | Images improved |
|---|---|---|---|
| UIQM | 2.798 | 3.073 | 16 of 20 |
| UCIQE | 0.346 | 0.337 | 8 of 20 |

UIQM improved on most images, while UCIQE dropped slightly. The gains depend on the input image. These scores come from the implementation in the notebook and should not be compared directly with published values.

## 🛠️ Technologies

Python, OpenCV, NumPy, SciPy, Matplotlib

## ▶️ How to Run

1. Install the dependencies:

   ```bash
   pip install numpy opencv-python scipy matplotlib kagglehub
   ```

2. Open `underwater_image_processing.ipynb` in Jupyter or Google Colab.
3. Get the [Sea Animals Image Dataset](https://www.kaggle.com/datasets/vencerlanz09/sea-animals-image-dataste):

   ```python
   import kagglehub
   path = kagglehub.dataset_download("vencerlanz09/sea-animals-image-dataste")
   ```

4. Set `DATASET = path` and `CATEGORY` to a folder name, then run the cells in order.

## ⚠️ Limitations

- The depth estimate is based on colour, not distance, so brightly coloured objects can be placed wrongly.
- Open water can turn grey or pick up a faint pink tint after strong correction.
- Bright areas such as white coral can look close to washed out.
- There are no reference images, so PSNR and SSIM were not measured.

## 🚀 Future Improvements

- Use a learned depth model.
- Evaluate on a paired dataset such as UIEB.
- Compare against deep learning methods.

## 📚 References

The backscatter step is a simplified adaptation of Sea-thru: it splits the image
into 10 depth bins, takes the darkest 1% in each, and fits an exponential curve.

Unlike Sea-thru, this project estimates depth from colour instead of using measured
range maps, treats each colour channel separately, omits the residual term, and does
not estimate range-dependent attenuation coefficients. Strongly tinted images skip
the backscatter step.

- D. Akkaynak and T. Treibitz, "Sea-thru: A Method for Removing Water From
  Underwater Images," Proc. IEEE/CVF CVPR, 2019, pp. 1682–1691.
- C. O. Ancuti, C. Ancuti, C. De Vleeschouwer and P. Bekaert, "Color Balance and
  Fusion for Underwater Image Enhancement," IEEE Trans. Image Processing,
  27(1):379–393, 2018. (Basis for the red channel compensation.)
- K. Panetta, C. Gao and S. Agaian, "Human-Visual-System-Inspired Underwater
  Image Quality Measures," IEEE J. Oceanic Engineering, 2016. (UIQM)
- M. Yang and A. Sowmya, "An Underwater Color Image Quality Evaluation Metric,"
  IEEE Trans. Image Processing, 2015. (UCIQE)
  

## 👩‍💻 Author

**Ananya Gore**
