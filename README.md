# 🏥 Hospital Performance & Patient Insights Dashboard

### Healthcare Analytics | Business Intelligence | Microsoft Excel

An interactive healthcare analytics dashboard developed in **Microsoft Excel** to transform **7,000 patient records** into actionable insights across hospital operations, financial performance, departmental workload, admission patterns, treatment costs, length of stay, and patient outcomes.

The project focuses on answering **business-driven questions rather than simply presenting descriptive statistics**, enabling hospital stakeholders to explore performance across departments, admission types, and time periods.

---

## 📊 Dashboard Preview

![Hospital Performance & Patient Insights Dashboard](Dashboard_preview.png)

---

## 🎯 Project Overview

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

This helps identify changes in hospital demand and potential periods requiring closer capacity planning.

### 2. Department Workload
**Which departments handle the highest number of patients?**

This provides visibility into departmental workload and helps identify high-demand areas.

### 3. Financial Impact
**Which departments contribute most to total treatment costs?**

This helps management understand where healthcare expenditure is concentrated.

### 4. Admission Patterns
**What proportion of patients are admitted through OPD, Emergency, and Planned admissions?**

This provides insight into the composition of hospital workload.

### 5. Patient Outcomes
**Which departments have comparatively higher 30-day readmission rates?**

This helps identify departments that may require further investigation into patient outcomes and post-discharge processes.

### 6. Cost Intensity
**Which departments have higher average treatment costs per patient?**

This separates the effect of patient volume from per-patient treatment cost and provides a deeper view of financial impact.

---

# 📌 Key Performance Indicators

The dashboard tracks five primary KPIs:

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

This visualization provides a time-based view of patient volume across the analysis period from **January 2025 to June 2026**.

**Business Impact:**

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

**Business Impact:**

High-volume departments can be prioritized for further analysis of:

- Staffing requirements
- Capacity utilization
- Patient flow
- Resource allocation

Patient volume alone is not treated as evidence of under-capacity; it is used as a signal for deeper operational analysis.

---

## 3. Treatment Cost by Department

**Business Question:**  
Which departments have the greatest total financial impact?

### Key Finding

**Cardiology recorded the highest total treatment cost at approximately ₹5.89 Cr**, followed by Orthopedics at approximately ₹5.23 Cr.

An important observation is that Cardiology handled fewer patients than General Medicine but generated substantially higher total treatment costs.

**Business Impact:**

This highlights departments that may warrant deeper financial analysis, including:

- Treatment intensity
- Case mix
- High-cost procedures
- Resource utilization
- Cost structure

The dashboard does not assume that higher cost means inefficiency; rather, it identifies areas for further investigation.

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

**Business Impact:**

The significant emergency share indicates that emergency services represent an important component of hospital workload and may require further capacity and operational analysis.

---

## 5. 30-Day Readmission Rate by Department

**Business Question:**  
Which departments have comparatively higher readmission rates?

### Key Finding

**Pediatrics recorded the highest readmission rate at 8.43%**, compared with the overall hospital rate of **6.91%**.

Other departments above the overall rate include:

- Pediatrics — **8.43%**
- Neurology — **7.74%**
- Orthopedics — **7.18%**
- General Medicine — **7.07%**

**Business Impact:**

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

**General Medicine**
- 1,556 patients
- ₹26,451 average treatment cost

**Cardiology**
- 1,147 patients
- ₹51,366 average treatment cost

**Neurology**
- 762 patients
- ₹51,983 average treatment cost

### Business Impact

The analysis demonstrates that:

> **High patient volume does not necessarily translate into high treatment cost per patient.**

This distinction helps management identify departments with:

- High operational workload
- High per-patient financial impact
- High volume but relatively lower average cost
- Lower volume but higher treatment intensity

This provides a more meaningful perspective than analyzing total treatment cost alone.

---

# 🎛️ Interactive Dashboard Features

The dashboard was designed to allow users to move from high-level performance monitoring to focused segment analysis.

### Department Slicer

Users can filter the dashboard by department, such as:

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

Users can select specific months or periods and dynamically analyze the corresponding hospital performance.

### Dynamic KPI Cards

The KPI cards update based on selected dashboard filters, allowing users to analyze specific segments rather than relying only on overall hospital metrics.

---

# 🧹 Data Quality & Validation

Before performing the analysis, the dataset was reviewed for key data-quality issues.

The validation process included checks for:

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

The dataset contained:

**7,000 patient records**

Key validation checks were performed before building the analytical layer to improve confidence in the dashboard outputs.

---

# 🔄 Analytical Workflow

The project followed a structured analytics workflow:

text
Raw Healthcare Data
        ↓
Data Import
        ↓
Data Quality & Validation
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
Decision-Support Dashboard
