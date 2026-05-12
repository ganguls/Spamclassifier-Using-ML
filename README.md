# Spam Classifier Using Machine Learning

This project implements a SMS Spam Classifier using Multinomial Naive Bayes. It processes text data, extracts features using `CountVectorizer`, and tunes hyperparameters using `GridSearchCV` to achieve optimal performance.

## Features
- Automated dataset download and extraction.
- Text preprocessing (lowercasing, punctuation removal, tokenization, stop word removal, and stemming).
- Feature extraction using N-grams (Unigrams and Bigrams).
- Model training with Multinomial Naive Bayes.
- Hyperparameter tuning using Grid Search with Cross-Validation.
- Model persistence using `joblib`.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ganguls/Spamclassifier-Using-ML.git
   cd Spamclassifier-Using-ML
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

You can run the spam classifier by opening the `spam_classifier.ipynb` notebook in Jupyter or Google Colab. The notebook will handle downloading the dataset and training the model.

## Dataset
The project uses the [SMS Spam Collection Dataset](https://archive.ics.uci.edu/ml/datasets/sms+spam+collection) from the UCI Machine Learning Repository.

## License
This project is licensed under the MIT License.
