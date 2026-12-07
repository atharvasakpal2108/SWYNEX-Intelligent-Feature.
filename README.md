# SWYNEX Technologies – Task 3: Intelligent Feature

## Project: AI-Based Student Performance Intelligence System

### Overview
A demonstration machine-learning project that classifies sample student performance as **Good** or **Needs Improvement** using study hours, attendance, previous marks, and completed assignments. It also provides a simple suggestion and validates inputs.

### Features
- Dataset loading and validation
- Logistic Regression model training
- Accuracy, precision, recall, and F1-score evaluation
- Confusion matrix
- Prediction for new sample input
- Basic suggestions based on prediction
- Error handling for invalid values

### Technologies
Python, Pandas, NumPy, Matplotlib, Scikit-learn, Google Colab.

### Files
- `Task3_Intelligent_Feature.ipynb` – complete notebook
- `dataset.csv` – sample dataset
- `screenshots/` – add your actual Colab screenshots here

### Run the project
1. Open the notebook in Google Colab.
2. Upload `dataset.csv` if prompted.
3. Run all cells from top to bottom.
4. Review the metrics, confusion matrix, predictions, and error-handling examples.

### Dataset columns
| Column | Description |
|---|---|
| `study_hours` | Daily study hours |
| `attendance` | Attendance percentage |
| `previous_marks` | Previous marks |
| `assignments_completed` | Assignments completed (0–10) |
| `performance_label` | Demonstration label |

### Important limitation
The dataset is **synthetic demonstration data**. Its labels are illustrative, and the model scores do not represent validated real-world student-performance accuracy. Do not use this system to make consequential decisions about actual students.

**Internship task:** SWYNEX Technologies – Task 3: Intelligent Feature.
