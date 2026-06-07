# 🎓 Student Performance Analysis & Exam Score Prediction

## 📌 Project Overview
This project focuses on analyzing student academic performance and predicting exam scores using Machine Learning.

The dataset contains demographic, academic, behavioral, and lifestyle-related factors such as study habits, sleep patterns, internet quality, mental health, social media usage, gaming hours, and productivity levels.

The project combines **Exploratory Data Analysis (EDA)**, **Data Visualization**, and **Machine Learning** techniques to uncover insights and build a predictive model capable of estimating student exam performance.

---

## 🎯 Objectives

- Analyze factors affecting student performance.
- Explore relationships between academic and lifestyle variables.
- Identify key drivers of productivity and exam scores.
- Build a Machine Learning model to predict student exam scores.
- Evaluate model performance using regression metrics.

---

## 📊 Dataset Features

The dataset includes:

- Student ID
- Age
- Gender
- Academic Level
- Study Hours
- Self Study Hours
- Online Classes Hours
- Social Media Hours
- Gaming Hours
- Sleep Hours
- Screen Time Hours
- Exercise Minutes
- Caffeine Intake
- Part-Time Job Status
- Upcoming Deadline Status
- Internet Quality
- Mental Health Score
- Focus Index
- Burnout Level
- Productivity Score
- Exam Score (Target Variable)

---

## 🔍 Exploratory Data Analysis (EDA)

The analysis includes:

- Distribution Analysis
- Correlation Analysis
- Productivity Insights
- Internet Quality Impact
- Study Habits Evaluation
- Mental Health Assessment
- Burnout Analysis
- Exam Score Trends
- Interactive Visualizations using Plotly

---

## 🤖 Machine Learning Model

### Model Used

- Random Forest Regressor

### Prediction Target

```python
exam_score
```

### Data Preparation

- Feature Selection
- Categorical Encoding using One-Hot Encoding
- Train/Test Split (80% / 20%)

### Training Process

```python
RandomForestRegressor(
    n_estimators=100,
    random_state=42
)
```

---

## 📈 Model Performance

| Metric | Value |
|----------|----------|
| MAE | 3.98 |
| R² Score | 0.814 |

### Interpretation

- The model achieves an **R² score of 0.814**, meaning it explains approximately **81.4%** of the variance in student exam scores.
- The average prediction error is approximately **4 points**, demonstrating strong predictive performance.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Plotly
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## 📂 Project Structure

```text
├── Students.xlsx
├── student.ipynb
├── README.md
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/student-performance-analysis.git
```

Move into the project directory:

```bash
cd student-performance-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

---

## 📊 Key Findings

- Study hours positively impact exam performance.
- High productivity scores are associated with better academic outcomes.
- Mental health and focus index significantly influence performance.
- Excessive social media and gaming hours can negatively affect results.
- Internet quality plays an important role in online learning effectiveness.

---

## 🔮 Future Improvements

- Hyperparameter Optimization
- Cross Validation
- Additional Machine Learning Models
- Model Deployment with Flask/FastAPI
- Interactive Dashboard Development

---

## 👨‍💻 Author

**Mahmoud Mostafa**

Data Analysis & Machine Learning Project
