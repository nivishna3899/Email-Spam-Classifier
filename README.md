# 📧 Email Spam Classifier using Machine Learning

## 📖 Overview

The **Email Spam Classifier** is a machine learning project that automatically classifies email messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) techniques. The project demonstrates a complete machine learning pipeline, including data preprocessing, feature extraction with TF-IDF, model training, evaluation, and prediction. Multiple classification algorithms are implemented and compared to identify the best-performing model for accurate spam detection.

---

## 🎯 Objectives

- Load and preprocess email data.
- Clean and transform text using NLP techniques.
- Convert text into numerical features using TF-IDF Vectorization.
- Train and compare multiple machine learning models.
- Evaluate model performance using standard metrics.
- Predict whether a new email is spam or not.
- Save the trained model for future use.

---

## 📂 Dataset

The project uses a labeled email dataset containing two categories:

- **Ham (Not Spam)**
- **Spam**

Each record consists of an email message and its corresponding label.

---

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- Joblib

---

## 🤖 Machine Learning Models

- Multinomial Naive Bayes
- Logistic Regression

The project compares both models and automatically selects the best-performing one.

---

## 📊 Features

- Data Loading
- Text Preprocessing
- Stopword Removal
- Stemming
- TF-IDF Vectorization
- Data Visualization
- Model Training
- Model Comparison
- Confusion Matrix
- Classification Report
- Custom Email Prediction
- Model Saving

---

## 📁 Project Structure

```
Email-Spam-Classifier/
│── Email_Spam_Classifier.ipynb
│── spam.csv
│── spam_model.pkl
│── vectorizer.pkl
│── README.md
```

---

## 🚀 How to Run

1. Clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Upload the `spam.csv` dataset when prompted.
4. Run all cells.
5. Enter custom email text to test the trained model.

---

## 📈 Results

The trained models are evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

The best-performing model is automatically selected and saved for future predictions.

---

## 🔮 Future Improvements

- Support Vector Machine (SVM)
- Random Forest Classifier
- Deep Learning with LSTM
- BERT-based Spam Detection
- Streamlit Web Application
- Real-time Email Filtering

---

## 👩‍💻 Author

**Nivishna**

---
