# Sarcasm Detection using NLP, Deep Learning & Transformer Models

## Project Overview

This project focuses on building an NLP-based sarcasm detection system using classical Machine Learning models, Deep Learning architectures, and State-of-the-Art Transformer models.

The objective is to classify whether a student comment is sarcastic or non-sarcastic based on the given dataset.

The project explores:

Text preprocessing and cleaning
Feature engineering
Classical NLP vectorization techniques
Word Embeddings
Deep Learning models
Transformer-based architectures
Model comparison using F1-Score


## Problem Statement

Develop an NLP classification model for sarcasm detection using the features provided in the dataset and identify the best-performing model using F1-score evaluation.
## Dataset Description

The dataset contains chat extracts from university discussion groups.

Features
Feature	Description
ID	Student ID
comment	Student sarcastic comment
date	Date of comment
down	Undisclosed parameter
parent_comment	Parent comment
score	Undisclosed parameter
top	Undisclosed parameter
topic	Discussion topic
user	Student username
label	Target Variable (0 = Non-Sarcastic, 1 = Sarcastic)
## Technologies Used

#### Programming Language
Python

#### Libraries Used
Data Processing: NumPy, Pandas

Visualization: Matplotlib, Seaborn

NLP: NLTK, Gensim

Machine Learning: Scikit-learn

Deep Learning: TensorFlow / Keras

Transformer Models: HuggingFace Transformers
## Evaluation Metric
F1-Score

F1-score was used because sarcasm detection is a classification problem where balancing Precision and Recall is important.

F1=2×
Precision+Recall/Precision×Recall
	​

## Author

**Author: Rashmi Pai**

Author's Note: Developed as part of an NLP Mini Project on Sarcasm Detection using,

- Classical NLP
- Deep Learning
- Transformer-based NLP Models
