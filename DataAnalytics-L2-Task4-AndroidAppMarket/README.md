# Unveiling the Android App Market: Google Play Store Analysis

An end-to-end data analysis of the Google Play Store ecosystem. The project cleans messy real-world data, explores app categories, ratings, size and pricing, and runs sentiment analysis on user reviews to produce data-driven insights for a developer planning to launch a new app.

## Dataset

Source: [Google Play Store Apps on Kaggle (lava18)](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

| File | Rows (approx.) | Description |
|---|---|---|
| `googleplaystore.csv` | 10,800 | App metadata: App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver |
| `googleplaystore_user_reviews.csv` | 64,000 | Up to 100 most relevant reviews per app: App, Translated_Review, Sentiment, Sentiment_Polarity, Sentiment_Subjectivity |

The data files are not included in this repository. Download them from Kaggle and place them in the `data/` folder (see [Getting Started](#getting-started)).

## Tech Stack

- Python 3.9+
- pandas, numpy, scipy
- matplotlib, seaborn
- VADER (`vaderSentiment`) and TextBlob for sentiment analysis
- Plotly for interactive charts
- Jupyter Notebook


## Methodology

### 1. Data cleaning
- Removed one malformed row (values shifted by one column, producing a rating of 19)
- Removed duplicate apps, keeping the row with the most reviews
- Converted `Installs` ("10,000+") to integers, `Price` ("$4.99") to floats, `Size` ("19M", "512k") to megabytes and `Last Updated` to datetime
- Left missing ratings as null instead of imputing them, and excluded them only from rating analysis
- Dropped reviews with no text before sentiment analysis

### 2. Exploratory analysis
- **Category analysis:** app counts per category, share of the market, and a supply vs demand chart (number of apps vs installs per app) to judge saturation
- **Ratings:** distribution plus average rating by category
- **Size vs installs:** scatter plot on a log scale, Pearson and Spearman correlation, and size-bucket comparison
- **Pricing:** free vs paid split, price distribution of paid apps, and estimated revenue by category (`Price x Installs`)

### 3. Sentiment analysis
- Classified every review as positive, neutral or negative using **VADER** (compound score: >= 0.05 positive, <= -0.05 negative)
- Computed **TextBlob** polarity for comparison
- Validated both against the labels already present in the dataset
- Joined reviews to app metadata to compare sentiment by category

### 4. Interactive visualisations (Plotly)
- Installs vs rating bubble chart with hover details
- Sentiment by category
- Category treemap (size = number of apps, colour = average rating)
- Free vs paid apps by last-updated year

## Key Findings


1. **Market saturation:**
   *The top five categories account for 46.2% of all apps.*
   *Family, Game, and Tools are among the most crowded categories.*
   *Communication, Video Players, and Social show potential opportunities based on installs per app.*
2. **Monetisation:**
   *92.2% of apps are free, while only 7.8% are paid.*
   *Free apps have a higher median installation count (100,000) than paid apps (1,000).*
   *The most common paid app price is $0.99.*
4. **Quality and sentiment:**
   *Average app rating: 4.17/5.*
   *68.02% of user reviews express positive sentiment.*
   *App size has a modest positive correlation with installs (Spearman ρ = 0.310).*
   *Auto And Vehicles, Events, and Health And Fitness have the highest positive sentiment.*

## Limitations

- The data was scraped in 2018, so the trends may not reflect today's market
- `Installs` are bucketed lower bounds (e.g. "1,000,000+"), so revenue figures are rough relative estimates that ignore refunds, taxes and store commission
- Reviews cover only a subset of apps (up to 100 reviews each), so some categories have little sentiment data
- Around 14% of apps have no rating and are excluded from rating analysis

## Future Work

- Use a more recent Play Store dataset
- Add topic modelling on negative reviews to find common user complaints
- Build a model to predict app rating or installs
- Deploy the dashboards as a web app (Streamlit or Dash)
