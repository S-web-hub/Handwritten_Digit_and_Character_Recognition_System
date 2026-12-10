# Handwritten Digit Recognition System

A deep learning project that reads handwritten digits (0-9) from images using a Convolutional Neural Network (CNN).

## Dataset
**MNIST**, loaded from Keras: 60,000 training images and 10,000 test images (28 x 28, grayscale). Pixel values are scaled to 0-1.

## Features
- Trains a CNN on handwritten digits
- Removes noise from scanned images
- Separates multiple digits in one image
- Predicts each digit with a confidence score
- Lets you upload your own image

## How It Works
1. **Preprocessing:** Blurring, Otsu thresholding and morphological opening
2. **Segmentation:** Contour detection finds each digit, left to right
3. **Resizing:** Each digit is centred in a 28 x 28 image
4. **Prediction:** The CNN identifies the digit

## Results
Test accuracy on MNIST: **99.10%**

## Tech Stack
Python, TensorFlow/Keras, OpenCV, NumPy, Matplotlib, Seaborn, scikit-learn

## How to Run
1. Open the Colab notebook using the link above
2. Run all cells in order
3. Upload an image with dark digits on a white background

## Future Scope
- Add alphabet recognition using the EMNIST dataset
