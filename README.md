# 🧹 Data Cleaning with Pandas

This notebook covers practical data cleaning workflows using Python and pandas, 
applied to two datasets: athlete run times and student academic records.

## 📂 Datasets
- **Run Times.xlsx** — Tracks athlete performance including run time, warm-up time, 
  location, dates, weather, and fees.
- **Student Grades** — Records student names, enrolled classes, academic year, and grades.

## 🔧 Cleaning Techniques Covered
- Fixing inconsistent data types (e.g., `"3 min"` → `3.0`)
- Standardizing inconsistent string values (e.g., `"school"`, `School` → unified format)
- Removing currency symbols and converting to numeric (e.g., `$2.50` → `2.5`)
- Handling missing values (`NaN`) — detection, filtering, and imputation
- Removing duplicate rows
- Converting boolean columns to integer flags (`True/False` → `1/0`)
- Identifying and handling outliers (e.g., low grades)

## 🛠️ Tools & Libraries
- Python 3.x
- pandas

## 🚀 Getting Started
```bash
pip install pandas openpyxl
jupyter notebook cleaning_data.ipynb
```
