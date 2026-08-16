# 🏥 Hospital Performance & Patient Insights Dashboard

### Healthcare Analytics | Business Intelligence | Microsoft Excel

An interactive healthcare analytics dashboard developed in **Microsoft Excel** to transform **7,000 patient records** into actionable insights across hospital operations, financial performance, departmental workload, admission patterns, treatment costs, length of stay, and patient outcomes.

The project focuses on answering **business-driven questions rather than simply presenting descriptive statistics**, enabling hospital stakeholders to explore performance across departments, admission types, and time periods.

---

## 📊 Dashboard Preview

![Hospital Performance & Patient Insights Dashboard](./Dashboard_preview.png)

---

## 🎯 Project Objective

Healthcare organizations generate large volumes of operational and patient data, but raw data alone does not provide meaningful business value.

The objective of this project was to transform raw hospital patient records into an **interactive management dashboard** that enables stakeholders to:

- Monitor patient demand and workload
- Identify high-volume departments
- Understand treatment-cost concentration
- Compare average treatment costs across departments
- Analyze admission patterns
- Monitor readmission performance
- Evaluate average length of stay
- Identify areas requiring further operational or financial investigation

The dashboard was designed with a **decision-support perspective**, connecting operational metrics, financial metrics, and patient-outcome indicators in a single analytical view.

---

# 🔍 Business Questions

The analysis was structured around the following business questions:

### 1. Patient Demand

**How does patient volume change over time?**

Helps identify changes in hospital demand and periods requiring closer capacity planning.

### 2. Department Workload

**Which departments handle the highest number of patients?**

Provides visibility into departmental workload and highlights high-demand areas.

### 3. Financial Impact

**Which departments contribute most to total treatment costs?**

Helps management understand where healthcare expenditure is concentrated.

### 4. Admission Patterns

**What proportion of patients are admitted through OPD, Emergency, and Planned admissions?**

Provides insight into the composition of hospital workload.

### 5. Patient Outcomes

**Which departments have comparatively higher 30-day readmission rates?**

Helps identify departments that may require further investigation into patient outcomes and post-discharge processes.

### 6. Cost Intensity

**Which departments have higher average treatment costs per patient?**

Separates the effect of patient volume from per-patient treatment cost and provides a deeper view of financial impact.

---

# 📌 Key Performance Indicators

| KPI | Overall Result | Business Purpose |
|---|---:|---|
| 👥 Total Patients | **7,000** | Measures overall patient volume |
| 💰 Total Treatment Cost | **₹25.53 Cr** | Measures overall treatment expenditure |
| 💵 Average Treatment Cost | **₹36,468** | Measures average cost per patient |
| ⏱️ Average Length of Stay | **2.9 Days** | Monitors average patient stay |
| 🔄 30-Day Readmission Rate | **6.91%** | Monitors readmission performance |

These KPIs provide an executive-level overview before users drill down into individual departments, admission types, or time periods.

---

# 📈 Dashboard Visualizations

The dashboard contains six business-focused visualizations.

## 1. Monthly Patient Volume Trend

**Business Question:**  
How does patient demand change month-over-month?

Provides a time-based view of patient volume across **January 2025 to June 2026**.

### Business Impact

- Helps identify demand patterns
- Supports capacity planning
- Highlights periods requiring further investigation
- Provides a foundation for workforce and resource planning

---

## 2. Patient Volume by Department

**Business Question:**  
Which departments handle the highest patient workload?

### Key Finding

**General Medicine recorded the highest patient volume with 1,556 patients**, representing approximately **22.2% of all patient records**.

### Business Impact

High-volume departments can be prioritized for further analysis of:

- Staffing requirements
- Capacity utilization
- Patient flow
- Resource allocation

Patient volume is treated as an indicator for further investigation rather than proof of operational inefficiency.

---

## 3. Treatment Cost by Department

**Business Question:**  
Which departments have the greatest total financial impact?

### Key Finding

**Cardiology recorded the highest total treatment cost at approximately ₹5.89 Cr**, followed by Orthopedics at approximately ₹5.23 Cr.

Cardiology handled fewer patients than General Medicine but generated substantially higher total treatment costs.

### Business Impact

This highlights departments that may warrant deeper financial analysis, including:

- Treatment intensity
- Patient case mix
- High-cost procedures
- Resource utilization
- Cost structure

Higher cost is not automatically interpreted as inefficiency; it identifies an area for further investigation.

---

## 4. Patient Admission Mix

**Business Question:**  
What type of admissions contribute to overall hospital workload?

### Admission Mix

- **OPD — 40%**
- **Emergency — 31%**
- **Planned — 29%**

### Key Finding

OPD represents the largest admission category at **40%**, while Emergency admissions account for a substantial **31%** of patient volume.

### Business Impact

The emergency share indicates that emergency services represent an important component of hospital workload and may require further capacity and operational analysis.

---

## 5. 30-Day Readmission Rate by Department

**Business Question:**  
Which departments have comparatively higher readmission rates?

### Key Finding

**Pediatrics recorded the highest readmission rate at 8.43%**, compared with the overall hospital rate of **6.91%**.

Departments above the overall rate include:

| Department | Readmission Rate |
|---|---:|
| Pediatrics | **8.43%** |
| Neurology | **7.74%** |
| Orthopedics | **7.18%** |
| General Medicine | **7.07%** |

### Business Impact

These results can help prioritize departments for deeper investigation into:

- Patient case mix
- Discharge planning
- Follow-up processes
- Post-discharge care
- Treatment complexity

The analysis identifies areas for investigation rather than assuming a specific cause of readmission.

---

## 6. Department Volume vs Average Treatment Cost

**Business Question:**  
Do high-volume departments also have high average treatment costs?

This visualization combines:

- Patient Volume
- Average Treatment Cost per Patient

### Key Findings

| Department | Patients | Average Treatment Cost |
|---|---:|---:|
| General Medicine | **1,556** | **₹26,451** |
| Cardiology | **1,147** | **₹51,366** |
| Neurology | **762** | **₹51,983** |

### Business Impact

> **High patient volume does not necessarily translate into high treatment cost per patient.**

This distinction helps management identify departments with:

- High operational workload
- High per-patient financial impact
- High volume but relatively lower average cost
- Lower volume but higher treatment intensity

This provides a more meaningful perspective than analyzing total treatment cost alone.

---

# 🎛️ Interactive Dashboard Features

The dashboard allows users to move from high-level performance monitoring to focused segment analysis.

### Department Slicer

Users can filter by:

- Cardiology
- Dermatology
- ENT
- General Medicine
- Gynecology
- Neurology
- Orthopedics
- Pediatrics

### Admission Type Slicer

Users can analyze:

- OPD
- Emergency
- Planned

### Admission Date Timeline

The dashboard supports time-based filtering across:

**January 2025 – June 2026**

### Dynamic KPI Cards

The KPI cards update based on selected dashboard filters, allowing users to analyze specific segments rather than relying only on overall hospital metrics.

For example:

**Department = Cardiology**  
**Admission Type = Emergency**  
**Period = Selected Months**

The dashboard updates to show the corresponding performance for that segment.

---

# 🧹 Data Quality & Validation

Before analysis, the dataset was reviewed for key data-quality issues.

Validation included checks for:

- Total record count
- Patient ID completeness
- Duplicate Patient IDs
- Missing ages
- Missing departments
- Missing diagnoses
- Missing admission dates
- Missing treatment costs
- Missing length of stay
- Missing satisfaction scores
- Invalid age values
- Negative treatment costs
- Negative length-of-stay values
- Invalid satisfaction scores
- Admission/discharge date consistency

### Validation Result

The dataset contained **7,000 patient records**, and key validation checks were completed before building the analytical layer to improve confidence in dashboard outputs.

---

# 🔄 End-to-End Analytical Workflow

```text
Raw Healthcare Data
        ↓
Data Import
        ↓
Data Cleaning & Validation
        ↓
Business Question Definition
        ↓
KPI Development
        ↓
PivotTable Analysis
        ↓
PivotChart Development
        ↓
Interactive Slicers & Timeline
        ↓
Dashboard Design
        ↓
Business Insights
        ↓
Decision Support

##🧮 Analytical Approach
Patient Volume

Patient records were counted to measure demand and departmental workload.

Total Treatment Cost

Treatment costs were aggregated to identify overall and department-level financial impact.

Average Treatment Cost

Average treatment cost was used to measure per-patient financial impact, allowing comparison beyond total cost.

Average Length of Stay

Average LOS was used to understand typical patient stay duration.

Readmission Rate

Readmission_Flag was analyzed using its average value:

1 = Readmitted
0 = Not Readmitted

Therefore:

Average Readmission Flag = Readmission Rate

💼 Business Impact

The dashboard brings together three major decision areas:

🏥 Operational Performance
Patient demand
Department workload
Admission mix
Length of stay
💰 Financial Performance
Total treatment expenditure
Department-level treatment cost
Average treatment cost
❤️ Patient Outcomes
Readmission rate
Department-level outcome comparison

The dashboard helps stakeholders identify where workload is concentrated, where financial impact is highest, and where patient outcomes may require deeper investigation.

This enables a more structured approach to operational, financial, and patient-outcome discussions.

🛠️ Tools & Technologies
Tools
Microsoft Excel
Excel Features
Excel Tables
PivotTables
PivotCharts
Slicers
Timelines
Dynamic KPI Cards
Custom Number Formatting
Conditional Formatting
Data Validation
Analytics Skills
Data Cleaning
Data Quality Validation
Exploratory Data Analysis
KPI Development
Business Question Formulation
Business Analysis
Data Visualization
Dashboard Development
Insight Generation
Decision-Support Reporting

📂 Project Structure
hospital-performance-patient-insights/
│
├── Hospital_Performance_Patient_Insights.xlsx
├── Dashboard_preview.png
├── README.md
│
└── screenshots/
    ├── dashboard.png
    ├── interactive-filters.png
    └── analysis.png
#📥 Project Files
### 📊 Interactive Excel Dashboard

[**Download / Open the Excel Workbook**](./Hospital_Performance_Patient_Insights.xlsx)

The workbook contains:

Raw healthcare data
Data validation
Analytical calculations
PivotTables
KPI analysis
PivotCharts
Interactive slicers
Admission date timeline
Final dashboard
🖼️ Dashboard Preview

[**View Dashboard Preview**](./Dashboard_preview.png)
View Dashboard Preview

📸 Supporting Screenshots

View Project Screenshots

🎓 Skills Demonstrated

This project demonstrates practical ability in:

Healthcare Analytics
Business Intelligence
Data Cleaning & Validation
KPI Development
Exploratory Data Analysis
Operational Analytics
Financial Analysis
Patient Outcome Analysis
Data Visualization
Interactive Dashboard Development
Business Insight Generation
Data-Driven Decision Support
🚀 Key Takeaway

This project demonstrates the complete analytics lifecycle:

Raw Data → Data Quality → Business Questions → KPIs → Analysis → Visualization → Insights → Decision Support

The goal was not simply to create an Excel dashboard, but to demonstrate how raw healthcare data can be transformed into a structured, interactive analytical solution that supports operational, financial, and patient-outcome decision-making.

👤 Project Information
Category	Details
Project Type	Healthcare Analytics / Business Intelligence
Domain	Healthcare
Dataset Size	7,000 patient records
Analysis Period	January 2025 – June 2026
Primary Tool	Microsoft Excel
⭐ Portfolio Project

Built as a practical demonstration of Data Analytics, Business Intelligence, and Interactive Dashboard Development using Microsoft Excel.
