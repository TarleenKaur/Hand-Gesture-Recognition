# Hand Gesture Recognition using CNN

This project implements a hand gesture recognition system using a Convolutional Neural Network (CNN).
The model can recognize five hand gestures: Yes, No, OK, Stop, and "I".
It also supports real-time gesture detection using a webcam.

## Technologies Used
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Scikit-learn

## Dataset
The dataset was sourced from Kaggle (Leap Motion Hand Gesture Dataset).
Due to size and licensing constraints, the dataset is not included in this repository.
[Dataset link](https://www.kaggle.com/datasets/gti-upm/leapgestrecog)

## Features
- Image-based gesture classification
- Real-time webcam gesture detection
- High test accuracy on controlled data

## How to Run
1. Install required libraries from `requirements.txt`
2. Open the Jupyter notebook
3. Run all cells sequentially
4. Execute the webcam cell and press 'Q' to quit

## Results
The model successfully detects hand gestures in real time under proper lighting and background conditions.

## Future Scope
- Add more gestures
- Improve real-time robustness
- Deploy as a web or mobile application
