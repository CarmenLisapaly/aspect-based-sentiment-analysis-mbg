# Aspect-Based Sentiment Analysis of Tweets on the Program Makan Bergizi Gratis Using BERTopic-Based Aspect Extraction

## 📖 Overview

This repository contains the implementation of my undergraduate thesis, which proposes an **Aspect-Based Sentiment Analysis (ABSA)** pipeline to analyze public opinion toward Indonesia's **Program Makan Bergizi Gratis (Free Nutritious Meals Program)** using discussions from **X/Twitter**.

Unlike conventional sentiment analysis that predicts only the overall sentiment of a document, this study performs **aspect-level sentiment analysis** by automatically discovering discussion aspects through **BERTopic**. The extracted topics are then refined into representative aspects, allowing sentiment to be analyzed for each specific aspect of the program rather than for an entire tweet.

---

## 🔬 Research Approach

The proposed pipeline combines **BERTopic** (IndoBERTweet embeddings, UMAP, HDBSCAN, and c-TF-IDF) for aspect extraction with **Twitter-XLM-RoBERTa** for aspect-level sentiment classification.

A total of **15,870 raw tweets** were collected from **X/Twitter** between **April and October 2025**. After preprocessing and data filtering, **12,503 Indonesian tweets** were retained for topic modeling and evaluation.

---

## 📊 Key Findings

BERTopic initially identified **36 discussion topics**, achieving a **Topic Coherence (c_v)** score of **0.4446** and a **Topic Diversity** score of **0.8541**. Following topic selection and refinement, **18 representative discussion aspects** were retained, improving the Topic Coherence score to **0.5370** and Topic Diversity to **0.8611**.

These aspects were subsequently used to construct an aspect-level dataset consisting of **6,651 aspect instances**, which served as the input for sentiment classification using **Twitter-XLM-RoBERTa**.

The findings provide a structured understanding of public support and criticism toward different aspects of the **Program Makan Bergizi Gratis**, demonstrating how BERTopic-based aspect extraction can generate more informative insights than traditional document-level sentiment analysis while supporting evidence-based public policy evaluation.

---

## 📁 Repository Structure

```text
aspect-based-sentiment-analysis-mbg/
│
├── README.md
├── requirements.txt
├── LICENSE
│
├── notebooks/
│   ├── 01_preprocessing.ipynb
│   ├── 02_bertopic_modeling.ipynb
│   ├── 03_topic_evaluation.ipynb
│   └── 04_aspect_sentiment_classification.ipynb
│
├── data/
│   ├── raw_dataset.csv
│   └── sentiment_analysis_results.xlsx
│
├── docs/
│   ├── undergraduate_thesis.pdf
│   └── thesis_presentation.pdf
│
└── images/
    └── workflow.png
```
