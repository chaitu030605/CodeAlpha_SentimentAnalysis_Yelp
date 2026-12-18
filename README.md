# CodeAlpha_SentimentAnalysis_Yelp

**CodeAlpha Data Analytics Internship, Task 4: Sentiment Analysis**

What do restaurant customers feel, and why? Sentiment analysis of 10,000 Yelp reviews using lexicon methods (VADER, TextBlob) and a small machine-learning model, checked against the star ratings.

## What the notebook does
- Cleans and explores the reviews
- Scores every review with **VADER** and **TextBlob**, then measures accuracy against star-based labels (including confusion matrices)
- Shows the weakness of whole-review scoring and tests a **sentence-level VADER** fix
- Finds the most distinctive words, word clouds, emotion mentions and topic mentions (service, waiting, price, food, cleanliness)
- Bonus: TF-IDF + logistic regression classifier (**91.7% accuracy** on positive vs negative, versus 85.7% for VADER)

## Files
- `CodeAlpha_SentimentAnalysis_Yelp.ipynb`: the analysis (already executed, charts included)
- `data/yelp.csv`: 10,000 Yelp reviews
- `images/`: saved charts

## Run it
```bash
pip install -r requirements.txt
jupyter notebook CodeAlpha_SentimentAnalysis_Yelp.ipynb
```
