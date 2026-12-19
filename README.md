# 👥 HR Analytics Dashboard | Power BI

**Workforce Performance & Attrition Insights**

![Dashboard Overview](screenshots/dashboard_overview.png)

## 📌 Project Overview
This Power BI dashboard analyzes employee data to help HR teams understand
attrition, performance, compensation, diversity, and job satisfaction, and
make data-driven workforce decisions.

## 🎯 Objectives
- Identify why and where employees are leaving
- Compare performance and attrition across departments
- Understand salary distribution across job roles
- Monitor gender and age diversity
- Measure job satisfaction by department

## 📊 Key Metrics
| Metric | Value |
|---|---|
| Total Employees | 1,470 |
| Attrition Rate | 16.12% |
| Average Salary | 6.50K |
| Average Tenure | 7.01 years |
| Performance Rate | 39.5% |
| Average Score | 3.15 |

## 🔍 Key Insights
- **237 employees left** while 1,233 stayed (83.88% retention).
- **Sales has the highest attrition (20.63%)**, followed by HR (19.05%) and R&D (13.84%).
- R&D is the largest department with 961 employees.
- The workforce is 60% male and 40% female.
- Most employees are aged 26–35 (606), followed by 36–45 (468).
- Managers and Research Directors have the highest monthly incomes.

## 🧩 Dashboard Features
- Interactive filters: Department, EmpID, Gender, JobRole, SalarySlab
- Attrition donut chart
- Department performance bar chart
- Monthly income by job role (area chart)
- Gender diversity chart
- Age group treemap
- Job satisfaction heatmap
- Employee ID search

## 🛠️ Tools Used
- Power BI Desktop
- DAX (measures and calculated columns)
- Power Query (data cleaning)
- Excel / CSV

## 📁 Repository Structure
```
├── data/          → Dataset (CSV)
├── dashboard/     → Power BI file (.pbix)
├── screenshots/   → Dashboard images
└── README.md
```

## ▶️ How to Use
1. Download or clone this repository.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. Open `dashboard/HR_Analytics_Dashboard.pbix`.
4. If prompted, update the data source path to `data/hr_analytics_dataset.csv`.

## 👤 Author
**Nikhil Pore**
[LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)

⭐ If you found this project useful, please star the repo!
