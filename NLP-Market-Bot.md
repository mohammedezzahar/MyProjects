# Sentiment-AI Market Bot

## Overview
An AI pipeline that leverages BERT and alternative data evaluation to extract deep customer sentiment and semantic embeddings from massive datasets of unstructured support interactions and feedback.

## Moroccan Market Context (HCP & Casablanca Stock Exchange)
Tracking economic sentiment is a powerful tool used by institutions like the **High Commission for Planning (HCP)** to predict macroeconomic shifts, often moving in tandem with trends on the **Casablanca Stock Exchange**. This NLP Bot brings that high-level institutional capability to the corporate product level. By leveraging FinBERT and large language models to analyze real-time sentiment, it demonstrates the ability to translate unstructured alternative data into quantitative signals—a highly valued technique in competitive financial environments.

## Challenge
Unstructured chat and ticketing data contained immense, untapped business value. The sheer volume made manual analysis impossible, causing missed opportunities in tracking leading indicators for customer satisfaction.

## Methodology
- **News Ingestion**: Designed a real-time scraper for financial news using asynchronous Python requests.
- **NLP Classification**: Fine-tuned a FinBERT model to accurately detect financial nuances and sentiment polarities.
- **Signal Generation**: Calculated weighted moving averages of sentiment scores to provide actionable operational or trading signals.

## Impact & Results
- Analyzed **50K+ Support Interactions**.
- Automated 100% of the extraction process.
- Findings successfully influenced executive product roadmap decisions.

## Tech Stack
`Python`, `BERT`, `HuggingFace`, `Scikit-learn`
