# 🚦 Traffic Sign Classifier

A convolutional neural network (CNN) that classifies road signs into 43 categories, trained on the [German Traffic Sign Recognition Benchmark (GTSRB)](https://benchmark.ini.rub.de/gtsrb_news.html) dataset.

---

## Overview

This project uses TensorFlow/Keras to build, train, and evaluate a CNN for traffic sign image classification. Images are loaded, resized, and fed into a multi-layer convolutional network that outputs a predicted sign category.

---

## Model Architecture

| Layer | Details |
|---|---|
| Conv2D | 32 filters, 3×3 kernel, ReLU |
| MaxPooling2D | 2×2 pool |
| Conv2D | 64 filters, 3×3 kernel, ReLU |
| MaxPooling2D | 2×2 pool |
| Flatten | — |
| Dense | 256 units, ReLU |
| Dropout | 0.5 rate |
| Dense | 128 units, ReLU |
| Dense (output) | 43 units, Softmax |

- **Optimizer:** Adam  
- **Loss:** Categorical Crossentropy  
- **Epochs:** 10  
- **Train/Test Split:** 60% / 40%  
- **Input Shape:** 30 × 30 × 3 (RGB)

---

## Requirements

- Python 3.8+
- TensorFlow
- OpenCV (`cv2`)
- NumPy
- scikit-learn

Install dependencies:

```bash
pip install tensorflow opencv-python numpy scikit-learn
```

---

## Dataset Structure

The data directory must follow this structure, with one subdirectory per category (numbered `0` through `42`):

```
data_directory/
├── 0/
│   ├── img1.png
│   └── img2.png
├── 1/
│   └── img1.png
...
└── 42/
    └── img1.png
```

The GTSRB dataset already follows this format and can be downloaded [here](https://benchmark.ini.rub.de/gtsrb_news.html).

---

## Usage

**Train and evaluate (without saving):**
```bash
python traffic.py data_directory
```

**Train, evaluate, and save the model:**
```bash
python traffic.py data_directory model.h5
```

| Argument | Description |
|---|---|
| `data_directory` | Path to the dataset folder |
| `model.h5` | *(Optional)* Filename to save the trained model |

---

## Output

During training, you'll see per-epoch accuracy and loss. After training, the model is evaluated on the test set:

```
Epoch 1/10 ...
Epoch 10/10 ...
loss: 0.XXXX - accuracy: 0.XXXX
Model saved to model.h5.   ← only if a filename was provided
```

---

## Project Structure

```
.
├── traffic.py      # Main script
├── README.md
└── data_directory/ # Your dataset (not included)
```

---

## License

This project is for educational purposes. Dataset usage is subject to the [GTSRB terms](https://benchmark.ini.rub.de/gtsrb_news.html).
