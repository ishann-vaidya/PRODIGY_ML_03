# Cats vs Dogs Image Classification using SVM 🐱🐶

This project implements a **Support Vector Machine (SVM)** classifier to distinguish between images of cats and dogs using classical machine learning techniques. Instead of deep learning, the project focuses on **feature extraction + SVM**, making it lightweight and conceptually strong.

The dataset used is the **Cats vs Dogs dataset** (Microsoft/Kaggle), and the model is trained on a balanced subset of images.

---

## 📂 Dataset

- Source: Microsoft Cats vs Dogs Dataset
- Directory structure:
PetImages/
├── Cat/
└── Dog/


- Due to computational constraints, **500 images per class** were used.
- Corrupted images were safely ignored during loading.

---

## ⚙️ Tech Stack

- Python
- OpenCV
- scikit-image (HOG features)
- scikit-learn
- NumPy
- Matplotlib / Seaborn
- Joblib

---

## 🧠 Methodology

### 1. Image Preprocessing
- Images resized to `128 × 128`
- Converted to grayscale for simplicity

### 2. Feature Extraction
- Histogram of Oriented Gradients (HOG) used
- Captures edge and shape information important for object recognition

### 3. Model Training
- Linear SVM used as baseline classifier
- RBF Kernel SVM tested for comparison
- Stratified train-validation split (80–20)

### 4. Evaluation
- Accuracy
- Precision, Recall, F1-score
- Confusion Matrix visualization

### 5. Model Saving
- Best-performing SVM model saved using `joblib`

---

## 📊 Results

- Linear SVM achieves strong baseline accuracy
- RBF SVM slightly improves performance at higher computational cost
- Confusion matrix highlights class-wise prediction behavior

---

## 🚀 How to Run

```bash
pip install numpy opencv-python scikit-image scikit-learn matplotlib seaborn joblib
python svm_cat_dog_classifier.py

📌 Key Learnings

Classical ML can still perform well on image tasks

Feature engineering is crucial for non-deep learning models

SVMs are powerful for high-dimensional feature spaces

📎 Future Improvements

Use CNN feature extractors (ResNet/VGG)

Increase dataset size

Apply data augmentation