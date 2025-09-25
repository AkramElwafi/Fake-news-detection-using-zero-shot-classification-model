# Fake News Detection using Zero-Shot Classification

## Project Overview

This project implements a Minimum Viable Product (MVP) for detecting fake news using a Hugging Face zero-shot classification model. The goal is to classify news articles as "fake news" or "real news" without requiring extensive pre-labeled datasets for training.

## MVP Milestones

1.  **Data Collection & Curation:**
    *   Collects news articles from GNews API and NewsAPI based on specified queries.
    *   Assigns a credibility flag (`is_credible`) to sources based on a predefined list.
    *   Generates dummy fake news articles for initial testing and demonstration.
    *   Deduplicates articles based on URL to ensure data quality.
    *   Saves collected and curated articles to `collected_articles.csv`.

2.  **Data Preprocessing:**
    *   Combines article titles and descriptions into a single text field (`cleaned_title_description`) using a ` . [SEP] ` delimiter.
    *   Performs minimal cleaning (removes HTML tags, URLs, extra whitespaces) to preserve contextual cues important for transformer models.
    *   Saves preprocessed articles to `preprocessed_articles.csv`.

3.  **AI Model Prediction (Zero-Shot Classification):**
    *   Utilizes the `facebook/bart-large-mnli` model from Hugging Face for zero-shot text classification.
    *   Classifies preprocessed articles into "fake news" or "real news" categories.
    *   Records the predicted label and confidence scores (`fake_news_score`, `real_news_score`).
    *   Saves classified articles to `classified_articles.csv`.

4.  **Evaluation:**
    *   Provides qualitative evaluation by comparing the model's `predicted_label` with the `is_credible` flag (derived from source credibility) as a proxy for ground truth.
    *   Generates a confusion matrix for this qualitative comparison.
    *   Highlights top articles predicted as fake/real news with highest confidence, and the most ambiguous articles (lowest confidence difference).
    *   Presents a detailed distribution of predicted labels by source and credibility.

5.  **Reporting / Visualization:**
    *   Generates various visualizations to interpret results:
        *   Pie chart showing the distribution of predicted fake vs. real news.
        *   Bar charts for top 5 sources predicted as fake news and real news.
        *   Histogram of fake and real news confidence scores.

## Setup and Running the Project

### 1. Clone the repository:

```bash
git clone https://github.com/AkramElwafi/Fake-news-detection-using-zero-shot-classification-model.git
cd Fake-news-detection-using-zero-shot-classification-model/projet/fake_news_detection
```

### 2. Create and Configure `.env` file:

Create a file named `.env` in the `projet/fake_news_detection/` directory with your API keys:

```
GNEWS_API_KEY="YOUR_GNEWS_API_KEY"
NEWSAPI_API_KEY="YOUR_NEWSAPI_API_KEY"
```

**Replace `"YOUR_GNEWS_API_KEY"` and `"YOUR_NEWSAPI_API_KEY"` with your actual API keys.** Without these, the API data collection steps will be skipped, and dummy data will be used.

### 3. Open and Run the Jupyter Notebook:

All the project code is consolidated into `fake_news_detection.ipynb`.

1.  Open `fake_news_detection.ipynb` in a Jupyter environment (e.g., Jupyter Lab, VS Code with Python extension, Google Colab).
2.  Run **Cell 1** to install all necessary Python dependencies.
3.  Ensure **Cell 5** (API Keys Configuration) is correctly loading your `.env` variables.
4.  Run all subsequent cells in order to perform data collection, preprocessing, classification, evaluation, and visualization.

### Expected Output Files:

*   `collected_articles.csv`: Stores raw and incrementally collected articles.
*   `preprocessed_articles.csv`: Stores articles after cleaning and text combination.
*   `classified_articles.csv`: Stores articles with zero-shot classification results (predicted label, fake/real news scores).
