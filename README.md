# 🍄 Mushroom Classification using Naive Bayes

A machine learning web application that predicts whether a mushroom is 🍽️ edible or ☠️ poisonous using a Naive Bayes classifier. Built with Python, Scikit-Learn, and Streamlit, this project offers an intuitive interface and fast, reliable predictions based on mushroom features.

## 🌟 Project Highlights

🔍 Naive Bayes classifier for high-speed probabilistic predictions

📊 Clean and structured mushroom dataset

⚡ Real-time prediction via an interactive Streamlit web app

🎯 Accurate model performance with detailed evaluation reports

💾 Model stored using Joblib for reuse

## 📁 Project Structure
Mushroom-Classification/

  │

  ├── mushroom.csv                     # Dataset
  
  ├── mushroom_nb_model.py             # Model training script
  
  ├── mushroom_nb_model.pkl            # Saved Naive Bayes model
  
  ├── app.py                           # Streamlit web application
  
  └── README.md                        # Project documentation

## 🧠 How the Model Works

This project uses the Gaussian Naive Bayes classifier, which assumes that features follow a normal distribution. It is especially effective for classification problems with continuous data.

## ✔ Features used:

Cap Diameter

Cap Shape

Gill Attachment

Gill Color

Stem Height

Stem Width

Stem Color

Season

✔ Target:

class

1 → 🍽️ Edible

0 → ☠️ Poisonous

## 📊 Model Performance

After training and testing using an 80-20 split, the model produces:

✅ Accuracy Score

📄 Classification Report

🔢 Confusion Matrix

(Exact values depend on dataset used.)

# ▶️ How to Run the Project
## 1️⃣ Install Required Libraries
pip install pandas numpy scikit-learn streamlit joblib

## 2️⃣ Train the Model

If you want to retrain the Naive Bayes model:

python mushroom_nb_model.py


This generates:

mushroom_nb_model.pkl

## 3️⃣ Launch the Streamlit App
streamlit run app.py


Your browser will automatically open the web interface 🌐.

## 🖥️ Streamlit App Features

🧮 Enter mushroom measurements easily

⚡ Instant prediction

🎨 Clean UI with clear instructions

🍄 Shows whether the mushroom is safe or dangerous

## 📊 Dataset Overview

Your dataset includes structured numerical codes for mushroom characteristics.
You may update the dataset with more samples to improve accuracy.

If you want, I can also generate:

A data dictionary

A visualized EDA section

A feature importance explanation

## 🚀 Future Enhancements

Add additional ML algorithms (SVM, Random Forest, XGBoost)

Visualize predictions with plots

Deploy to Streamlit Cloud / Render / Hugging Face

Add image-based mushroom classification using CNNs
