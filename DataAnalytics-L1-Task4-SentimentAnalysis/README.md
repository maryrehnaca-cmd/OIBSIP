# Sentiment Analysis Using Machine Learning

## Project Overview

This project focuses on analyzing text data and identifying the sentiment expressed in tweets using Machine Learning techniques. It uses Natural Language Processing (NLP) to preprocess textual data, convert text into numerical features, and classify sentiment using different machine learning algorithms.

The project compares the performance of three classification models to identify how effectively they predict sentiment from textual data.

## Objectives

- Analyze textual data to identify sentiment patterns.
- Preprocess and transform text data for machine learning.
- Apply TF-IDF vectorization to extract important textual features.
- Train and evaluate multiple machine learning classification models.
- Compare model performance using different evaluation metrics.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Natural Language Processing (NLP)

## Methodology

### 1. Data Preprocessing
Prepare and clean the text data for sentiment analysis.

### 2. Feature Extraction
Apply TF-IDF (Term Frequency–Inverse Document Frequency) vectorization to convert text into numerical features.

The vectorizer uses:
- Unigrams and bigrams (ngram_range = 1, 2)
- Minimum document frequency of 2
- Maximum of 15,000 features
- Sublinear term frequency scaling

### 3. Model Training

Three machine learning algorithms are implemented:

- **Naive Bayes:** Multinomial Naive Bayes classifier.
- **Logistic Regression:** Classification using balanced class weights.
- **Linear SVM:** Linear Support Vector Machine with balanced class weights.

### 4. Model Evaluation

The models are evaluated using:

- Accuracy
- Precision (Macro)
- Recall (Macro)
- F1-Score (Macro)
- F1-Score (Weighted)
- Classification Report
- Confusion Matrix

### 5. Model Comparison

Visualizations are used to compare model performance and identify the most effective classifier.


## Key Highlights

- Implementation of NLP-based text classification.
- TF-IDF feature extraction with unigram and bigram features.
- Comparison of three machine learning algorithms.
- Evaluation using multiple classification metrics.
- Visualization of model performance using charts and confusion matrices.

## Conclusion

This project demonstrates the application of Natural Language Processing and Machine Learning for sentiment classification. By comparing Naive Bayes, Logistic Regression, and Linear SVM, it provides insights into the performance of different classification algorithms on textual data.
