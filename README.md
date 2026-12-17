# 📊 Student Performance Analysis – Exploratory Data Analysis (EDA)

An exploratory data analysis of secondary-school student performance in Mathematics, using Python. The project cleans the data, summarizes it statistically, visualizes key relationships, and identifies the factors most associated with students' final grades.

---

## 📁 Dataset

- **Source:** [UCI Machine Learning Repository – Student Performance Dataset](https://archive.ics.uci.edu/ml/datasets/Student+Performance)
- **File used:** `student-mat.csv` (Mathematics course)
- **Size:** 395 students × 33 features
- **Target variable:** `G3` (final grade, scale 0–20)

| Feature group | Examples |
|---|---|
| Demographics | `sex`, `age`, `address`, `famsize` |
| Family background | `Medu`, `Fedu`, `Mjob`, `Fjob`, `famrel` |
| Study habits | `studytime`, `failures`, `absences`, `paid`, `schoolsup` |
| Lifestyle | `freetime`, `goout`, `Dalc`, `Walc`, `health` |
| Grades | `G1` (1st period), `G2` (2nd period), `G3` (final) |

The dataset is downloaded automatically in the script, so no manual download is needed.

---

## 🛠️ Tech Stack

- Python 3
- pandas
- NumPy
- Matplotlib
- Seaborn
- requests

---

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

**2. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn requests
```

**3. Run the analysis**

```bash
python eda_student_performance.py
```

An internet connection is required to fetch the dataset.

---

## 🔍 Project Workflow

1. **Import libraries** and configure plot style
2. **Load the dataset** directly from the UCI repository
3. **Dataset overview** – shape, data types, column names
4. **Data cleaning** – check for missing values and duplicates
5. **Statistical summary** – mean, median, min, max, standard deviation
6. **Visualizations**
   - Distribution of final grades
   - Study time vs. final grade
   - Gender vs. performance
   - Absences vs. final grade
   - Correlation heatmap
   - Average grade by study time and by previous failures
   - Average G1 vs. G2 vs. G3
7. **Key findings and conclusions**
8. **Export** the cleaned dataset to CSV

---

## 📈 Key Findings

### Data quality
- 395 records, **no missing values** and **no duplicates**

### Final grade (G3) summary

| Metric | Value |
|---|---|
| Mean | 10.42 |
| Median | 11.0 |
| Std. deviation | 4.58 |
| Min | 0 |
| Max | 20 |

### Correlation with final grade

| Feature | Correlation with G3 |
|---|---|
| `G2` | 0.90 |
| `G1` | 0.80 |
| `Medu` (mother's education) | 0.22 |
| `Fedu` (father's education) | 0.15 |
| `studytime` | 0.10 |
| `absences` | 0.03 |
| `age` | -0.16 |
| `failures` | -0.36 |

### Average final grade by study time

| Study time level | Avg. G3 |
|---|---|
| 1 (lowest) | 10.05 |
| 2 | 10.17 |
| 3 | 11.40 |
| 4 (highest) | 11.26 |

### Average final grade by previous failures

| Past failures | Avg. G3 |
|---|---|
| 0 | 11.25 |
| 1 | 8.12 |
| 2 | 6.24 |
| 3 | 5.69 |

---

## 💡 Conclusions

1. **Earlier grades are the strongest predictors.** `G1` and `G2` are very strongly correlated with `G3`, so students tend to keep performing at their earlier level.
2. **Previous failures matter most among non-grade factors.** Students with no past failures average about 11.3, versus under 6 for those with three failures.
3. **Study time shows a modest positive trend.** Students studying more tend to score higher, though the correlation is weak (~0.10).
4. **Parental education has a mild positive link** with final grades.
5. **Absences show almost no linear correlation** with final grades in this dataset (0.03). This is somewhat surprising and may reflect a non-linear relationship or outliers (max absences is 75).

> ⚠️ **Note:** Correlation does not imply causation. These findings describe associations in this dataset only.

---

## 🔮 Possible Future Work

- Handle outliers in `absences` and revisit its relationship with `G3`
- Investigate students with a final grade of 0
- Encode categorical variables and include them in the correlation analysis
- Compare the Mathematics and Portuguese datasets
- Build predictive models (e.g., linear regression, random forest) to predict `G3`
- Test group differences statistically (t-tests, ANOVA)

---

## 📂 Repository Structure

```
├── eda_student_performance.py        # Main analysis script
├── cleaned_student_performance.csv   # Output: cleaned dataset
└── README.md
```

---

## 📚 Citation

P. Cortez and A. Silva. *Using Data Mining to Predict Secondary School Student Performance.* In Proceedings of 5th Future Business Technology Conference (FUBUTEC 2008), pp. 5–12, Porto, Portugal, April 2008.

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If you found this project useful, consider giving it a star!
