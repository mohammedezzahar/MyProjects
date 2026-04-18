# FinTech & AI Analytics Engine: Fraud Detection & Recommender

## Overview
A mission-critical machine learning pipeline utilizing XGBoost and Random Forest algorithms to identify risk patterns on live financial transaction data, alongside a separate transformer-driven engine for personalized client recommendations.

## Moroccan Market Context (BAM Fraud Surveillance)
With the rapid expansion of digital and e-payment services in Morocco, **Bank Al-Maghrib (BAM)** actively monitors electronic payment systems for emerging fraud risks, including card skimming and phishing. As part of its surveillance mandate, BAM pushes for rigorous security standards across payment emitters. This AI-driven fraud detection model showcases how advanced machine learning can address the precise security concerns outlined by BAM, minimizing false positives while aggressively intercepting fraudulent transactions.

## Challenge
Financial platforms face the dual challenge of protecting assets from sophisticated fraud while simultaneously improving user engagement through hyper-personalized financial product recommendations. Existing systems were producing too many false-positive alerts, causing friction in legitimate transactions.

## Methodology
- **Discovery & Data Audit**: Identified critical data bottlenecks and mapped the fragmented infrastructure of legacy financial systems.
- **Model Engineering**: Developed and stress-tested various XGBoost models for fraud, and Transformers for transactional recommendation engines.
- **Pipeline Integration**: Built high-concurrency ETL processes to feed real-time data into the live inference engine.

## Impact & Results
- **91% Fraud Detection Precision**.
- **30% Reduction in False Positives**.
- **+8% Session Depth Uplift** based on accurate recommendations.

## Tech Stack
`Python`, `XGBoost`, `PyTorch`, `Transformers`
