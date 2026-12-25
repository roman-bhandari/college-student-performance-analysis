# College Student Performance Data Cleaning and Analysis

A Python data-analysis project that cleans, explores, visualizes, and exports a synthetic college-student dataset.

## Overview

The original CSV contains **620 records**. Repeated `Student_ID` values are removed by keeping the first occurrence, leaving **600 unique student records**. The workflow handles missing values, standardizes categorical labels, calculates average subject marks, performs exploratory data analysis (EDA), and exports the cleaned results to CSV and Excel.

**Important:** This is a synthetic educational dataset. It does not contain real student records or represent an actual institution.

## Tools and libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- OpenPyXL

## Project structure

```text
college-student-performance-analysis/
├── data/
│   └── nepal_college_student_performance_analytics.csv
├── notebooks/
│   └── student_performance_analysis.ipynb
├── outputs/
│   ├── cleaned_student_data.csv
│   └── plots/
├── reports/
│   └── cleaned_student_data.xlsx
├── requirements.txt
└── README.md
```

## Workflow

1. Load and inspect the original CSV.
2. Check duplicate student IDs and missing values.
3. Remove duplicate IDs, retaining the first occurrence.
4. Fill missing numeric values with the column median.
5. Fill missing categorical values with the column mode.
6. Standardize whitespace and category capitalization.
7. Calculate `Average` from Mathematics, Science, and English marks.
8. Explore descriptive statistics and department-level performance.
9. Visualize attendance, study hours, marks, and correlations.
10. Export cleaned data and analysis summaries.

## Selected results

| Metric | Result |
|---|---:|
| Original records | 620 |
| Cleaned records | 600 |
| Columns after adding Average | 15 |
| Mean average marks | 68.83 |
| Median average marks | 69.33 |
| Standard deviation | 11.1 |
| Attendance vs average correlation | 0.242 |
| Study hours vs average correlation | 0.32 |

### Department-wise mean average marks

| Department | Mean average marks |
|---|---:|
| Civil | 70.19 |
| Mechanical | 69.70 |
| Electrical | 68.37 |
| Electronics | 68.31 |
| Computer | 68.26 |

These correlations describe associations in this synthetic dataset. They do not show that attendance or study hours cause changes in marks.

## How to run

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open `notebooks/student_performance_analysis.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
5. Run the notebook cells from top to bottom.

The notebook reads the raw CSV from `data/` and writes cleaned data and plots to `outputs/`, and the Excel workbook to `reports/`.

## Learning outcomes

- Data inspection and cleaning with Pandas.
- Duplicate detection and handling missing values.
- Numerical analysis with NumPy and Pandas.
- Exploratory data analysis.
- Descriptive statistics and correlation.
- Data visualization with Matplotlib and Seaborn.
- Exporting analysis results to Excel with OpenPyXL.

## Author

**Roman Bhandari**  
Electronics, Communication and Information Engineering Student  
IOE, Purwanchal Campus, Dharan, Nepal

- GitHub: https://github.com/roman-bhandari
- LinkedIn: https://linkedin.com/in/roman-bhandari-403a42390/
