# Fake News Detection

This project implements a Fake News Detection pipeline using machine learning and natural language processing techniques in Python.

## Features

- Loads real and fake news datasets from Kaggle.
- Data cleaning and preprocessing (merging title and text, removing stopwords, lemmatization).
- Converts text to numerical features using TF-IDF.
- Trains a Logistic Regression classifier to distinguish between real and fake news.
- Evaluates model performance (accuracy, precision, recall, F1-score, confusion matrix).
- Visualizes word clouds for real and fake news.
- Saves the trained model for future use.

## Requirements

- Python 3.x
- pandas, numpy, seaborn, matplotlib
- scikit-learn
- nltk
- wordcloud
- kagglehub
- joblib

## Usage

1. Clone the repository and open `Fake News Detection.ipynb` in Jupyter or VS Code.
2. Run all cells to execute the pipeline.
3. The notebook will download NLTK data as needed.
4. The trained model will be saved as `model_acc_XX.XX%.pkl`.

## Dataset

- [Fake and Real News Dataset](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)

## Main Steps

1. **Import Libraries**  
2. **Load Dataset**  
3. **Data Preparation and Overview**  
4. **Data Cleaning & Preprocessing**  
5. **Text Preprocessing**  
6. **Convert Text to Numerical Features (TF-IDF)**  
7. **Split Dataset**  
8. **Word Cloud Visualization**  
9. **Model Training (Logistic Regression)**  
10. **Model Evaluation**  
11. **Model Save**

## Output

- Model metrics printed in the notebook.
- Confusion matrix plot.
- Word clouds for real and fake news.
- Saved model file.
