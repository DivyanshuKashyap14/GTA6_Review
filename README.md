# 🎮 GameReview Analytics
### Gaming Reviews Analysis & Sentiment Insights

GameReview Analytics is a Python-based data analysis project that explores gaming reviews from PlayStation 5 and Xbox Series X. The project aims to uncover patterns in player ratings, compare platform performance, and understand player opinions through data analysis and Natural Language Processing (NLP).

The goal is to transform raw gaming reviews into meaningful insights using Python, Pandas, data visualization, and sentiment analysis.

---

## 🚀 Project Overview

This project analyzes a dataset containing **51,385 gaming reviews** across two gaming platforms:

- 🎮 PlayStation 5
- 🎮 Xbox Series X

By analyzing review scores, publication dates, and written feedback, the project aims to understand player satisfaction and identify trends in gaming experiences.

## 📊 Dataset Information

The dataset contains the following columns:

| Column | Description |
|---|---|
| `platform` | Gaming platform |
| `review_id` | Unique review identifier |
| `published_date` | Review publication date |
| `score` | User rating (0–10) |
| `review_text` | Written gaming review |

**Dataset size:** 51,385 rows × 5 columns.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Development environment

Additional NLP libraries will be introduced during the sentiment analysis stage.

## 📌 Project Features

The following features are planned:

- Data cleaning and preprocessing
- Gaming platform comparison
- Rating distribution analysis
- Average rating analysis
- Time-based review analysis
- Sentiment analysis of written reviews
- Frequently used word analysis
- WordCloud visualization
- Insights and conclusions

## 📂 Project Structure

```text
GameReview-Analytics/
│
├── reviews.csv
├── cleaned_reviews.csv
├── GTA6_Review.ipynb
├── README.md
│
└── requirements.txt
```

## 🔍 Current Progress

**Day 1 – Data Understanding & Cleaning: Completed ✅**

- Loaded and explored the dataset.
- Examined dataset dimensions and data types.
- Checked missing values.
- Investigated duplicate records and review IDs.
- Validated rating values.
- Converted publication dates into datetime format.
- Created a cleaned dataset.

**Day 2 onwards – Exploratory Data Analysis and NLP: In Progress / Planned**

## 🎯 Project Goals

- Discover meaningful patterns in gaming reviews.
- Compare player ratings across gaming platforms.
- Understand player satisfaction.
- Extract useful insights from unstructured review text.
- Develop practical experience in Python-based data analysis and NLP.

## 👨‍💻 Author

Developed as a personal learning project to strengthen my skills in Python, Data Analysis, Data Visualization, and Natural Language Processing.

---

⭐ If you find this project interesting, feel free to explore the repository!
