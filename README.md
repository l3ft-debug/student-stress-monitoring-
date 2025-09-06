# Student Stress Monitoring Dataset – Exploratory Data Analysis

This repository provides a comprehensive Jupyter Notebook for **exploratory data analysis (EDA), statistical testing, clustering, and interactive visualization** of a Student Stress Monitoring Dataset.

## 📦 Contents

- **Student_Stress_Exploratory_Analysis.ipynb**  
  Main notebook with:
  - Data loading & cleaning
  - Stress level distribution analysis
  - Demographic breakdowns (gender, age, etc.)
  - Correlation & hypothesis testing (sleep, workload, etc.)
  - K-Means clustering of student stress profiles
  - Visualization with Matplotlib, Seaborn, Plotly
  - *Bonus*: Streamlit dashboard snippet for interactive analysis

- **Stress_Dataset.csv**  
  Example dataset with student stress survey responses.

## 🚀 Quick Start

1. **Clone this repository** and place `Stress_Dataset.csv` in the same directory as the notebook.

2. **Open and run** the `Student_Stress_Exploratory_Analysis.ipynb` notebook in Jupyter.  
   Make sure to install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn plotly
   ```

3. *(Optional)* For interactive dashboard:
   - Copy the Streamlit code snippet from the notebook into an `app.py` file.
   - Run the app:
     ```bash
     pip install streamlit
     streamlit run app.py
     ```

## 🧩 Features

- **Stress Category Distribution:**  
  Pie chart showing the proportion of students experiencing different stress types (Eustress, Distress, No Stress).

- **Demographic Insights:**  
  Breakdown of stress levels by gender and age.

- **Correlation & Hypothesis Testing:**  
  - Relationships between sleep, academic workload, and stress.
  - Statistical tests (Pearson, Chi-square).

- **Clustering:**  
  Groups students into clusters (e.g., "High-stress with poor sleep", "Low-stress healthy" etc.) using K-Means.

- **Visualizations:**  
  - Barplots, boxplots, and heatmaps.
  - Interactive dashboard using Plotly and Streamlit (optional).

## 📝 Customization

- Add additional features or time-based analysis by extending the notebook.
- Modify dashboard widgets for your own reporting or data exploration needs.

## 📜 License

This project is open-source and free to use for educational and research purposes.

---

*Feel free to fork, adapt, and contribute!*
