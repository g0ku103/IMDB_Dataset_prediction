# IMDB_Dataset_prediction
 To build a machine learning model that can automatically determine whether a given movie review is positive or negative based on its text content.
# 🎬 IMDB Movie Review Sentiment Analysis

A Natural Language Processing (NLP) project that classifies IMDB movie reviews as **Positive** or **Negative** using Machine Learning models.

---

## 🧠 Objective
To build a text classification model that understands movie review sentiments and classifies them accordingly.

---

## 🧩 Dataset
- Source: [IMDB Dataset on Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- Columns:
  - `review` → Text review
  - `sentiment` → Label (`positive` / `negative`)

---

## ⚙️ Steps Performed
1. Data Import and Exploration  
2. Text Preprocessing:
   - Lowercasing, removing punctuation, stopwords
   - Tokenization, Lemmatization  
3. Feature Extraction using **TF-IDF Vectorizer**  
4. Model Training using:
   - Logistic Regression
   - Naive Bayes
5. Evaluation:
   - Accuracy, Precision, Recall, F1-Score
   - Confusion Matrix Visualization
6. WordClouds for Positive & Negative Reviews
7. Testing custom reviews

---

## 📈 Model Performance

| Metric | Score |
|--------|-------|
| Accuracy | 0.89 |
| Precision | 0.88 |
| Recall | 0.89 |
| F1-Score | 0.88 |

*(Example results — update with your actual values)*

---

## 🧮 Libraries Used

