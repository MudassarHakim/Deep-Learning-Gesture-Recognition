# Deep Learning Gesture Recognition for Smart TVs

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![Keras](https://img.shields.io/badge/Keras-2.x-red.svg)

> A computer vision and deep learning project to recognize five distinct hand gestures for smart TV control, utilizing Convolutional Neural Networks (CNN) combined with Recurrent Neural Networks (RNN).

## 📖 Project Overview

Imagine a smart TV capable of recognizing user gestures without a remote control. This project aims to bring that vision to life by developing a deep learning model capable of accurately predicting five specific hand gestures. 

The architecture leverages a hybrid approach:
1. **Conv2D Network:** Extracts feature vectors from each frame (image) of the gesture video.
2. **RNN-Based Network (LSTM/GRU):** Processes the sequence of extracted feature vectors to capture temporal patterns across frames.
3. **Softmax Classifier:** Predicts the final gesture class.

## 🧠 Model Architectures Explored

Throughout the project progression, several architectures and hyperparameters were experimented with to optimize accuracy and mitigate overfitting:

- **Model 1:** CNN with LSTM (Baseline, 30 frames) - *Overfitting observed*
- **Model 2:** CNN with LSTM (Reduced hyperparameters) - *Underfitting observed*
- **Model 3:** CNN with LSTM (Reduced frames) - *Consistently improving but overfitting*
- **Model 4:** CNN with GRU - *Marginal overfitting*
- **Model 5:** CNN with LSTM (Modified Augmentation Technique - Rotation) - *Improved validation accuracy*
- **Model 6:** CNN with LSTM (Transfer Learning with MobileNet) - *Very high training accuracy, limited validation accuracy due to frozen weights*
- **Model 7:** CNN with LSTM (Trainable weights of Transfer Learning) - *High accuracy but increased training time*
- **Model 8: CNN with GRU (Trainable weights of Transfer Learning) - 🏆 Final Model**

### 🎯 Final Model Performance
The final selected model is **Model 8**, utilizing a combination of **MobileNet (Transfer Learning) and GRU** with trainable weights, demonstrating remarkable performance and generalizing well without overfitting.
* **Training Accuracy:** **99.40%**
* **Validation Accuracy:** **97.00%**

## 📂 Repository Contents

- `Gesture_Recognition_Project_MrudhulKommana_MudassarHakim.ipynb`: The main Jupyter Notebook containing the full data pipeline, custom `ModelBuilder` class, model definitions, training code, and execution logs.
- `Write_up_GestureRecognition.docx`: Comprehensive write-up and detailed findings of the project.
- `final_model.h5`: The saved weights/model file of the best-performing architecture (Model 8).
- `findings.csv`: Summary of model performances and observations.

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/MudassarHakim/Deep-Learning-Gesture-Recognition.git
   cd Deep-Learning-Gesture-Recognition
   ```
2. Install the required dependencies (TensorFlow, Keras, NumPy, Pandas, Matplotlib, OpenCV/imageio).
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Gesture_Recognition_Project_MrudhulKommana_MudassarHakim.ipynb
   ```
4. Run the cells sequentially to observe data preprocessing, model building, and training outputs. Note that training the models from scratch requires the dataset and significant compute resources (GPU recommended).

## 👥 Contributors

* **Mrudhul Kommana**
* **Mudassar Hakim**
