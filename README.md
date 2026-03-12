# 📊 Measuring Training Effectiveness Through Tableau

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=Tableau&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![HR Analytics](https://img.shields.io/badge/HR%20Analytics-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> An interactive Tableau dashboard project that analyzes and visualizes corporate training program effectiveness across departments, centers, and trainers — enabling data-driven HR decisions.

---

## 📌 Project Overview

This project provides a comprehensive view of employee training performance using Tableau. It tracks **pre/post assessment scores**, **completion rates**, **feedback scores**, and **training hours** across various programs, departments, and trainers.

The goal is to help HR teams and management answer questions like:
- Which departments show the most improvement after training?
- Which trainers deliver the highest feedback scores?
- Which programs have the lowest completion rates and need attention?
- How do training hours correlate with performance improvements?

---

## 🗂️ Repository Structure

```
📁 Measuring-Training-Effectiveness-Tableau/
│
├── 📊 Measurin_training_effectiveness_through_tableau.twbx   # Main Tableau Packaged Workbook
├── 📄 README.md                                               # Project documentation
└── 📁 screenshots/                                            # Dashboard preview images (optional)
```

---

## 📂 Data Sources

The workbook connects to **three data tables** sourced from an Excel file (`New Project Data.xlsx`):

| Table | Fields |
|-------|--------|
| **Employee Info** | Employee ID, Employee Name, Department, Center |
| **Training Info** | Employee ID, Program Name, Program Type, Trainer Name, Training Date, Training Hours |
| **Assessment & Feedback** | Employee ID, Pre Score, Post Score, Feedback Score, Completion Status |

> 📌 The data is embedded in the `.twbx` packaged workbook — no external data connection is required.

---

## 📈 Dashboards & Sheets

### 🏠 Dashboards
| Dashboard | Description |
|-----------|-------------|
| **Home** | Entry point / navigation dashboard |
| **Concept Note** | Project background and objectives |
| **Dashboard 1** | Core training metrics overview |
| **Dashboard 2** | Department and center performance |
| **Dashboard 3** | Trainer and program effectiveness |
| **Dashboards** | Summary/compiled view |

### 📋 Worksheets (27 Sheets)
| Sheet Name | Insight |
|------------|---------|
| AVG Post Score by Department | Departmental learning outcomes |
| Average Feedback Score by Department | Satisfaction per department |
| Average Feedback Score by Trainer | Trainer effectiveness |
| Average Post Score Over Time | Learning trend analysis |
| Average Post Score by Center | Center-level performance |
| Avg Completion Rate | Overall program completion |
| Pre vs. Post Score Trend by Program Type | Score improvement by program category |
| Score Improvement | Employee-level score delta |
| Score Improvement by Program Name | Program-level impact |
| Completion Rate by Program Type | Completion breakdown by type |
| Trainer-wise Completion Rate | Trainer effectiveness |
| Training Hours by Department | Training investment by dept |
| Training Hours by Program | Program-level effort |
| Training Hours per Trainer | Trainer workload |
| Trainings Over Time | Historical trend |
| Center vs Department | Cross-analysis view |
| Program Count by Center | Training distribution |
| Training Completion Summary | Summary stats |
| Feedback by Department | Dept-level feedback deep dive |
| + More supporting sheets | Additional analysis |

---

## 🚀 How to Open the Project

### Prerequisites
- [Tableau Desktop](https://www.tableau.com/products/desktop) (version 2021.1 or later recommended)  
  **OR**
- [Tableau Public](https://public.tableau.com/en-us/s/download) *(Free)*

### Steps
1. **Clone this repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Measuring-Training-Effectiveness-Tableau.git
   ```

2. **Navigate to the project folder:**
   ```bash
   cd Measuring-Training-Effectiveness-Tableau
   ```

3. **Open the workbook:**
   - Double-click `Measurin_training_effectiveness_through_tableau.twbx`
   - OR open Tableau → File → Open → select the `.twbx` file

4. **Explore the dashboards** starting from the **Home** dashboard.

---

## 💡 Key Insights You Can Derive

- 📊 **Score Improvement** — Measure knowledge gain (Post Score − Pre Score) per employee, program, or department
- 🏆 **Top Performing Trainers** — Identify trainers with highest feedback and completion rates
- ⚠️ **Low Completion Programs** — Spot programs needing curriculum revision
- 📅 **Training Trends** — Visualize when and where training is most concentrated
- 🏢 **Department Benchmarking** — Compare learning outcomes across departments and centers

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Tableau Desktop / Public** | Dashboard creation & visualization |
| **Microsoft Excel (Google Drive)** | Source data storage |
| **Tableau Hyper Extract** | Embedded data cache (`.hyper` file) |

---

## 📸 Dashboard Preview

> *(Add screenshots of your dashboards here for a visual preview)*

To add screenshots:
1. Take screenshots of your dashboards in Tableau
2. Upload them to a `screenshots/` folder in this repo
3. Reference them like:
```markdown
![Dashboard 1](screenshots/dashboard1.png)
```

---

## 👤 Author

**Ekta** 
📧 ekta.primabiz@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/YOUR_PROFILE) | [Tableau Public](https://public.tableau.com/YOUR_PROFILE)

---

## 📃 License

This project is for educational and portfolio purposes.  
Feel free to explore and learn from the dashboard structure.

---

## 🌟 If you find this project helpful, please give it a ⭐!
