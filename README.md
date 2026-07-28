# 🎬 IMDb Movie Review Sentiment Analysis using Machine Learning

An end-to-end Machine Learning project that classifies IMDb movie reviews into positive and negative sentiments using Natural Language Processing (NLP) techniques and supervised machine learning algorithms. The project follows a structured workflow from text preprocessing to model evaluation using Scikit-Learn Pipelines.

---

# Project Overview

The objective of this project is to automatically classify IMDb movie reviews based on their sentiment. The workflow combines text vectorization, categorical feature encoding, machine learning pipelines, and multiple classification algorithms to build an efficient sentiment analysis model.

The project follows industry-standard machine learning and NLP practices to create a reproducible and scalable text classification pipeline.

---

# 📊 Model Evaluation Overview

Two supervised machine learning models were implemented and evaluated using the same preprocessing pipeline.

| Model | Evaluation Status |
|--------|-------------------|
| Decision Tree Classifier | ✅ Trained & Evaluated |
| Bagging Classifier (SVC Base Estimator) | ✅ Trained & Evaluated |

The performance of each model was evaluated using:

- Classification Report
- Precision
- Recall
- F1-Score
- Training Accuracy
- Testing Accuracy

After comparing both models, the best-performing model was selected based on its classification performance and ability to generalize on unseen reviews.

---

# Project Objectives

- Perform sentiment analysis on IMDb movie reviews.
- Build an end-to-end NLP machine learning workflow.
- Compare multiple classification algorithms.
- Convert text into numerical features using TF-IDF.
- Build reusable Scikit-Learn Pipelines.
- Evaluate model performance using classification metrics.

---

# Dataset

**Dataset:** IMDb Movie Reviews Dataset

**Target Variable**

| Value | Meaning |
|--------|----------|
| Positive | Positive Review |
| Negative | Negative Review |

---

# Complete Project Workflow

```text
Dataset Collection
        │
        ▼
Data Loading
        │
        ▼
Dataset Inspection
        │
        ▼
Text Preprocessing
        │
        ▼
Train-Test Split
        │
        ▼
TF-IDF Vectorization
        │
        ▼
OneHot Encoding
        │
        ▼
ColumnTransformer
        │
        ▼
Scikit-Learn Pipeline
        │
        ▼
Decision Tree Classifier
        │
        ▼
Bagging Classifier (SVC)
        │
        ▼
Model Evaluation
        │
        ▼
Performance Comparison
```

---

# Data Preprocessing Techniques

The following preprocessing techniques were applied:

- Data Loading
- Dataset Inspection
- Feature Selection
- Train-Test Split
- TF-IDF Vectorization
- OneHot Encoding
- ColumnTransformer
- Scikit-Learn Pipeline

---

# Main Pipeline

```text
Input Data
      │
      ▼
ColumnTransformer
      │
      ├────────► TF-IDF Vectorizer
      │
      └────────► OneHotEncoder
      │
      ▼
Machine Learning Model
      │
      ▼
Sentiment Prediction
```

---

# 🤖 Machine Learning Models Used

The following models were implemented:

- Decision Tree Classifier
- Bagging Classifier (SVC as Base Estimator)

Each model was trained using the same preprocessing pipeline for a fair comparison.

---

# Model Evaluation

The models were evaluated using:

- Classification Report
- Precision
- Recall
- F1-Score
- Training Accuracy
- Testing Accuracy

The results were compared to determine the better-performing classifier for sentiment analysis.

---

# Technologies Used

### Programming Language

- Python

### Libraries

- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn

---

# Machine Learning & NLP Techniques Used

- Natural Language Processing (NLP)
- Supervised Machine Learning
- Text Classification
- TF-IDF Vectorization
- OneHot Encoding
- ColumnTransformer
- Scikit-Learn Pipeline
- Model Comparison
- Decision Tree Classification
- Bagging Ensemble Learning

---

# Project Highlights

- End-to-End NLP Workflow
- Text Vectorization using TF-IDF
- OneHot Encoding
- ColumnTransformer
- Scikit-Learn Pipeline
- Decision Tree Classifier
- Bagging Classifier with SVC
- Model Comparison
- Classification Report Evaluation
- Sentiment Classification

---

# Future Improvements

- Implement Hyperparameter Tuning using GridSearchCV.
- Compare additional algorithms such as Logistic Regression, Random Forest, XGBoost, and Naive Bayes.
- Perform text cleaning using stemming and lemmatization.
- Build a Streamlit or FastAPI web application.
- Deploy the trained model for real-time sentiment prediction.

---

# Conclusion

This project demonstrates a complete end-to-end sentiment analysis workflow using Natural Language Processing and Machine Learning techniques. Text reviews were transformed into numerical representations using TF-IDF Vectorization and combined with categorical features through a ColumnTransformer within a Scikit-Learn Pipeline.

Multiple machine learning models, including Decision Tree Classifier and Bagging Classifier with an SVC base estimator, were trained and evaluated using standard classification metrics. The project provides a clean, scalable, and reproducible workflow for movie review sentiment classification and serves as a strong portfolio project demonstrating practical NLP and machine learning concepts.
