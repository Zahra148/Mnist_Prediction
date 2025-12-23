# MNIST Digit Recognition

This project is a handwritten digit recognition system built using a Convolutional Neural Network (CNN) trained on the MNIST dataset. The trained model is deployed using a Gradio web interface, allowing users to upload an image of a handwritten digit and receive a prediction.

---

## Project Development

The project was developed in two main stages:

1. **Model Training**  
   - The MNIST dataset was used to train a CNN for digit classification (0–9).
   - Image preprocessing includes grayscale conversion, normalization, and resizing to 28×28 pixels.
   - After training, the model was saved in `.h5` format for reuse.

2. **Application Development**  
   - A Gradio-based web application was created to load the trained model.
   - The app accepts an uploaded image, preprocesses it, and passes it to the model.
   - The predicted digit is displayed as output.

---

## How the Project Runs

1. The application starts by loading the trained CNN model (`mnist_cnn_model.h5`).
2. A user uploads an image of a handwritten digit through the web interface.
3. The image is preprocessed to match the MNIST format.
4. The CNN model predicts the digit class (0-9).
5. The predicted result is shown to the user.

---
