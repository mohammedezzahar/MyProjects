# Deep Financial Recommender System

## Overview
A deep recommender system that translates complex client behavioral data and risk tolerance history into dense embedding vectors, aligning individual investors with optimal financial products using FAISS.

## Moroccan Market Context (BAM Financial Inclusion)
Morocco's **National Financial Inclusion Strategy (NFIS)**, spearheaded by **Bank Al-Maghrib**, aims to drastically improve access to financial services for all segments of the population. A core pillar of this strategy includes leveraging digital financial services to deliver tailored products to underserved markets. This Deep Recommender System perfectly aligns with this vision. By utilizing machine learning to analyze user profiles, banks can offer democratized, hyper-personalized financial advising at scale, aiding in the broader goal of 75% financial inclusion by 2030.

## Challenge
Traditional recommendation schemes are often too rigid. The problem was to capture hidden relationships between risk tolerance, spending habits, and long-term financial goals without placing a massive burden on human advisors.

## Methodology
- **Embedding Design**: Built an auto-encoder to compress high-dimensional user features into dense vectors.
- **Vector Search Integration**: Implemented FAISS for sub-millisecond similarity lookups across a library of financial products.
- **A/B Validation**: Extensive testing against baseline algorithms to measure improvement in engagement.

## Impact & Results
- **40% Conversion Increase** compared to baseline.
- Fast processing of over **5M+ Vector Comparisons**.
- Resulted in a **25% User Retention Boost**.

## Tech Stack
`TensorFlow`, `Python`, `FAISS`, `GCP`
