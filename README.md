# SENTIVERSE - Amazon Product Review Sentiment Analysis

## Overview

SENTIVERSE is a Machine Learning and Natural Language Processing (NLP) project that classifies Amazon product reviews as **Positive** or **Negative** using Logistic Regression and TF-IDF Vectorization.

The project uses the Amazon Polarity dataset from Hugging Face and demonstrates a complete machine learning pipeline, including data preprocessing, feature extraction, model training, evaluation, confidence analysis, and exporting low-confidence predictions.

---

## Features

- Sentiment analysis of Amazon product reviews
- Data preprocessing and text cleaning
- TF-IDF feature extraction
- Logistic Regression classifier
- Model evaluation using standard performance metrics
- Confusion Matrix visualization
- Classification Report generation
- Prediction confidence analysis
- Detection and export of low-confidence predictions
- Model and vectorizer serialization using Pickle

---

## Dataset

- **Dataset:** Amazon Polarity
- **Source:** Hugging Face Datasets
- **Training Samples:** 50,000
- **Testing Samples:** 10,000

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Hugging Face Datasets
- Google Colab
- Pickle

---

## Machine Learning Pipeline

1. Load the Amazon Polarity dataset.
2. Combine review titles and review content.
3. Preprocess the text data.
4. Split the dataset into training and testing sets.
5. Convert text into numerical features using TF-IDF Vectorization.
6. Train a Logistic Regression classifier.
7. Evaluate model performance.
8. Analyze prediction confidence.
9. Export low-confidence predictions for further analysis.

---

## Model Performance

| Metric | Score |
|---------|-------|
| Accuracy | 87.31% |
| Precision | 87% |
| Recall | 87% |
| F1-Score | 87% |

---

## Evaluation Metrics

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

## Project Structure

```
Sentiverse/
│
├── SENTIVERSE_Sentiment_Analysis.ipynb
├── sentiment_model.pkl
├── vectorizer.pkl
├── unreliable_predictions.csv
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/prithvibhsingh/Sentiverse.git
```

Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn datasets huggingface_hub
```

---

## Usage

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Install the required dependencies.
3. Run all notebook cells in sequence.
4. Review the evaluation metrics and generated visualizations.
5. Save the trained model and vectorizer for future predictions.

---

## Future Improvements

- Implement Transformer-based models such as BERT.
- Develop a Streamlit web application for real-time sentiment prediction.
- Deploy the model using Flask or FastAPI.
- Extend support for multi-class sentiment classification.
- Improve preprocessing using advanced NLP techniques.

---

## Author

Prithvi Raj Singh

---

## License

This project is intended for educational and academic purposes.
