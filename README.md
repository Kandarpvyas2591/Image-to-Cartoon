# 🖼️ Image to Cartoon Converter

Transform your photos into fun, cartoon-style images using OpenCV and Python! This project demonstrates how to apply edge detection, color quantization, and noise reduction to create a cartoon effect on any image.

---

## ✨ Features

- **Edge Detection:** Highlights the outlines in your image for a sketch-like effect.
- **Color Quantization:** Reduces the color palette for a smooth, cartoonish look.
- **Noise Reduction:** Cleans up the image for a polished finish.
- **Easy Customization:** Tweak parameters for unique results.

---

## 🚀 How It Works

1. **Read the Image:** Load your photo and display it.
2. **Create Edge Mask:** Detect edges to outline important features.
3. **Reduce Color Palette:** Simplify colors for a cartoon style.
4. **Reduce Noise:** Smooth the image while preserving edges.
5. **Combine:** Overlay edges on the color-quantized image for the final cartoon effect.

---

## 🛠️ Requirements

- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib

Install dependencies:

```bash
pip install opencv-python numpy matplotlib
```

---

## 📒 Usage

1. Place your image (e.g., `test_image.jpg`) in the project folder.
2. Open and run the notebook `Image_to_cartoon.ipynb`.
3. Adjust parameters like `line_size`, `blur_value`, and `k` for different effects.

---

## 📷 Example

|                Original Image                |             Cartoonified Image              |
| :------------------------------------------: | :-----------------------------------------: |
| ![Original](https://i.imgur.com/8Km9tLL.jpg) | ![Cartoon](https://i.imgur.com/2yaf2wb.jpg) |

---

## 💡 Tips

- Experiment with different images and parameters for best results.
- Try using higher resolution images for more detail.

---

## 🌟 Credits

Created with ❤️ using Python and OpenCV.

---

## 📬 Feedback

Feel free to open issues or submit pull requests to improve this project!
