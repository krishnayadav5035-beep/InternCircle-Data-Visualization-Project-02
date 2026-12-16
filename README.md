# 📊 Data Visualization with Matplotlib & Seaborn

## 📌 Project Overview

This project focuses on exploring and visualizing restaurant customer data using Python. The main objective is to understand customer spending patterns, tipping behaviour, and relationships between numerical variables through data visualization.

The project uses the Seaborn Tips dataset and creates four different visualizations to extract meaningful insights.

## 🎯 Project Objectives

- Understand restaurant customer spending patterns.
- Analyze tip distribution across different days.
- Explore the relationship between total bills and tips.
- Identify correlations between numerical variables.
- Create clear and informative data visualizations.

## 🛠️ Tools & Technologies

- Python 3.14.6
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📂 Dataset Information

**Dataset:** Tips Dataset (Seaborn)

The dataset contains restaurant information, including:

| Column | Description |
|---|---|
| total_bill | Total restaurant bill |
| tip | Tip amount |
| sex | Customer gender |
| smoker | Smoking status |
| day | Day of the week |
| time | Lunch or Dinner |
| size | Number of people at the table |

## 📈 Visualizations

### 1. Histogram – Distribution of Restaurant Bills
Analyzes how restaurant bills are distributed among customers.

**Insight:** Most restaurant bills range between $10 and $20.

### 2. Box Plot – Tips Across Different Days
Compares tip distributions across different days.

**Insight:** Sunday has the highest median tip among the four days.

### 3. Scatter Plot – Relationship Between Bill and Tip
Examines the relationship between total bill and tip amount.

**Insight:** Higher restaurant bills generally tend to be associated with higher tips.

### 4. Correlation Heatmap
Shows the correlation between numerical variables.

**Correlation Results:**

| Variables | Correlation |
|---|---:|
| Total Bill & Tip | 0.68 |
| Total Bill & Size | 0.60 |
| Tip & Size | 0.49 |

**Insight:** Total bill and tip have the strongest positive correlation (0.68).

## 💡 Key Findings

- Most customers spend between $10 and $20.
- Sunday has the highest median tip.
- Higher bills generally receive higher tips.
- Total bill and tip have a positive correlation of 0.68.
- Table size also has a positive relationship with total bill and tip.

## 📁 Project Files

- `project_2.ipynb` – Jupyter Notebook containing Python code and analysis.
- `tips_overview.png` – Final dashboard containing four visualizations.

## ▶️ How to Run This Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn notebook
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `project_2.ipynb`.
5. Run all cells to reproduce the analysis and visualizations.

## 📝 Conclusion

This project provided practical experience in data visualization using Python. By creating histograms, box plots, scatter plots, and correlation heatmaps, I learned how to analyze data, identify patterns, and communicate meaningful insights through visual representations.

## 👨‍💻 Author

**Krishna Yadav**

Data Science & AI Intern

GitHub: [krishnayadav5035-beep](https://github.com/krishnayadav5035-beep)

---

**Project:** InternCircle – Project 02  
**Topic:** Data Visualization with Matplotlib & Seaborn
