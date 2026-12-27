# Resturant-Review-Sentiment-Analysis
An end-to-end Natural Language Processing (NLP) project that analyzes and classifies restaurant customer reviews into Positive, Negative, and Neutral sentiments using text preprocessing, Exploratory Data Analysis (EDA), TF-IDF feature extraction, and machine learning models.
# 🍽️ Restaurant Review Sentiment Analysis (NLP Project)

**Author:** Ayantika Rudra  
**Dataset:** `Restaurant_Reviews_NLP_Dataset.csv`

## 📌 Objective
The objective of this project is to analyze restaurant customer reviews using Natural Language Processing (NLP) techniques and classify each review into **Positive**, **Negative**, or **Neutral** sentiment categories.

## 🔄 NLP Workflow
`Import Data` → `Data Understanding` → `Missing/Duplicate Handling` → `Text Cleaning` → `Tokenization` → `Stopword Removal` → `Stemming` → `EDA` → `Sentiment Analysis` → `TF-IDF` → `Train/Test Split` → `Model Training` → `Evaluation` → `Model Comparison` → `New Review Prediction` → `Business Insights`

## 📊 Dataset Overview
The dataset contains **3 columns**:
- `Review_ID` – Unique identifier for each review
- `Review` – Customer review text
- `Sentiment` – Target label (`Positive`, `Negative`, `Neutral`)

### Data Cleaning Summary
- **Initial shape:** 905 rows × 3 columns
- **Missing values removed:** 2 rows with missing `Review` text (`R0013`, `R0088`)
- **Duplicate records removed:** 5 exact duplicate rows (`R0021`, `R0022`, `R0023`, `R0101`, `R0102`)
- **Final cleaned dataset:** 898 rows × 3 columns

### Sentiment Distribution (Cleaned Data)
| Sentiment | Count | Percentage |
| :--- | :---: | :---: |
| Positive | 308 | 34.30% |
| Negative | 297 | 33.07% |
| Neutral | 293 | 32.63% |

## 🧹 Text Preprocessing
Each review is processed through the following pipeline:
1. Lowercasing
2. URL removal
3. Punctuation and special character removal
4. Word-level tokenization (using regex)
5. Stopword removal (`ENGLISH_STOP_WORDS` from `scikit-learn`)
6. Stemming (`PorterStemmer` from `nltk`)

## 📈 Exploratory Data Analysis (EDA)
- **Sentiment Distribution:** Bar chart visualizing balanced class counts across Positive, Negative, and Neutral reviews.
- **Review Length Analysis:**
  - Average length: **93.99 characters** / **16.27 words** (min: 11 words, max: 22 words)
  - Average word count by sentiment: Positive (`16.55`), Negative (`16.75`), Neutral (`15.49`)
- **Word Cloud:** Visual overview of the most frequent stemmed words in the processed review corpus.

## 🛠️ Tech Stack & Libraries
- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `wordcloud`
- **NLP:** `nltk`, `textblob`, `re`
- **Machine Learning & Evaluation:** `scikit-learn` (`TfidfVectorizer`, `LogisticRegression`, `MultinomialNB`, `LinearSVC`), `joblib`

## 🚀 How to Run
1. Clone or download this repository.
2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib nltk wordcloud textblob scikit-learn
