# CAPTCHA Recognition using Deep Learning (CNN)

<p align="center">
  <img src="images/banner.png" alt="Project Banner" width="850"/>
</p>

## 📌 Overview

This project implements a **Deep Learning-based CAPTCHA Recognition System** using **Convolutional Neural Networks (CNNs)** and **OpenCV** for image preprocessing.

The objective is to automatically recognize multi-character CAPTCHA images by applying image preprocessing techniques followed by a CNN-based multi-character prediction model. The project demonstrates how modern computer vision techniques can be used to recognize text-based CAPTCHAs and evaluates the effectiveness of deep learning for this task. :contentReference[oaicite:2]{index=2}

---

## 🚀 Features

- Image preprocessing using OpenCV
- Grayscale conversion
- Binary thresholding
- Morphological operations (Erosion)
- Dataset preparation
- CNN-based CAPTCHA recognition
- Multi-character prediction
- Model evaluation using TensorFlow/Keras

---

## 🛠 Tech Stack

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

---

# 📂 Project Structure

```
Captcha-Recognition-using-CNN/
│
├── notebooks/
│   ├── railway_captcha.ipynb
│   └── circle_captcha.ipynb
│
├── images/
│   ├── original.png
│   ├── grayscale.png
│   ├── threshold.png
│   ├── erosion.png
│   ├── dataset_samples.png
│   └── predictions.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🧠 Methodology

The complete recognition pipeline consists of the following steps:

```
CAPTCHA Image
      │
      ▼
Load Image
      │
      ▼
Convert to Grayscale
      │
      ▼
Binary Thresholding
      │
      ▼
Morphological Erosion
      │
      ▼
Dataset Preparation
      │
      ▼
CNN Training
      │
      ▼
Prediction
```

The model is trained to recognize multiple characters from CAPTCHA images using a Convolutional Neural Network after preprocessing the input images. :contentReference[oaicite:3]{index=3}

---

# 🖼 Image Preprocessing

## Original CAPTCHA

![Original](images/original.png)

---

## Grayscale Conversion

![Gray](images/grayscale.png)

---

## Binary Thresholding

![Threshold](images/threshold.png)

---

## Morphological Erosion

![Erosion](images/erosion.png)

---

# 📊 Dataset Samples

![Dataset](images/dataset_samples.png)

The dataset consists of multi-character CAPTCHA images used for training and evaluating the CNN model.

---

# 🤖 Model Prediction

![Prediction](images/predictions.png)

The trained CNN predicts each character in the CAPTCHA image and generates the final recognized text.

---

# 📈 Model Workflow

- Load CAPTCHA images
- Preprocess using OpenCV
- Generate training dataset
- Train CNN model
- Predict CAPTCHA text
- Evaluate model performance

---

# ⚙ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Captcha-Recognition-using-CNN.git

cd Captcha-Recognition-using-CNN
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶ Running the Project

Open Jupyter Notebook

```bash
jupyter notebook
```

Run either

```
railway_captcha.ipynb
```

or

```
circle_captcha.ipynb
```

---

# 📦 Requirements

```
tensorflow
keras
opencv-python
numpy
matplotlib
scikit-learn
pandas
jupyter
```

---

# 📚 Existing Approaches

Traditional CAPTCHA-solving methods include:

- OCR-based recognition
- Classical Machine Learning
- CNN-based Deep Learning
- Human-powered CAPTCHA solving services

This project focuses on a CNN-based deep learning approach for recognizing text CAPTCHAs. :contentReference[oaicite:4]{index=4}

---

# 🎯 Results

The project successfully demonstrates:

- Image preprocessing pipeline
- Deep Learning-based CAPTCHA recognition
- End-to-end prediction workflow
- CNN implementation using TensorFlow/Keras

---

# 🔮 Future Improvements

Possible enhancements include:

- Data augmentation
- Improved CNN architectures
- Hyperparameter tuning
- CRNN with CTC Loss
- Transformer-based OCR models
- Web deployment using Flask/FastAPI

These directions align with the observations and future work discussed in the project review. :contentReference[oaicite:5]{index=5}

---

# 👨‍💻 Author

**Bhavay Mohvia**

Electrical Engineering, DTU

GitHub: https://github.com/Bhavay12345

---

# ⭐ If you found this project useful, don't forget to star the repository!
