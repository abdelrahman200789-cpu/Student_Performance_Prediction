# Student Placement Prediction Project 🎓

An End-to-End Machine Learning project built with **Python** and **Scikit-Learn** to analyze student performance and predict university/job placement status using **Logistic Regression**.

---

## 📊 About the Dataset & Features
The dataset tracks key student metrics, including academic scores and daily habits. Here is a simple breakdown of each feature:

* **study_hours:** The total number of hours the student spent studying.
* **exam_score:** The student's final exam score (the primary driver for placement).
* **attendance:** The student's class attendance percentage.
* **previous_score:** The student's past academic grades or cumulative background.
* **assignments_completed:** The total number of homework assignments fully submitted by the student.
* **sleep_hours:** The average number of hours the student sleeps per day.
* **internet_usage:** The average daily internet consumption (in hours).
* **placement_status (Target):** The final classification decision (1: Placed, 0: Not Placed).

> 📌 **Key Insight:** Visualization shows a strict, perfect linear separation at **Exam Score = 70**. Anyone scoring 70 or above is successfully placed.

---

## 🛠️ Project Workflow
1. **Exploratory Data Analysis (EDA):** Visualized feature distributions and patterns using `Matplotlib`.
2. **Data Preprocessing:** Handled continuous data scaling via `StandardScaler` to optimize model training.
3. **Model Training:** Implemented a **Logistic Regression** classifier, tuned with `max_iter=1000` to guarantee smooth numerical convergence.
4. **Evaluation:** Achieved **100% Accuracy ($1.0$)** due to the clean, linearly separable nature of the dataset thresholds.

---

## 💻 Tech Stack & Tools
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib
* **Environment:** Visual Studio Code / Jupyter Notebooks