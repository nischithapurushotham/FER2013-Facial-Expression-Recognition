# FER2013 Facial Expression Recognition using CNN & Transfer Learning

A deep learning project for **Facial Expression Recognition (FER)** using the **FER2013 dataset**. This project compares a **Custom Convolutional Neural Network (CNN)** with **MobileNetV2 Transfer Learning** and incorporates **Explainable AI (XAI)** techniques such as **Grad-CAM** and **SHAP** to interpret model predictions.

---

## Project Overview

The objective is to automatically classify human facial expressions into one of seven emotion categories using grayscale facial images.

### Emotion Classes

- Angry
- Disgust
- Fear
- Happy
- Neutral
- Sad
- Surprise

---

## Dataset

**Dataset:** FER2013

- Total Images: **35,887**
- Training Images: **28,709**
- Test Images: **7,178**
- Image Size: **48 × 48 (Grayscale)**

Dataset Link:

https://www.kaggle.com/datasets/msambare/fer2013

---

## Project Pipeline

1. Load FER2013 dataset
2. Data preprocessing
3. Data augmentation
4. Train Custom CNN
5. Train MobileNetV2
6. Model evaluation
7. Explain predictions using Grad-CAM & SHAP

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- OpenCV
- SHAP
- Scikit-learn

---

## Model Architectures

### Custom CNN

- 3 Convolution Layers
- Max Pooling
- Dropout
- Dense Layer
- Softmax Output

### MobileNetV2

- ImageNet Pre-trained Backbone
- Transfer Learning
- Global Average Pooling
- Dense Classifier

---

## Results

| Model | Test Accuracy | Macro AUC |
|--------|--------------|-----------|
| Custom CNN | **55.43%** | **0.859** |
| MobileNetV2 | **48.91%** | ~0.87 |

The Custom CNN achieved better accuracy while using significantly fewer parameters.

---

## Explainable AI (XAI)

### Grad-CAM

Visualizes which facial regions contribute to the prediction.

Examples:
- Happy → Mouth
- Angry → Eyebrows
- Surprise → Eyes
- Sad → Lower Face

### SHAP

Provides pixel-level feature importance and explains positive and negative contributions towards each prediction.

---

## Evaluation Metrics

- Accuracy
- Loss
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix
- Classification Report

---

## Repository Structure

```
FER2013-Facial-Expression-Recognition/
│
├── dataset/
├── notebooks/
├── models/
├── figures/
├── proposal/
├── presentation/
├── report/
├── README.md
```

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/FER2013-Facial-Expression-Recognition.git
```

2. Download the FER2013 dataset from Kaggle.

3. Place the dataset inside the project folder.

4. Install the required libraries.

```bash
pip install -r requirements.txt
```

5. Open the notebook and run all cells.

---

## Future Improvements

- Fine-tune MobileNetV2
- Handle class imbalance using advanced sampling methods
- Experiment with EfficientNet and Vision Transformers
- Deploy the model as a web application using Streamlit

---

## Author

**Nischitha Purushotham**

M.Sc. Data Science

University of Europe for Applied Sciences
