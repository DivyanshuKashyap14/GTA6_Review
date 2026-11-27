# 🎮 GTA6 Review

### Gaming Reviews Analysis & Sentiment Insights

GTA6 Review is a Python-based data analysis project that explores gaming reviews from PlayStation 5 and Xbox Series X.

The project focuses on understanding player opinions, analyzing numerical ratings, comparing platform performance, and extracting meaningful insights from review text using Natural Language Processing (NLP).

The goal is to transform raw gaming reviews into meaningful insights through Python, Pandas, data visualization, and sentiment analysis.

## 🎯 Project Objectives

- Analyze gaming reviews from different platforms.
- Understand the distribution of player ratings.
- Compare review sentiment between PS5 and Xbox Series X.
- Perform sentiment analysis using NLP techniques.
- Identify commonly used words in positive and negative reviews.
- Discover patterns and interesting insights from player feedback.

## 📂 Dataset Information

The dataset contains **51,385 gaming reviews** with the following columns:

| Column | Description |
|---|---|
| `platform` | Gaming platform |
| `review_id` | Unique review identifier |
| `published_date` | Date the review was published |
| `score` | Numerical rating from 0 to 10 |
| `review_text` | Written player review |

Platforms included:
- PlayStation 5
- Xbox Series X

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- VADER Sentiment Analysis
- Jupyter Notebook

## 📊 Project Work Completed

### Day 1 – Data Understanding & Cleaning
- Loaded and explored the dataset.
- Checked dataset dimensions, data types, and missing values.
- Examined duplicate records and review IDs.
- Converted publication dates into datetime format.
- Cleaned text and column names.
- Saved the cleaned dataset.

### Day 2 – Exploratory Data Analysis (EDA)
- Analyzed the number of reviews for each platform.
- Compared average numerical ratings.
- Visualized rating distributions.
- Explored monthly review activity.

### Day 3 – Sentiment Analysis Using NLP
- Implemented VADER sentiment analysis.
- Calculated compound sentiment scores.
- Classified reviews into Positive, Negative, and Neutral.
- Compared sentiment percentages across platforms.
- Saved the sentiment-analyzed dataset.

### Day 4 – Advanced Analysis & Insights
- Analyzed sentiment scores against numerical ratings.
- Compared average sentiment across platforms.
- Identified mismatches between numerical ratings and text sentiment.
- Extracted frequently used words from positive and negative reviews.
- Explored common themes in player feedback.

### Day 5 – Professional Data Visualization
Created and saved three project visualizations:

1. Overall sentiment distribution.
2. Sentiment comparison between PS5 and Xbox Series X.
3. Numerical rating distribution.

## 📈 Visualizations

### 1. Sentiment Distribution

![Sentiment Distribution](visualizations/sentiment_distribution.png)

### 2. Platform Sentiment Comparison

![Platform Sentiment Comparison](visualizations/platform_sentiment_comparison.png)

### 3. Rating Distribution

![Rating Distribution](visualizations/rating_distribution.png)

## 🔍 Key Project Insights

- Positive reviews: **25,117**
- Negative reviews: **19,228**
- Neutral reviews: **7,040**
- Xbox Series X had a slightly higher average sentiment score (0.139629) than PS5 (0.119874).
- Higher numerical ratings generally corresponded to higher average text sentiment.
- A total of 11,709 reviews showed a mismatch between numerical ratings and text sentiment, approximately 22.79%.
- Positive reviews frequently discussed story, world, and graphics.
- Negative reviews frequently included terms such as boring, FPS, and bugs.

## ⚠️ Limitations

- VADER is primarily designed for English text.
- The dataset contains multilingual reviews, which may affect sentiment classification accuracy.
- Sarcasm, slang, and context can also lead to incorrect sentiment classifications.
- Word frequency does not always indicate whether a word is being used positively or negatively.

## 📁 Project Structure

```text
GTA6-Review/
│
├── reviews.csv
├── cleaned_reviews.csv
├── sentiment_reviews.csv
├── GTA6_Review.ipynb
├── README.md
│
└── visualizations/
    ├── sentiment_distribution.png
    ├── platform_sentiment_comparison.png
    └── rating_distribution.png
```

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/DivyanshuKashyap14/GTA6_Review.git
```

2. Open the project folder.

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn vaderSentiment jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `GTA6_Review.ipynb` and run the cells.

## 👨‍💻 Project Status

**Completed through Day 5 – Data Analysis and Visualization.**

This project demonstrates practical applications of Python, data analysis, data visualization, and NLP on real-world-style gaming review data.