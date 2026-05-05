# J003 — Student Admissions Data Cleaning & Analysis

A data analysis project that cleans and visualizes a raw student admissions dataset using Python and Plotly.

---

## 📁 Project Files

| File | Description |
|------|-------------|
| `J003-raw_file.csv` | Original raw dataset |
| `J003-notebook.ipynb` | Main Jupyter notebook (cleaning + visualizations) |
| `J003-cleaned_file.csv` | Output: cleaned dataset |
| `chart1_country_donut.png` | Student distribution by country |
| `chart2_status_country.png` | Admission status by country |
| `chart3_major_country_stacked.png` | Major distribution by country (%) |
| `chart4_gpa_major_hbar.png` | Average GPA by major |
| `chart5_gpa_violin_major.png` | GPA distribution by major |

---

## 📊 Dataset Overview

| Attribute | Value |
|-----------|-------|
| Raw rows | 2,966 |
| Cleaned rows | 2,909 |
| Columns (after cleaning) | 7 |
| Countries | Canada, Egypt, Germany, India, UK, USA |
| Majors | Arts, Business, Computer Science, Engineering, Medicine |
| Admission Statuses | Admitted, Rejected, Waitlisted |

---

## 🔧 What the Notebook Does

### 1. Load & Inspect Data
Reads the raw CSV and prints shape, column types, and null counts to identify deficiencies.

### 2. Fix Data Types
- `Application_Date` → converted from `string` to `datetime`
- `GPA` → confirmed as `float64`

### 3. Check Country Typos
Strips whitespace and normalizes country names. All 6 country values were already clean after normalization.

### 4. Handle Duplicate Student IDs
- 57 Student IDs appeared twice (114 rows total)
- Rows are sorted so records **with GPA come first**
- `drop_duplicates(keep='first')` removes the null-GPA duplicate
- Result: 57 rows removed, 0 duplicate IDs remain

### 5. Fill Missing GPA
Null GPA values (286 remaining after dedup) are filled using the **mean GPA of the same Country × Major group**:

```python
df_clean['GPA'] = df.groupby(['Country', 'Major'])['GPA'].transform(
    lambda x: x.fillna(x.mean())
)
df_clean['GPA'] = df_clean['GPA'].round(2)
```

### 6. Fill Missing Test_Score
Null Test_Score values (186) are filled using the **mean of the same Country × Major × Admission_Status group**:

```python
df_clean['Test_Score'] = df.groupby(
    ['Country', 'Major', 'Admission_Status']
)['Test_Score'].transform(lambda x: x.fillna(x.mean()))
```

### 7. Drop Irrelevant Column
`Extra_1` contained random words with no analytical value and was removed.

### 8. Save Cleaned File
```python
df_clean.to_csv("J003-cleaned_file.csv", index=False)
```

---

## 📈 Visualizations

| # | Chart | Type | Insight |
|---|-------|------|---------|
| 1 | Student Distribution by Country | Donut | ~461–518 students per country, nearly equal split |
| 2 | Admission Status by Country | Grouped Bar | Rejection is the dominant outcome across all countries |
| 3 | Major Distribution by Country | 100% Stacked Bar | Major proportions are consistent across all countries |
| 4 | Average GPA by Major | Horizontal Bar | GPAs cluster tightly between 2.94–3.03 across majors |
| 5 | GPA Distribution by Major | Violin + Box | All majors show similar GPA spread with median ~3.0 |

All charts are saved as `.png` files in the working directory.

---

## ▶️ How to Run

1. Install dependencies:
```bash
pip install pandas plotly kaleido
```

2. Place `J003-raw_file.csv` in the same folder as the notebook.

3. Open and run all cells in `J003-notebook.ipynb`.

4. Cleaned data and chart images will be saved to the same directory.

---

## 🛠️ Libraries Used

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning, and transformation |
| `plotly.express` | High-level chart creation |
| `plotly.graph_objects` | Fine-grained chart customization |
| `kaleido` | Exporting Plotly charts as PNG files |

---

## ⚠️ Known Issue in Notebook

Chart 3 (stacked bar) requires `major_country_pct` to be computed in a prior cell. If running cells out of order, run the **data aggregation cell** (Cell 12) before Chart 3.

