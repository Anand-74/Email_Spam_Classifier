# 📧 Email Spam Classifier – Machine Learning Project

## 📌 Project Overview

This project implements a machine learning-based Email Spam Classifier to distinguish between legitimate ("ham") and unwanted ("spam") emails.

The system analyzes textual email content and predicts whether an email is spam or not, helping improve email security, productivity, and user experience.

---

## ✨ Key Features

- Data loading and preprocessing of raw email text  
- Label encoding (spam → 0, ham → 1)  
- TF-IDF based feature extraction  
- Logistic Regression based classification  
- Train-test data splitting for evaluation  
- Interactive email prediction inside notebook  

---

## 🛠️ Technologies Used

- Python 3.x  
- Jupyter Notebook  
- NumPy  
- Pandas  
- Scikit-learn (sklearn)  

Key Libraries:

- train_test_split  
- TfidfVectorizer  
- LogisticRegression  
- accuracy_score  

---

## 📊 Dataset

The model is trained on a CSV dataset containing labeled emails.

File name: `mail_data.csv`

Required columns:

- Message → Email content  
- Category → spam / ham  

⚠️ Note: Dataset is not included in the repository and must be added manually.

---

## 🚀 How to Run the Project

### ▶️ Run Online (Google Colab)

You can open and run the notebook directly in your browser:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/N8el/email_spam_classifier/blob/main/Email%20spam%20classifier.ipynb)

After opening:

- Upload `mail_data.csv`
- Run all cells

---

### ▶️ Run Locally

#### Prerequisites

- Python 3.x  
- Jupyter Notebook  

Install dependencies:

```bash
pip install numpy pandas scikit-learn jupyter
