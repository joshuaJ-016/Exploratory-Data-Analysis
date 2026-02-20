# Titanic Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project performs an in-depth Exploratory Data Analysis (EDA) on the Titanic dataset to uncover patterns, trends, and key factors that influenced passenger survival.

## 🎯 Objective
To analyze passenger data using statistical and visualization techniques and derive meaningful insights related to survival.

## 🛠️ Tools & Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Dataset
- `train.csv` – Training dataset with survival labels
- `test.csv` – Test dataset
- `gender_submission.csv` – Sample submission

## 🔍 Key Analysis Performed
### 1. Data Understanding
- Checked dataset structure using `.info()` and `.describe()`
- Identified missing values in Age, Cabin, and Embarked

### 2. Univariate Analysis
- Survival distribution
- Age and Fare distribution
- Passenger class and gender distribution

### 3. Bivariate Analysis
- Survival vs Gender, Pclass, Age, Fare
- Boxplots and correlation heatmaps
- Pairplot for feature relationships

## 📊 Key Insights
- Female passengers had a significantly higher survival rate
- First-class passengers were more likely to survive
- Higher fares were associated with better survival chances
- Younger passengers had slightly higher survival rates
- Missing data (especially Cabin) needs preprocessing

## 📁 Project Structure
- `task 5-checkpoint.ipynb` – Jupyter Notebook
- `Titanic EDA.pdf` – Analysis Report
- `README.md` – Project Documentation

## 🚀 Conclusion
This analysis highlights the importance of feature relationships in predicting survival and builds a strong foundation for further machine learning models.

## 👤 Author
Joshua James
