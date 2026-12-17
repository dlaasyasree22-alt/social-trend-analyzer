# 📊 YouTube Trending Videos - Social Media Analysis

## 🔍 Overview

Analysis of a YouTube trending videos dataset to uncover patterns in views, engagement, upload timing, and channel performance across four countries (US, UK, Canada, France). It also includes title sentiment analysis, a view count prediction model, and an interactive Streamlit dashboard.

## 📁 Project Structure

- `data/` - Raw dataset (161,470 trending records)
- `notebooks/` - Jupyter notebooks with full analysis (main one: `social-trend-analyzer.ipynb`)
- `visuals/` - Generated charts and graphs
- `app.py` - Streamlit dashboard

## 📈 Key Insights

- 🏆 Top trending channels and their frequency
- 📅 Best days and times to upload for trending
- 🌍 Average views by country
- ❤️ Engagement rate distribution
- 👀 Most viewed trending videos

## 💬 Sentiment Analysis

TextBlob labels each video title as positive, negative or neutral.

| Sentiment | Records |
|-----------|---------|
| Neutral | 107,715 |
| Positive | 35,713 |
| Negative | 18,042 |

## 🤖 View Count Prediction

A Linear Regression model (scikit-learn) predicts views from likes, dislikes, comment count, category and title sentiment, using an 80/20 train-test split.

| Metric | Score |
|--------|-------|
| R² | 0.72 |
| Mean Absolute Error | 1,437,108 views |

## 🖥️ Dashboard

The Streamlit dashboard has country and day filters, summary metrics, and charts for top channels, posting days, sentiment, and views vs likes.

## 🛠️ Tools Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- TextBlob
- Streamlit
- Jupyter Notebook

## 🚀 How to Run

1. Clone this repo
2. Install dependencies: `pip install -r requirements.txt`
3. For the analysis, open `notebooks/` in Jupyter Notebook and run all cells
4. For the dashboard, run `streamlit run app.py`

## 👩‍💻 Author

Laasya Sree — 3rd Year AI & DS Student
