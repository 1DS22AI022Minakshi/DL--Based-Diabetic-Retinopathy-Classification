# 🧠 DL-Based-Diabetic-Retinopathy-Classification
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![Deep Learning](https://img.shields.io/badge/Deep-Learning-red)
![CNN](https://img.shields.io/badge/Model-CNN-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

DeepDR-Classifier is a **deep learning–based medical image classification project** designed to detect **Diabetic Retinopathy (DR)** from retinal fundus images using CNNs and hybrid ML models.

---

## 📌 Project Overview

Diabetic Retinopathy is a leading cause of vision loss among diabetic patients.  
This project leverages **Convolutional Neural Networks (CNNs)** to automatically extract image features and evaluate multiple classification techniques to predict the presence and severity of DR.

---

## 📂 Dataset

- Retinal fundus images labeled by DR severity
- Images preprocessed using:
  - Resizing
  - Normalization
  - Train–test split
- *(Dataset source: Kaggle / APTOS / specify if known)*

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:** NumPy, Pandas, OpenCV  
- **Deep Learning:** TensorFlow / Keras  
- **Machine Learning:** scikit-learn  
- **Visualization:** Matplotlib, Seaborn  

---

## 🧠 Models Implemented

- CNN (Baseline)
- CNN + SVM
- CNN + K-Nearest Neighbors
- CNN + Decision Tree
- CNN + Gaussian Naive Bayes

---

## 📊 Model Performance

| Model | Training Accuracy | Test Accuracy |
|------|------------------:|--------------:|
| CNN | 94.49% | **72.35%** |
| CNN + SVM | 99.50% | 71.88% |
| CNN + KNN | 86.48% | 72.22% |
| CNN + Decision Tree | 99.50% | 64.09% |
| CNN + Gaussian NB | 35.09% | 31.47% |

✔ CNN baseline showed the best generalization  
✔ Hybrid models showed mixed performance  

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

---

## 🗂️ Project Structure


