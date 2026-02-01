Handwritten Digit Recognizer using CNN

 📌 Project Overview
This project implements a Convolutional Neural Network (CNN) to recognize handwritten digits (0–9) using the MNIST dataset. The model is trained using deep learning techniques and achieves high accuracy on unseen test data.

 Technologies Used
- Python
- TensorFlow / Keras
- Convolutional Neural Networks (CNN)
- MNIST Dataset
- NumPy, Matplotlib

 Dataset
The MNIST dataset consists of:
- 60,000 training images
- 10,000 testing images  
Each image is a 28×28 grayscale handwritten digit.

 Model Architecture
- Conv2D (32 filters)
- MaxPooling2D
- Conv2D (64 filters)
- MaxPooling2D
- Fully Connected Dense Layer
- Softmax Output Layer

 Results
- Test Accuracy: ~98%
- Efficient and stable training over 5 epochs

How to Run the Project
```bash
pip install -r requirements.txt
python digit_recognizer.py
