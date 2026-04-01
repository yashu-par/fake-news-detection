#  Fake News Detection using LSTM and Machine Learning

##  Project Overview

Fake news detection has become a major challenge in the modern digital world due to the rapid spread of misinformation through social media and online platforms. This project focuses on building an intelligent system that automatically classifies news articles as **REAL or FAKE** using **Machine Learning (ML)** and **Deep Learning (DL)** techniques.

The project uses Natural Language Processing (NLP) and a **Bidirectional LSTM deep learning model** to analyze news text and predict whether the news is genuine or fake. Multiple machine learning models were also trained and compared to evaluate performance and accuracy.

The system is trained on a Kaggle Fake News dataset containing **44,898 news articles** collected from trusted sources like Reuters, CNN, NPR, and Politico.

The final model achieved **99.87% accuracy**, making it highly effective for real-time fake news detection.

---

#  Objectives

* Detect fake and real news automatically using NLP
* Train and compare multiple machine learning models
* Build a Bidirectional LSTM deep learning model
* Evaluate models using Accuracy, Precision, Recall, and F1 Score
* Develop a real-time prediction web application using Streamlit
* Save trained models for deployment and future use

---

#  Introduction

Fake news refers to false or misleading information presented as real news. With the increasing use of social media and online news platforms, fake news spreads rapidly and creates confusion among people.

This project aims to solve this problem by building a machine learning and deep learning-based system that can automatically detect fake news articles.

The system processes news text, converts it into numerical features, and uses trained models to classify the news as REAL or FAKE. The project demonstrates how deep learning models like LSTM can outperform traditional machine learning algorithms in text classification tasks.

---

#  Dataset

### Kaggle Fake News Dataset

* Fake.csv
* True.csv
* Total Articles: **44,898**
* Fake News: **23,481**
* Real News: **21,417**
* Sources: Reuters, CNN, NPR, Politico
* Time Period: 2015–2018
* Train Split: 80%
* Test Split: 20%

---

#  Text Preprocessing

The following preprocessing steps were applied:

* Convert text to lowercase
* Remove special characters
* Remove stopwords using NLTK
* Tokenization
* TF-IDF Vectorization (for ML models)
* Padding and Tokenization (for LSTM)

---

#  Models Used

## Machine Learning Models

* Logistic Regression
* Random Forest
* Decision Tree
* Multinomial Naive Bayes
* K-Nearest Neighbors

## Deep Learning Model

* Bidirectional LSTM (Best Model)

---

#  LSTM Model Architecture

* Embedding Layer (20,000 vocabulary, 128 output)
* Bidirectional LSTM (64 units)
* Dropout (0.3)
* Bidirectional LSTM (32 units)
* Dropout (0.3)
* Dense Layer (ReLU)
* Dropout (0.3)
* Output Layer (Sigmoid)

### Training Configuration

* Optimizer: Adam
* Loss: Binary Cross Entropy
* Epochs: 5
* Batch Size: 64
* Validation Split: 10%
* Early Stopping Enabled
* Max Sequence Length: 300

---

#  Results and Performance

## Machine Learning Performance

| Model               | Accuracy |
| ------------------- | -------- |
| Random Forest       | 99.79%   |
| Decision Tree       | 99.52%   |
| Logistic Regression | 98.70%   |
| Naive Bayes         | 93.47%   |
| KNN                 | 69.47%   |

## LSTM Performance

* Test Accuracy: **99.87%**
* Test Loss: **0.005**
* Precision: **100%**
* Recall: **100%**
* F1 Score: **100%**

---
#  Final Comparison

| Rank | Model               | Accuracy |
| ---- | ------------------- | -------- |
| 1    | LSTM                | 99.87%   |
| 2    | Random Forest       | 99.79%   |
| 3    | Decision Tree       | 99.52%   |
| 4    | Logistic Regression | 98.70%   |
| 5    | Naive Bayes         | 93.47%   |
| 6    | KNN                 | 69.47%   |

LSTM performed best due to its ability to understand sequential text patterns.


#  Technology Stack

* Python
* TensorFlow / Keras
* Scikit-learn
* NLTK
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Streamlit
* GitHub
* Jupyter Notebook
* VS Code

#  Conclusion

This project successfully implemented fake news detection using machine learning and deep learning techniques. The Bidirectional LSTM model achieved the highest accuracy of **99.87%**, outperforming traditional machine learning models.

The results show that deep learning models are highly effective in understanding news text and detecting fake information. The Streamlit web application makes the system practical and easy to use in real-time.

---

#  Future Work

* BERT and Transformer models
* Multilingual fake news detection
* Image and video fake news analysis
* Social media data integration
* Cloud deployment (AWS/GCP)
* Browser extension for real-time detection
