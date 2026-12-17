# Spam and Ham Message Classification Using Machine Learning

## 📌 Project Overview

This project focuses on classifying SMS messages into two categories: **Spam** and **Ham (Legitimate Messages)** using Machine Learning and Natural Language Processing (NLP).

The project uses different machine learning and deep learning algorithms to identify unwanted spam messages and distinguish them from genuine messages.

## 🎯 Objectives

- To identify spam and legitimate SMS messages.
- To preprocess and analyze SMS text data.
- To apply different Machine Learning and Deep Learning algorithms.
- To compare the performance of different classification models.
- To improve SMS message classification accuracy.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- NLP (Natural Language Processing)

## 📂 Dataset Description

The project uses an SMS Spam Collection dataset (`spam.csv`).

**Dataset Details:**
- Total messages: 5,572
- Ham messages: 4,825
- Spam messages: 747
- Target column: `label`
- Message column: `text`

The dataset contains SMS messages classified as Spam or Ham.

## 🔄 Project Workflow

1. **Data Loading:** Import the SMS dataset using Pandas.
2. **Data Preprocessing:** Remove unnecessary columns and rename the dataset columns.
3. **Data Analysis:** Check missing values, duplicate records, and message distribution.
4. **Exploratory Data Analysis:** Visualize spam and ham message counts using pie charts, bar charts, histograms, and boxplots.
5. **Feature Extraction:** Convert text messages into numerical features using TF-IDF Vectorization.
6. **Data Splitting:** Split the dataset into 80% training data and 20% testing data.
7. **Model Training:** Train different classification algorithms.
8. **Model Evaluation:** Evaluate models using accuracy, classification reports, and confusion matrices.
9. **Model Comparison:** Compare the accuracy of all four models.

## 🤖 Machine Learning and Deep Learning Models

The following four models are implemented:

1. Multinomial Naive Bayes
2. Support Vector Machine (SVM)
3. Deep Neural Network (DNN)
4. Convolutional Neural Network (CNN)

## 📊 Model Accuracy Comparison

| Model | Accuracy |
|---|---:|
| Multinomial Naive Bayes | 96.68% |
| Support Vector Machine | 97.94% |
| Deep Neural Network | 98.12% |
| Convolutional Neural Network | 98.03% |

**Best Performing Model:** Deep Neural Network (DNN) with 98.12% accuracy.

*Note: Accuracy values are based on the model comparison chart in the notebook.*

## 📈 Evaluation Metrics

The models are evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 📁 Project Structure

```text
Spam-Ham-Message-Classification/
│
├── Spam_Ham_Classification.ipynb
├── spam.csv
└── README.md
```

## ▶️ How to Run the Project

1. Download or clone this GitHub repository.
2. Open Google Colab.
3. Upload `Spam_Ham_Classification.ipynb`.
4. Upload `spam.csv` to the Colab session.
5. Run the notebook cells sequentially.
6. View the model performance and comparison results.

## 🏁 Conclusion

This project demonstrates how Machine Learning and Deep Learning techniques can be used to classify SMS messages as Spam or Ham.

Among the four implemented models, the Deep Neural Network achieved the highest reported accuracy of 98.12%.

## 👩‍💻 Project Platform

Developed using Python in Google Colab.
