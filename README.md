# 🦴 Bone Fracture Detection System

An AI-powered system that analyzes X-ray images and predicts whether a bone is fractured or not using a hybrid approach combining Deep Learning and Machine Learning.

---

## 🚀 Overview

This project focuses on building an intelligent diagnostic support system for bone fracture detection. It leverages deep learning models for feature extraction and machine learning classifiers for final prediction.

Multiple models were evaluated to identify the most effective combination for accurate and reliable results.

---

## 🔍 Features

- 📤 Upload X-ray images for analysis  
- 🤖 Hybrid AI model (Deep Learning + Machine Learning)  
- 🧠 Feature extraction using:
  - VGG19  
  - MobileNetV2  
  - EfficientNetB0  
- ⚙️ Classification using:
  - Support Vector Machine (SVM)  
  - Random Forest  
- 📊 Comparative analysis of multiple models  
- 🎯 Prediction with confidence scores  
- 🌐 Interactive web app built with Gradio  
- ☁️ Deployed on Hugging Face Spaces  

---

## 🧠 Key Insight

Among the evaluated models, **EfficientNetB0 combined with SVM** showed the most consistent and reliable performance, highlighting the effectiveness of hybrid deep learning approaches in medical image classification.

---

## 🛠️ Tech Stack

- Python  
- TensorFlow / Keras  
- Scikit-learn  
- OpenCV  
- NumPy  
- Gradio  

---

## 📂 Dataset

The model is trained on publicly available datasets containing X-ray images of fractured and non-fractured bones.

Example dataset:
- Human Bone Fracture Dataset (Kaggle)

👉 Add your dataset link here
/kaggle/input/datasets/mohadesehemamipour/human-bones-fractured-vs-non-fractured-dataset


