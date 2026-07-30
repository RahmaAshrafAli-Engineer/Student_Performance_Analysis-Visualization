# 🎓 Student Performance Analysis & Visualization

**Exploratory Data Analysis on the Students Performance dataset — uncovering how gender, parental background, lunch type, and test preparation shape academic outcomes.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Key Questions](#-key-questions)
- [Tools & Libraries](#️-tools--libraries)
- [Project Structure](#-project-structure)
- [Methodology](#-methodology)
- [Visual Highlights](#-visual-highlights)
- [Key Insights](#-key-insights)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## 📌 Overview

Understanding the factors that shape academic achievement is essential to improving educational outcomes. This project performs an **Exploratory Data Analysis (EDA)** on the **Students Performance** dataset to identify how demographic and preparatory factors — gender, race/ethnicity, parental education, lunch type, and test preparation — relate to exam results in **math, reading, and writing**.

The analysis moves from data cleaning and validation, through univariate and bivariate exploration, to a final set of data-driven insights, all fully visualized with `matplotlib` and `seaborn`.

---

## 📊 Dataset

| | |
|---|---|
| **Records** | 1,000 students |
| **Attributes** | 8 (5 categorical, 3 numeric) |
| **Missing values** | 0 |
| **Duplicate rows** | 0 |

**Categorical attributes:** `gender` · `race/ethnicity` · `parental level of education` · `lunch` · `test preparation course`

**Numeric attributes:** `math score` · `reading score` · `writing score`

---

## ❓ Key Questions

- Do gender and background predict subject-level performance?
- Does completing a test preparation course improve scores?
- How much do parental education and lunch type matter?
- How closely are math, reading, and writing scores related?

---

## 🛠️ Tools & Libraries

- **Python 3**
- **pandas** — data loading, cleaning, and aggregation
- **numpy** — numerical operations
- **matplotlib** & **seaborn** — static visualizations
- **Jupyter Notebook** — interactive analysis environment

---

## 📁 Project Structure

```
student-performance-analysis/
│
├── Rahma_Ashraf_Ali_Faragallah_-_Student_Performance_Analysis_Visualization.ipynb
├── StudentsPerformance.csv
├── images/
│   ├── gender_distribution.png
│   ├── test_prep_vs_scores.png
│   ├── correlation_heatmap.png
│   └── parental_education_vs_math.png
├── requirements.txt
└── README.md
```

---

## 🔍 Methodology

1. **Clean & Validate** — inspect structure, check for missing values and duplicates
2. **Univariate Analysis** — distribution of each demographic attribute and each score
3. **Bivariate Analysis** — cross-tabulate scores against gender, test prep, parental education, and lunch type
4. **Correlation Check** — relationships between the three subject scores
5. **Synthesize** — translate patterns into actionable insights

---

## 🖼️ Visual Highlights

<table>
<tr>
<td width="50%"><img src="images/gender_distribution.png" alt="Gender Distribution"></td>
<td width="50%"><img src="images/test_prep_vs_scores.png" alt="Test Preparation vs Scores"></td>
</tr>
<tr>
<td width="50%"><img src="images/parental_education_vs_math.png" alt="Parental Education vs Math Score"></td>
<td width="50%"><img src="images/correlation_heatmap.png" alt="Score Correlation Heatmap"></td>
</tr>
</table>

*Full set of visualizations — including box plots, outlier detection, and additional bivariate breakdowns — is available in the notebook.*

---

## 💡 Key Insights

- 🎯 **Test preparation is the strongest single lever** — completing the course adds ~5.6–9.9 points per subject, the largest controllable factor in the dataset.
- 🍽️ **Lunch type shows the widest performance gap** — an 11.1-point math gap between standard and free/reduced lunch groups hints at underlying socio-economic effects.
- 👩‍🎓👨‍🎓 **Gender shapes different strengths** — male students edge ahead in math; female students lead clearly in reading and writing.
- 🎓 **Parental education correlates with math scores** — scores rise steadily from high school to master's-level parental education (+7.6 points).
- 📚 **Reading and writing are tightly linked** — a 0.95 correlation means the two skills move almost together across students.
- 🌍 **Ethnicity groups show a real, if secondary, spread** — a ~9.8-point average gap separates the highest- and lowest-scoring groups.

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/student-performance-analysis.git
cd student-performance-analysis

# 2. Create a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook "Rahma_Ashraf_Ali_Faragallah_-_Student_Performance_Analysis_Visualization.ipynb"
```

**requirements.txt**
```
pandas
numpy
matplotlib
seaborn
jupyter
```

---

## 👤 Author

**Rahma Ashraf Ali Faragallah**

If you found this project useful or interesting, consider giving it a ⭐ on GitHub!
