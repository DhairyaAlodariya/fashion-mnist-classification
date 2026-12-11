# Fashion MNIST Image Classification

> A TensorFlow/Keras deep-learning notebook that trains a dense neural network to classify Fashion MNIST images into 10 clothing categories.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Google Colab](https://img.shields.io/badge/Run%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)

## Overview

Fashion MNIST is a benchmark dataset of 70,000 28×28 grayscale images. This notebook covers loading and normalizing data, training a fully connected classifier, evaluating it on held-out data, and visualizing predictions.

## Dataset

| Split | Images |
| --- | ---: |
| Training | 60,000 |
| Test | 10,000 |
| Image size | 28 × 28 grayscale |
| Classes | 10 |

Classes: `T-shirt/top`, `Trouser`, `Pullover`, `Dress`, `Coat`, `Sandal`, `Shirt`, `Sneaker`, `Bag`, and `Ankle boot`.

## Model Architecture

```text
28 × 28 image
   ↓
Flatten
   ↓
Dense (128, ReLU)
   ↓
Dense (64, ReLU)
   ↓
Dense (10, Softmax)
```

## Repository Structure

```text
fashion-mnist-classification/
├── Fashion_MNIST_Image_Classification.ipynb  # Training and evaluation notebook
├── Sample_example.png                        # Prediction output preview
└── README.md
```

## Run the Notebook

### Google Colab

1. Open `Fashion_MNIST_Image_Classification.ipynb` in Google Colab.
2. Run the setup cell to install the required libraries.
3. Run the remaining cells in order to train and evaluate the model.

### Local Jupyter Environment

```bash
git clone https://github.com/DhairyaAlodariya/fashion-mnist-classification.git
cd fashion-mnist-classification

python -m venv .venv
```

```powershell
.\.venv\Scripts\Activate.ps1
```

```bash
pip install tensorflow matplotlib numpy scikit-learn jupyter
jupyter notebook Fashion_MNIST_Image_Classification.ipynb
```

## Learning Outcomes

- Preparing image data for a neural network.
- Building and compiling a Keras `Sequential` model.
- Training and evaluating a multi-class classifier.
- Interpreting model predictions with labelled examples.

## Sample Output

![Fashion MNIST prediction example](Sample_example.png)

## License

This project is intended for educational and portfolio use.
