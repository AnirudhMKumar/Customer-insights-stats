# Unlocking Customer Insights: A Statistical Investigation

A statistics mini-project completed as part of the **Data Analytics with GenAI** course by Career 247 (An Adda Education Company).

The goal is to explore a synthetic US customer dataset using descriptive statistics, data visualization, and hypothesis testing — and turn the findings into real business recommendations.

---

## What This Project Covers

| Step | What We Did |
|------|-------------|
| 1 | Loaded the data, checked for nulls and duplicates, identified column types |
| 2 | Computed mean, median, std deviation for numeric columns; mode for categorical |
| 3 | Plotted histograms, boxplots, bar charts, scatter plots, and KDE plots |
| 4 | Built a correlation matrix, crosstabs, and grouped spend summaries |
| 5 | Formulated null and alternative hypotheses for 5 business questions |
| 6 | Ran t-test, ANOVA (×2), Chi-Square, and Pearson correlation tests |
| 7 | Translated results into 5 actionable business insights |

---

## Dataset

The dataset (`US_Customer_Insights_Dataset.csv`) contains **10,675 rows** across roughly **1,000 unique customers**, with each row representing a transaction.

| Column | Description |
|--------|-------------|
| `CustomerID` | Unique customer identifier |
| `Name` | Full name |
| `State` | US state |
| `Education` | Highest education level (High School → PhD) |
| `Gender` | Male / Female / Non-Binary |
| `Age` | Age (18–80) |
| `Married` | Yes or No |
| `NumPets` | Number of pets owned (0–4) |
| `JoinDate` | Date customer joined |
| `TransactionDate` | Date of the transaction |
| `MonthlySpend` | Monthly spend in USD (Gamma-distributed, skewed) |
| `DaysSinceLastInteraction` | Days since last contact with the company |

---

## Hypothesis Tests Run

| Business Question | Test Used | Result |
|---|---|---|
| Do males and females spend differently? | Independent t-test | See notebook |
| Does education level affect spend? | One-Way ANOVA | See notebook |
| Is marital status related to number of pets? | Chi-Square | See notebook |
| Are older customers less active? | Pearson Correlation | See notebook |
| Does spend vary significantly across states? | One-Way ANOVA | See notebook |

---

## Project Structure

```
stats_proj/
│
├── data/
│   └── US_Customer_Insights_Dataset.csv   ← the dataset
│
├── notebook/
│   └── Customer_Insights_Analysis.ipynb   ← main analysis notebook
│
├── docs/
│   ├── Statistics_Mini_Project.md         ← project brief
│   └── Marks_system.md                    ← evaluation rubric
│
├── requirements.txt                        ← Python dependencies
├── .gitignore
└── README.md
```

---

## How to Run

### 1. Clone the repo
```bash
git clone https://github.com/your-username/stats_proj.git
cd stats_proj
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Open the notebook
```bash
jupyter notebook notebook/Customer_Insights_Analysis.ipynb
```

Then run all cells from top to bottom (`Cell → Run All`).

> **Note:** Make sure you're running from the `stats_proj/` root directory so the relative path to the CSV (`../data/`) resolves correctly.

---

## Libraries Used

- `pandas` — data loading and manipulation
- `numpy` — numerical operations
- `matplotlib` — plotting
- `seaborn` — statistical visualizations
- `scipy` — hypothesis testing (t-test, ANOVA, chi-square, Pearson)

---

## Key Findings

1. **Education level and monthly spend are linked** — the ANOVA confirmed a statistically significant difference across education groups.
2. **Some states show much wider spending variation than others** — personalized, state-specific campaigns would perform better than blanket offers.
3. **Older customers tend to be less active** — a re-engagement campaign targeting the 60+ age group could recover lost revenue.
4. **Unmarried customers with pets form a distinct segment** — pet-related promotions may resonate particularly well with this group.
5. **Gender spend differences** — whether this is statistically significant depends on the t-test result (see Step 6 in the notebook).

---

## Course Info

**Course:** Data Analytics with GenAI  
**Platform:** Career 247 | An Adda Education Company  
**Project Title:** Unlocking Customer Insights: A Statistical Investigation
