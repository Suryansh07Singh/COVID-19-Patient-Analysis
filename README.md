# COVID-19-Patient-Analysis-PowerBI

## Project Overview

The **COVID-19 Patient Analysis Dashboard** is an interactive Power BI project designed to analyze patient-level COVID-19 data and uncover meaningful insights related to demographics, clinical care, comorbidities, hospitalization, and mortality trends.

This dashboard enables users to explore the impact of various health conditions, patient characteristics, and treatment factors on COVID-19 outcomes through intuitive visualizations and interactive filtering.

The project demonstrates practical skills in **Data Cleaning, Data Transformation, Data Visualization, Dashboard Design, Business Intelligence, and Data Analytics** using Microsoft Power BI.

---

## Objectives

The primary objectives of this project are:

* Analyze COVID-19 patient records.
* Understand patient demographics and characteristics.
* Identify factors associated with severe illness and mortality.
* Examine hospitalization and intensive care trends.
* Evaluate the influence of underlying medical conditions.
* Provide interactive visual insights for data-driven decision making.

---

## Tools & Technologies Used

### Power BI

Used for dashboard development and interactive visualization.

### Power Query

Used for:

* Data cleaning
* Data transformation
* Data preparation
* Handling missing values

### DAX (Data Analysis Expressions)

Used for:

* Calculated measures
* KPI creation
* Aggregations
* Dynamic calculations

### Dataset

COVID-19 patient-level dataset containing information regarding:

* Age
* Gender
* Patient Type
* ICU Admission
* Intubation Status
* Medical Conditions
* Date of Death
* COVID Classification
* Medical Units

---

## Dataset Features

The dataset contains several important healthcare-related attributes:

| Feature              | Description                              |
| -------------------- | ---------------------------------------- |
| AGE                  | Age of patient                           |
| SEX                  | Gender of patient                        |
| PATIENT_TYPE         | Hospitalized or non-hospitalized patient |
| DATE_DIED            | Date of death information                |
| ICU                  | ICU admission status                     |
| INTUBED              | Intubation status                        |
| PREGNANT             | Pregnancy information                    |
| ASTHMA               | Asthma condition                         |
| MEDICAL_UNIT         | Healthcare facility unit                 |
| CLASIFFICATION_FINAL | COVID-19 test classification             |

---

# Dashboard Structure

The dashboard is divided into five major analytical sections:

## 1. Overview Dashboard

Purpose:

* Provide a high-level summary of COVID-19 patient data.

Key Insights:

* Total patient count
* Mortality overview
* Hospitalization statistics
* COVID classification summary
* Overall patient distribution

Business Value:
Provides a quick understanding of the dataset and overall pandemic impact.

---

## 2. Administrative Analysis

Purpose:
Analyze healthcare administration and medical unit performance.

Key Metrics:

* Medical Unit distribution
* Patient allocation across units
* Facility-level patient statistics
* Administrative trends

Insights Generated:

* Most utilized medical units
* Distribution of patients among healthcare facilities
* Resource management observations

---

## 3. Clinical Care Analysis

Purpose:
Study patient treatment and critical care indicators.

Key Factors:

* ICU admissions
* Intubation status
* Hospitalized patients
* Clinical outcomes

Insights Generated:

* Percentage of critical patients
* ICU utilization trends
* Relationship between intensive care and mortality

Business Value:
Supports healthcare planning and critical care resource allocation.

---

## 4. Comorbidities Analysis

Purpose:
Analyze the impact of pre-existing medical conditions on COVID-19 severity.

Conditions Included:

* Asthma
* Other health conditions available in the dataset

Insights Generated:

* Patients with underlying conditions
* Relationship between comorbidities and outcomes
* Risk factor identification

Business Value:
Helps identify vulnerable populations and high-risk patient groups.

---

## 5. Demographics Analysis

Purpose:
Understand patient population characteristics.

Key Dimensions:

* Age
* Gender
* Patient categories

Insights Generated:

* Age group distribution
* Gender-wise analysis
* Mortality trends by age
* Demographic patterns

Business Value:
Provides valuable information for public health planning and targeted interventions.

---

# Data Preparation Process

The following preprocessing steps were performed before visualization:

### Data Cleaning

* Removed unnecessary records
* Handled missing values
* Standardized categorical values
* Corrected inconsistent entries

### Data Transformation

* Data type conversions
* Feature formatting
* Aggregation preparation

### Data Modeling

* Created relationships
* Developed calculated columns
* Designed DAX measures

---

# Key Performance Indicators (KPIs)

The dashboard focuses on monitoring:

* Total Patients
* Total Deaths
* Survival Rate
* Hospitalized Patients
* ICU Admissions
* Intubated Patients
* Gender Distribution
* Age Distribution
* Comorbidity Statistics
* COVID Classification Metrics

---

# Major Insights

### Patient Demographics

* Age plays a significant role in COVID-19 severity.
* Patient distribution varies across age groups and gender.

### Clinical Outcomes

* ICU and intubation requirements are associated with critical patient conditions.
* Mortality rates increase among severe cases.

### Healthcare Utilization

* Medical units experience varying patient loads.
* Administrative analysis helps identify heavily utilized facilities.

### Comorbidity Impact

* Patients with underlying medical conditions are more vulnerable to severe outcomes.
* Health conditions influence hospitalization and treatment requirements.

---

# Skills Demonstrated

This project highlights expertise in:

* Power BI Dashboard Development
* Business Intelligence
* Data Analytics
* Data Visualization
* Power Query
* DAX
* Data Cleaning
* Exploratory Data Analysis (EDA)
* Healthcare Data Analysis
* Reporting and Dashboard Design

---

# Future Improvements

Potential enhancements include:

* Real-time data integration
* Predictive analytics using Machine Learning
* Geographic COVID-19 mapping
* Advanced DAX measures
* Automated report refresh
* Patient risk prediction models

---

# Repository Structure

```text
COVID-19-Patient-Analysis/
│
├── COVID-19-Patient-Analysis.pbix
├── Covid Data.csv
├── README.md
```

---

# Conclusion

This project demonstrates how Power BI can be used to transform raw healthcare data into meaningful insights through interactive dashboards. By analyzing patient demographics, clinical care indicators, administrative factors, and comorbidities, the dashboard provides a comprehensive view of COVID-19 patient outcomes and supports data-driven healthcare decision-making.

---

## Author

**Suryansh Vikram Singh**

Data Analytics | Power BI | Machine Learning | Data Science Enthusiast
