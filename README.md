# Image Thresholding with OpenCV

## 📌 Overview

This project demonstrates different **image thresholding techniques** using **OpenCV** and **NumPy** in Python.

Thresholding is a fundamental image processing operation used in computer vision to convert grayscale images into binary images. It helps separate objects from the background and is widely used in segmentation, OCR, medical imaging, and preprocessing pipelines.

The notebook walks through:

- Manual thresholding using loops
- Vectorized thresholding using NumPy
- OpenCV thresholding functions
- Runtime comparisons
- Different thresholding modes
- Thresholding under noisy conditions

---

## 📂 Project Structure

```bash
.
├── 1_Thresholding.ipynb   # Main notebook
└── README.md              # Project documentation
```

---

## 🛠️ Technologies Used

- Python
- OpenCV (`cv2`)
- NumPy
- Matplotlib

---

## 📦 Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd <repository-folder>
```

Install dependencies:

```bash
pip install opencv-python numpy matplotlib
```

---

## 🚀 Running the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```bash
1_Thresholding.ipynb
```

---

## 📖 Topics Covered

### 1. Image Loading and Visualization
- Reading images using OpenCV
- Displaying images with Matplotlib

### 2. Thresholding Using For Loops
- Pixel-by-pixel binary conversion
- Understanding the basic thresholding concept

### 3. Vectorized Thresholding
- Faster implementation using NumPy operations
- Eliminates slow Python loops

### 4. OpenCV Thresholding
Using:

```python
cv2.threshold()
```

### 5. Runtime Comparison
- Manual implementation vs OpenCV implementation
- Why vectorization matters in image processing

### 6. Different Thresholding Types

The notebook demonstrates:

| Threshold Type | Description |
|---|---|
| Binary Threshold | Converts pixels above threshold to white |
| Inverse Binary | Opposite of binary threshold |
| Truncate | Values above threshold become threshold value |
| Threshold to Zero | Keeps only high-intensity pixels |
| Inverted Threshold to Zero | Keeps only low-intensity pixels |

---

## ⚡ Key Learning

One of the major takeaways from this notebook:

> Avoid Python for-loops in image processing whenever possible.

Vectorized NumPy operations and OpenCV functions are significantly faster and more efficient.

---

## 🧠 Sample OpenCV Thresholding Code

```python
ret, thresh = cv2.threshold(
    image,
    127,
    255,
    cv2.THRESH_BINARY
)
```

---

## 📸 Applications of Thresholding

- OCR preprocessing
- Edge detection preparation
- Medical image segmentation
- Object detection
- Industrial inspection systems

---

## 📈 Performance Insight

The notebook compares execution times between:

- Pure Python loops
- NumPy vectorized operations
- OpenCV optimized functions

This demonstrates how optimized libraries dramatically improve performance.

---

## 🔥 Future Improvements

Possible extensions:

- Adaptive Thresholding
- Otsu Thresholding
- Real-time webcam thresholding
- GUI sliders for dynamic threshold adjustment
- Noise reduction preprocessing

---

## 🤝 Contributing

Pull requests are welcome. Feel free to improve the notebook or add more thresholding techniques.

---

## 📜 License

This project is open-source and available under the MIT License.
