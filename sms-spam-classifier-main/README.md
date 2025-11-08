# email-spam-classifier-new
End to end code for the email spam classifier project
🧠 Email/SMS Spam Detection using Machine Learning
📌 Overview

This project aims to detect spam or legitimate (ham) messages using Natural Language Processing (NLP) and Machine Learning.
It preprocesses text data, extracts features using TF-IDF, and classifies messages with models like Naive Bayes, Logistic Regression, and Random Forest, achieving high accuracy.
A simple Flask web interface is included for real-time spam detection.

🚀 Features

Detects whether an email/SMS message is Spam or Not Spam

Uses TF-IDF vectorization and NLP preprocessing

Flask web app for real-time prediction

Achieved 95% accuracy using optimized ML models

Demonstrates cybersecurity awareness through spam/threat detection

🧩 Tech Stack

Programming Language: Python

Libraries: Scikit-learn, Pandas, NumPy, NLTK

Model Used: Naive Bayes, Logistic Regression, Random Forest

Web Framework: Flask

Tools: Jupyter Notebook / VS Code

⚙️ How It Works

Preprocesses message text (cleaning, tokenization, stopword removal).

Converts text into numerical vectors using TF-IDF.

Trains models to classify messages as Spam or Ham.

The trained model is saved as a .pkl file and integrated into Flask.

Users can enter a message in the web app to get an instant prediction.

📊 Results

Accuracy: ~95%

Precision & Recall: Optimized for minimal false positives.

Dataset: SMS Spam Collection Dataset (UCI Repository / Kaggle).
