# CSE Student Salary Package Prediction Using Linear Regression

## Project Overview

This project uses Machine Learning to predict the salary package (LPA) of Computer Science Engineering (CSE) students based on their academic performance and skill-related scores.

The model uses Linear Regression to understand the relationship between student details and their expected salary package.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Linear Regression

## Dataset

The dataset contains 100 student records with the following columns:

- `student_id` – Unique ID of each student
- `student_name` – Name of the student
- `department` – Student's department
- `cgpa` – Academic CGPA
- `skill_score` – Overall skill score
- `internship_count` – Number of internships completed
- `aptitude_score` – Aptitude test score
- `communication_score` – Communication score
- `salary_lpa` – Salary package in LPA (target variable)

*Note: This is a synthetic dataset created for educational and project purposes. It does not represent actual placement data.*

## Methodology

1. Imported the required Python libraries.
2. Uploaded and explored the student dataset.
3. Selected input features and target variable.
4. Split the dataset into training and testing sets (80:20).
5. Trained the Linear Regression model.
6. Evaluated the model using Mean Absolute Error (MAE) and R² Score.
7. Predicted the salary package for a new student.
8. Visualized actual and predicted salary values using graphs.
9. Saved the trained model (optional).

## Input Features

- CGPA
- Skill Score
- Internship Count
- Aptitude Score
- Communication Score

## Target Variable

`salary_lpa`

## Model Evaluation

The model performance is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average prediction error.
- **R² Score:** Measures how well the model explains variations in the target variable.

## Data Visualization

The project includes the following graphs:

- Scatter Plot – Actual vs Predicted Salary
- Bar Chart – Salary Comparison
- Line Graph – Actual vs Predicted Salary
- Histogram – Salary Distribution
- Box Plot – Salary Distribution and Outliers

## Project Structure

```text
CSE-Student-Salary-Prediction/
│
├── CSE_Student_Salary_Prediction.ipynb
├── cse_student_salary_prediction.csv
└── README.md
```

## Conclusion

This project demonstrates how Linear Regression can be used to predict student salary packages based on academic performance and skill-related features.

It provides practical experience in data preprocessing, model training, evaluation, prediction, and data visualization using Python.

---

**Project Type:** Machine Learning

**Algorithm:** Linear Regression

**Purpose:** Educational Project
