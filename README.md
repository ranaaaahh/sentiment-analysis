# 🐦 Twitter Sentiment Analysis Using Naive Bayes

## 📌 Project Overview

Twitter Sentiment Analysis is a Machine Learning project that analyzes tweets and classifies them into different sentiment categories. It uses Natural Language Processing (NLP) and the Multinomial Naive Bayes algorithm to identify the sentiment expressed in a tweet.

The model classifies tweets into four categories:
- 😊 Positive
- 😡 Negative
- 😐 Neutral
- ⚪ Irrelevant

## 🎯 Objective

To develop a Machine Learning model that identifies and classifies the sentiment of Twitter posts based on their text content.

## 📂 Dataset Description

The dataset contains **74,681 records** with the following four columns:

| Column | Description |
|---|---|
| Tweet ID | Unique ID of the tweet |
| Topic | Topic related to the tweet |
| Sentiment | Sentiment category |
| Tweet Text | Actual text of the tweet |

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- NLP (Natural Language Processing)
- CountVectorizer
- Multinomial Naive Bayes

## ⚙️ Project Workflow

1. Import the required libraries.
2. Load the Twitter dataset.
3. Separate input features (X) and target variable (y).
4. Split the dataset into training and testing data.
5. Convert tweet text into numerical features using CountVectorizer.
6. Train the Multinomial Naive Bayes model.
7. Predict sentiment categories.
8. Evaluate model performance.

## 🤖 Machine Learning Algorithm

**Multinomial Naive Bayes**

The Multinomial Naive Bayes algorithm is used for text classification. It predicts the sentiment of tweets based on the words present in the text.

## 📊 Model Performance

| Evaluation | Accuracy |
|---|---:|
| Training Accuracy | 79.11% |
| Testing Accuracy | 74.89% |

## 🔍 Sample Prediction

**Input:**
`can we get together to watch`

**Predicted Sentiment:**
Positive

## 🚀 How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/twitter-sentiment-analysis.git
   ```
2. Open the project notebook in Google Colab or Jupyter Notebook.
3. Upload the `twitter_training.csv` dataset.
4. Update the dataset file path if required.
5. Run all notebook cells.
6. Enter tweet text to predict its sentiment.

## 📁 Project Structure

```text
Twitter-Sentiment-Analysis/
│
├── project1_naviebayes.ipynb
├── twitter_training.csv
└── README.md
```

## 📌 Conclusion

This project demonstrates how Machine Learning and Natural Language Processing can be used to analyze Twitter data and classify sentiments. It helped me gain practical experience in text classification, feature extraction, model training, and prediction.

## 👩‍💻 Author

**Your Name**

Machine Learning Project

## 🏷️ Tags

`Python` `MachineLearning` `NLP` `SentimentAnalysis` `NaiveBayes` `CountVectorizer` `DataScience`
