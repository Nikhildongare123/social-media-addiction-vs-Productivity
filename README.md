# 📊 Productivity Prediction using Machine Learning

## 🚀 Project Overview

This project predicts an individual's **productivity score (0–100)** based on lifestyle and behavioral factors such as screen time, sleep, study hours, and social media usage.

The goal is to analyze how daily habits affect productivity and build a machine learning model for accurate prediction.

---

## 🎯 Objective

* Predict **productivity_score** using input features
* Analyze impact of lifestyle on productivity
* Build an end-to-end ML project with UI

---

## 📂 Dataset Features

| Feature Name          | Description                       |
| --------------------- | --------------------------------- |
| age                   | Age of the individual             |
| daily_screen_time     | Total screen time per day (hours) |
| social_media_hours    | Time spent on social media        |
| study_hours           | Study/productive hours            |
| sleep_hours           | Sleep duration                    |
| notifications_per_day | Number of notifications           |
| focus_score           | Mental focus score (0–100)        |
| addiction_level       | Low / Medium / High               |
| productivity_score    | Target variable (0–100)           |

---

## 🧠 Machine Learning Approach

* Data Cleaning & Preprocessing
* Label Encoding (addiction_level)
* Train-Test Split
* Model Training:

  * Linear Regression
  * Random Forest Regressor (final model)
* Model Evaluation:

  * MAE (Mean Absolute Error)
  * R² Score

---

## 📊 Data Visualization

Used **Matplotlib** to analyze:

* Study Hours vs Productivity
* Screen Time vs Productivity

---

## 🤖 Model Used

### ✅ Random Forest Regressor

* Better accuracy than Linear Regression
* Handles non-linear relationships
* Provides feature importance

---

## ⭐ Feature Importance

Key factors affecting productivity:

* study_hours
* focus_score
* sleep_hours

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib
* Streamlit

---

## 📸 Output

* Predicts productivity score based on user input
* Interactive UI with sliders and options

---

## 🔥 Future Improvements

* Add Deep Learning model
* Deploy on cloud (AWS/Heroku)
* Improve UI design
* Add real-time data tracking

---

## 👨‍💻 Author

**Nikhil Dongare**
B.Com Student | Aspiring Data Analyst

---

## 💡 Key Learning

* End-to-end ML workflow
* Model building & evaluation
* Deployment using Streamlit
* Real-world data analysis

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
