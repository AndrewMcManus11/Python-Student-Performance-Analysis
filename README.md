# 🐍 Python Exploratory Data Analysis: Student Performance & Attendance

## 📌 Project Overview
This project performs an exploratory data analysis (EDA) using Python, Pandas, and Matplotlib to inspect academic performance metrics across multiple course fields. It evaluates attendance correlations, course score averages, and identifies key performance benchmarks for student success.

---

## 🛠️ Tech Stack & Methods
* **Language:** Python 3
* **Libraries:** Pandas, NumPy, Matplotlib
* **Environment:** Google Colab / Jupyter Notebook
* **Key Techniques:** Dataframe construction, conditional filtering, group aggregation (`groupby`), and data visualization.

---

## 🔍 Key Findings

* **Attendance Driver:** Attendance rate shows a direct positive correlation with final exam scores—students with attendance above **85%** consistently scored above **80%** on exams.
* **Top Performing Field:** **Data Analytics** students achieved the highest average exam score at **86.4%**, followed by **Finance** (**78.7%**) and **Accounting** (**80.3%**).
* **High Performing Benchmark:** **60%** of total enrolled students met the high-performance threshold (Attendance $\ge$ 85% and Exam Score $\ge$ 80%).

---

## 📈 Visualizations

### 1. Average Exam Score by Course Field
![Exam Scores by Course](exam_scores_by_course.png)

### 2. Attendance vs. Exam Score Correlation
![Attendance vs Scores](attendance_vs_scores.png)

---

## 📁 Repository Structure
* `student_performance_analysis.ipynb` — Full Python Jupyter Notebook with data processing logic and visualization scripts.
* `exam_scores_by_course.png` — Output bar chart comparing course score averages.
* `attendance_vs_scores.png` — Output scatter plot showing attendance vs. exam performance.
* `README.md` — Project summary and analytical findings.
