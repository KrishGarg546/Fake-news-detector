# Fake News Detector

A web-based Fake News Detection system built using **Django** and **Machine Learning (Logistic Regression)**.  
The application analyzes news text and predicts whether the article is **Real** or **Fake**.

---

## Project Overview

This project demonstrates how a machine learning model can be integrated into a web application for real-time predictions.

The model is trained using **Natural Language Processing (NLP)** techniques such as **TF-IDF vectorization** and **Logistic Regression classification**.

Users can enter news content through a web interface, and the system processes the text and returns a prediction.

---

## Features

- Detects whether a news article is **Real or Fake**
- Machine Learning model trained using **Logistic Regression**
- **TF-IDF vectorization** for text feature extraction
- Integrated with a **Django web application**
- Real-time predictions from the trained model

---

## Tech Stack

**Backend**
- Python
- Django

**Machine Learning**
- Scikit-learn
- Logistic Regression
- TF-IDF Vectorizer
- Pandas
- NumPy

**Frontend**
- HTML
- CSS

---

## Project Structure

Fake-news-detector
│
├── django_app/        # Django web application
├── models/            # Saved ML models (.pkl files)
├── notebooks/         # Jupyter notebooks for model training
└── README.md


---

## How It Works

1. News text is entered by the user.
2. The text is preprocessed using NLP techniques.
3. The TF-IDF vectorizer converts text into numerical features.
4. The Logistic Regression model predicts whether the news is fake or real.
5. The result is displayed on the web interface.

---

## Future Improvements

- Deploy the application online
- Improve model accuracy with advanced NLP models
- Add user authentication
- Create an API for predictions

---

## Author

Krish Garg
