# 🎓 Dublin Business School (DBS) — Enrollment & Academic Performance Analytics

An operational data analytics pipeline modeling student demographics, academic performance (GPA distribution), and tuition revenue contribution across key academic departments at Dublin Business School.

## Visualizations
![DBS Faculty Revenue](dbs_faculty_revenue.png)

## Institutional Business Value
Higher education institutions in Ireland require granular visibility into student cohort performance and residency distributions to optimize international recruitment and academic support programs.

* **Faculty Revenue:** The **Department of Computing** and **School of Business** represent the primary tuition revenue drivers, supported strongly by international postgraduate enrollments.
* **Academic Risk Mitigation:** Isolates cohorts with GPAs below **2.3** to trigger targeted academic support and improve overall course completion rates.

## Tech Stack
* **Language:** Python 3.10+ (Pandas, NumPy, Matplotlib, Seaborn)
* **Tools:** JupyterLab, Git, GitHub

## Repository Structure
```text
.
├── 04_DBS_Enrollment_Analysis.ipynb  # Main Analysis Pipeline
├── dbs_student_records.csv           # Synthetic Student Dataset
├── dbs_faculty_summary.csv           # Aggregated Metrics Export
├── dbs_faculty_revenue.png           # Revenue Visualization
├── requirements.txt
└── README.md
```

## How to Run Locally
```bash
git clone https://github.com/sudo-khan/dbs-student-enrollment-analytics.git
cd dbs-student-enrollment-analytics
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
