# Sentiment Analysis of 2024 US Elections: Reddit vs. Mastodon

## Project Overview
This project analyzes and compares the sentiments (annoyance and happiness) generated in Reddit and Mastodon posts related to the 2024 US Elections. It implements a Support Vector Classifier (SVC) machine learning model to classify the sentiments of the extracted texts.

## Team Members
* Cruz Zamora Joel David
* Maya Herrera Alexis Daniel
* Zárate Díaz Sofía Viridiana

## Project Pipeline
The execution of this project is divided into 5 main stages:
1. **Data Collection:** Downloads data from Reddit (using specific queries and subreddits via `praw`) and Mastodon.
2. **Data Classification:** Uses the `textblob` library to perform an initial automated sentiment classification.
3. **Data Cleaning:** Preprocesses the text by removing URLs, special characters, stopwords, and applying tokenization.
4. **Support Vector Classifier (SVC):** Tokenizes the text using `TfidfVectorizer`, splits the data into training and testing sets, and trains a `LinearSVC` model.
5. **Analysis and Results:** Evaluates the model using classification reports, confusion matrices, ROC curves, and learning curves.

## Results and Conclusions
* **Mastodon** showed a slightly higher overall accuracy (57%) compared to **Reddit** (52%).
* Mastodon excels in detecting negative sentiments (Class 1) with an AUC of 0.77.
* Both platforms showed significant difficulties in correctly classifying neutral sentiments, suggesting a strong polarization in 2024 US Election discussions.
* The learning curves indicate clear signs of overfitting, with training scores near 1.0 and validation scores around 0.60.
