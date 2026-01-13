📊 Twitter Sentiment Analysis – Vaccination Tweets

This project performs sentiment analysis on Twitter data related to COVID-19 vaccination using Natural Language Processing (NLP) and Machine Learning techniques in Python.

🧠 Project Overview

The goal of this project is to analyze public opinion about COVID-19 vaccines by:

Cleaning and preprocessing tweet text

Performing sentiment analysis using TextBlob

Visualizing sentiment distribution and frequent words

Training a Logistic Regression classifier to predict sentiment

Sentiments are classified into:

Positive

Neutral

Negative

📁 Dataset

File: vaccination_tweets.csv

Source: Twitter

Size: ~8000 tweets

Main column used: text

Other metadata columns (user info, retweets, etc.) were dropped as they are not relevant to sentiment classification.

🛠️ Technologies & Libraries Used

Python

Pandas / NumPy – Data manipulation

NLTK – Tokenization & stopwords

TextBlob – Polarity-based sentiment analysis

Scikit-learn

CountVectorizer

Logistic Regression

Train/Test split

Evaluation metrics

Matplotlib & Seaborn – Data visualization

WordCloud – Text visualization

🔄 Workflow
1️⃣ Data Preprocessing

Convert text to lowercase

Remove URLs, mentions, hashtags, punctuation

Tokenization

Remove stopwords

Stemming using PorterStemmer

2️⃣ Sentiment Labeling

Use TextBlob polarity score:

polarity < 0 → Negative

polarity = 0 → Neutral

polarity > 0 → Positive

3️⃣ Exploratory Data Analysis (EDA)

Sentiment distribution using count plots

WordClouds for most frequent words in:

Positive tweets

(Optional: Negative tweets)

4️⃣ Feature Extraction

Bag of Words model

CountVectorizer(ngram_range=(1,2))

Unigrams & Bigrams

5️⃣ Model Training

Model: Logistic Regression

Train/Test split:

80% training

20% testing

📈 Model Performance
✅ Accuracy
Test Accuracy: 83.30%

📊 Confusion Matrix
[[ 43  87  28]
 [  4 694  10]
 [  8 124 565]]

📋 Classification Report
Sentiment	Precision	Recall	F1-score
Negative	0.78	0.27	0.40
Neutral	0.77	0.98	0.86
Positive	0.94	0.81	0.87

🔹 The model performs very well on Neutral and Positive tweets
🔹 Performance on Negative tweets is lower due to class imbalance

⚠️ Limitations

Dataset is imbalanced (fewer negative tweets)

CountVectorizer ignores word order beyond bigrams

Logistic Regression is a baseline model

🚀 Possible Improvements

Use TF-IDF instead of CountVectorizer

Handle class imbalance using class_weight

Try advanced models:

Random Forest

SVM

BERT / Transformer-based models

Add lemmatization instead of stemming

▶️ How to Run

Install dependencies:

pip install pandas numpy seaborn matplotlib nltk textblob wordcloud scikit-learn


Download NLTK resources:

import nltk
nltk.download('punkt')
nltk.download('stopwords')


Run the notebook step by step.

👤 Author

FaDy Ashraf
