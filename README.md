# ClearPixel – Deep Learning Image Denoising

ClearPixel is a Deep Learning project that removes artificial Gaussian noise from images using a custom **Convolutional Autoencoder** built with TensorFlow and Keras.

## Overview

The model takes a noisy image as input and learns to reconstruct its clean version. It is trained from scratch using CIFAR-10, without pretrained models or transfer learning.

## Model Architecture

The project uses an Encoder–Bottleneck–Decoder architecture:

- **Encoder:** Extracts image features using Conv2D and MaxPooling layers.
- **Bottleneck:** Learns a compressed image representation.
- **Decoder:** Reconstructs the image using Upsampling and Conv2D layers.
- **Output:** Generates a denoised RGB image.

## Dataset

- **Dataset:** CIFAR-10
- **Total images:** 60,000
- **Image dimensions:** 32 × 32 × 3
- **Training:** 45,000 images
- **Validation:** 5,000 images
- **Testing:** 10,000 images

Gaussian noise is artificially added to clean images to generate noisy-clean training pairs.

## Technologies Used

- Python
- TensorFlow & Keras
- NumPy
- Matplotlib
- CIFAR-10

## Training Configuration

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Mean Squared Error |
| Batch Size | 128 |
| Epochs | 10 |
| Noise Standard Deviation | 0.15 |

## Training Results

- Training Loss: **0.0038**
- Validation Loss: **0.0036**

## Getting Started

Install dependencies:

```bash
pip install tensorflow numpy matplotlib
```

Open and run `ClearPixel_Development.ipynb` in Google Colab or Jupyter Notebook.

The notebook handles dataset loading, preprocessing, noise generation, model construction, training and evaluation.

## Project Objective

To explore how Convolutional Autoencoders can learn image representations and perform image denoising through supervised Deep Learning.

## Future Improvements

- Experiment with different noise levels.
- Improve reconstruction quality.
- Evaluate on higher-resolution images.
- Develop an interactive image-denoising application.
