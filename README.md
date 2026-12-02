# Human Activity Recognition Using LSTM

## Project Overview
This project focuses on Human Activity Recognition (HAR) using smartphone accelerometer data and a Long Short-Term Memory (LSTM) neural network.

The model analyzes time-series sensor readings from the X, Y, and Z axes to classify six human activities.

## Activities Recognized
- Walking
- Jogging
- Upstairs
- Downstairs
- Sitting
- Standing

## Dataset
- Dataset: WISDM
- Input features: X-axis, Y-axis, Z-axis
- Window size: 50 time steps
- Window overlap: 50%

## Model Architecture
- Input layer: 50 × 3
- LSTM layer 1: 64 units
- Dropout: 0.3
- LSTM layer 2: 32 units
- Dropout: 0.3
- Dense layer: 32 neurons
- Output layer: 6 neurons with Softmax

**Total trainable parameters:** 31,078

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 80.11% |
| Macro Precision | 73.98% |
| Macro Recall | 79.12% |
| Macro F1-score | 74.58% |
| Weighted F1-score | 81.70% |

## Repository Contents
- LSTM notebook
- Trained model (if shared separately)
- Scaler and activity label mapping
- Confusion matrix
- Training accuracy graph
- Training loss graph

## Limitations
The current experiment evaluates six WISDM activity classes. Lying activity and phone-placement generalization have not been evaluated.

## Author
Developed as part of a Human Activity Recognition academic project.
