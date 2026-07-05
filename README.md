# 🏏 Cricket Player Performance Analysis (EDA)

## 📌 Overview

This project performs **Exploratory Data Analysis (EDA)** on an international cricket batting dataset using Python. The objective is to understand player performance, identify data quality issues, engineer meaningful features, and derive insights through statistical analysis and visualization.

The project demonstrates the complete EDA workflow—from data cleaning and preprocessing to feature engineering and player segmentation.

---

## 🎯 Objectives

- Explore the structure of the dataset
- Detect and handle missing values
- Identify duplicate and inconsistent records
- Validate data quality using domain-specific rules
- Perform feature engineering
- Analyze batting performance using statistical methods
- Segment players based on performance metrics
- Visualize important relationships between variables

---

## 📂 Dataset

The dataset contains batting statistics of cricket players, including attributes such as:

- Player Name
- Matches
- Innings
- Runs
- Balls Faced
- Batting Average
- Strike Rate
- Not Outs
- Highest Score
- Additional batting statistics

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 🔍 Exploratory Data Analysis Performed

### Data Understanding

- Dataset inspection
- Data types
- Summary statistics
- Unique values

### Data Quality Assessment

- Missing value detection
- Duplicate record detection
- Invalid data validation
- Consistency checks

Examples include:

- Innings cannot exceed Matches
- Not Outs cannot exceed Innings
- Missing numerical values identification

---

## 🧹 Data Cleaning

The notebook includes:

- Handling missing values
- Correcting invalid records
- Data type conversion
- Removing inconsistencies

Instead of filling all missing values with simple statistical measures, regression-based imputation was also explored for predicting missing values where appropriate.

---

## ⚙️ Feature Engineering

New analytical features were created to better evaluate batting performance.

Examples include:

- Runs per Ball
- Player Performance Categories

These engineered features provide additional insights beyond the original dataset.

---

## 📊 Visualizations

The project includes visual analysis such as:

- Scatter plots
- Distribution analysis
- Relationship between Runs and Balls Faced
- Player performance comparison

These visualizations help identify trends and performance patterns.

---

## 📈 Key Insights

Some observations from the analysis include:

- Data quality issues were identified and corrected before analysis.
- Strong relationships exist between Runs and Balls Faced.
- Feature engineering provides additional perspectives on batting efficiency.
- Players can be categorized into different performance groups using statistical measures.

---

## 📁 Project Structure

```
Cricket-Player-EDA/
│
├── Cricket_Player_EDA.ipynb
├── dataset.csv
├── README.md
└── images/
```

---

## 🚀 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Treatment
- Data Validation
- Feature Engineering
- Statistical Analysis
- Data Visualization
- Python for Data Analysis

---

## 📌 Future Improvements

Possible extensions include:

- Interactive dashboards using Power BI or Tableau
- Predictive modeling for player performance
- Clustering players based on batting style
- Performance trend analysis across seasons

---

## 👨‍💻 Author

**Vignesh Krishna**

MBA Business Analytics | Aspiring AI & Data Engineer

- GitHub: *(Add your GitHub profile)*
- LinkedIn: *(Add your LinkedIn profile)*