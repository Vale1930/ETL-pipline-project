
# 🏥 Introduction

This repository presents a complete **data engineering and analytics workflow** focused on understanding hospital readmissions.
The project loads raw patient encounter data into Snowflake, transforms it with dbt into a structured analytical model, automates updates through Airflow, and delivers insights via Power BI dashboards to uncover factors influencing readmission rates.

---

## 🧾 Justifications

Relevance

This dataset is socially, economically, and clinically significant because hospital readmissions place substantial pressure on healthcare systems. They increase operational costs, reduce the efficiency of medical services, and often indicate gaps in treatment continuity or follow-up care. Understanding the underlying patterns within readmission data enables institutions to improve decision-making, optimize resource allocation, and enhance patient care strategies.

Problem

The primary issue that can be addressed by analyzing this dataset is the lack of visibility into the factors driving frequent readmissions. Without structured analysis, hospitals struggle to pinpoint risk patterns related to diagnoses, demographics, treatment quality, or discharge procedures. By transforming and examining the data, it becomes possible to identify the root causes of unnecessary readmissions and propose actions that reduce preventable returns.

Beneficiaries

The insights derived from this analysis benefit a wide range of stakeholders, including hospitals, medical staff, administrators, and public health agencies who rely on accurate data to guide operational improvements. Patients and communities also benefit directly through more effective interventions, better monitoring of high-risk groups, and improved continuity of care, ultimately contributing to healthier outcomes and reduced system strain.

---

## 🔎 Executive Summary

Hospital readmissions remain a major concern for health institutions due to the financial strain they cause and their impact on patient well-being.
This project implements a **modern data architecture** that imports hospital visit data into Snowflake, cleans and restructures it using dbt, schedules updates with Airflow, and exposes key indicators through a **Power BI dashboard** for executive decision-making.

Additionally, the pipeline supports predictive modeling to estimate the likelihood of a patient returning within 30 days.
By integrating **data engineering, analytics, and machine learning**, this project demonstrates how a unified data ecosystem can generate both operational improvements and strategic insights.

---

## 🎯 Goals

* Automate ingestion processes → Snowflake
* Convert data into a structured analytical model → dbt
* Schedule automated daily updates → Airflow
* Build KPI dashboards → Power BI
* Publish documentation and visuals → GitHub

---

## ⚙️ Tech Stack

* **Data Warehouse:** Snowflake (RAW → STAGING → ANALYTICS)
* **Transformations:** dbt-core (Snowflake adapter)
* **Automation:** Apache Airflow (Astronomer)
* **Business Intelligence:** Power BI
* **Scripting & Integration:** Python with the Snowflake Connector
* **Version Control & Documentation:** GitHub

---

## 📈 Dashboard Preview

### Power BI Overview

![Dashboard](dashboards/powerbi_dashboard.PNG)

Key performance indicators include:

* **30-Day Readmission Rate:** ~11%
* **Average Length of Stay:** 4.4 days
* **Total Encounters:** ~102K
* **Unique Patients:** ~72K

Dashboard breakdowns show:

* Readmissions by **age group**, where 20–30 has the highest rate and 0–10 the lowest
* Comparison across **gender and race**
* Encounter volume by **admission type** (Emergency, Elective, Urgent, and others)

---

## 📊 Predictive Modeling Summary

Beyond analytics, the project includes machine learning models trained on the engineered dataset.

Highlights:

* Initial models (Logistic Regression, Random Forest) performed modestly with AUC ~0.55
* Enriched features improved Logistic Regression to AUC ~0.67
* **Top-performing model:** XGBoost, with feature reduction, class weighting, and hyperparameter tuning
* Achieved **ROC-AUC ~0.687**, with a focus on recall for healthcare relevance
* Explainability tools (SHAP, EBM) identified drivers such as age, discharge status, diagnoses, and medication counts

---

## 🚀 Results

* **Data ingestion:** Processed ~102K encounters into Snowflake
* **Modeling:** Developed a star schema (`fact_visits`, `dim_patients`, `dim_diagnosis`, `dim_admission`)
* **dbt:** Produced 10+ models with documentation and 40+ tests
* **Orchestration:** Automated daily updates through Airflow
* **Machine Learning:** XGBoost achieved the strongest balance of interpretability and accuracy
* **Dashboards:** Delivered executive-level visuals highlighting:

  * Readmission patterns by demographic and clinical factors
  * LOS differences between readmitted vs non-readmitted patients
  * Encounter trends over time
  * Diagnoses most associated with repeated admissions

---



