# SaaS User Analytics Project

## 📊 Overview

This project analyzes user engagement, retention, and revenue for a simulated SaaS product.  
It demonstrates an end-to-end data workflow using SQL, Python, and Power BI.

The goal is to identify key patterns in user behavior and highlight opportunities to improve retention and revenue.

---

## 🔍 Key Findings

- User growth is strong but begins to stabilize over time, suggesting a shift from acquisition to retention challenges.  
- Churn is relatively high (~29%), indicating that many users do not remain engaged long-term.  
- Most users exhibit low activity, with engagement concentrated among a small group of highly active users.  
- Revenue is driven by a small number of high-value customers, highlighting an opportunity to increase conversion to higher-tier plans.  

---

## 🧰 Tools Used

- **SQL (SQLite)** – data extraction and aggregation  
- **Python (pandas, matplotlib, seaborn)** – data analysis and visualization  
- **Power BI** – dashboard visualizations (screenshots included)  

---

## 📁 Project Contents

All project files are located in this folder:

- Jupyter notebooks (`.ipynb`) with SQL queries, Python analysis, and markdown explanations of insights  
- PDF versions of the notebooks for users who do not have Python installed  
- CSV files containing the simulated datasets  
- Power BI dashboard file (`.pbix`) and screenshots illustrating the key metrics  

---

## ▶️ How to View This Project

1. **Start with the PDF notebooks**  
   → These provide a complete, readable walkthrough of the analysis without requiring Python  

2. **Review the dashboard screenshots**  
   → See visual representations of key metrics, with brief descriptions for each page  

3. *(Optional)* Open the Jupyter notebooks (`.ipynb`)  
   → See the full code, SQL queries, and step-by-step analysis  

---

## 📊 Dashboard Page Descriptions

### 1. Executive Summary
<p align="center">
  <img src="screenshots/executive_summary.png" alt="Executive Summary" width="600"/>
</p>
*High-level overview of user engagement and revenue trends*  
**Key Insights:**  
- DAU and MAU show steady growth over the period analyzed  
- Churn remains low, indicating healthy user retention  
- Revenue trends reflect higher contributions from premium plans  

---

### 2. Engagement Analysis
<p align="center">
  <img src="screenshots/engagement_analysis.png" alt="Engagement Analysis" width="600"/>
</p>
*Detailed view of user behavior and activity patterns*  
**Key Insights:**  
- Most users are low-activity, but a small group is highly engaged  
- Histograms of events per user and active days per user reveal a long-tail distribution  
- Highlights opportunities for retention strategies targeting high-value users  

---

### 3. Revenue & Segmentation
<p align="center">
  <img src="screenshots/revenue_segmentation.png" alt="Revenue & Segmentation" width="600"/>
</p>
*Revenue distribution across subscription plans*  
**Key Insights:**  
- Revenue is concentrated in premium plans  
- Most users are on basic plans, suggesting potential upsell opportunities  
- Bar charts show both the number of users and monthly revenue by plan type  

---

## 💡 Key Metrics Analyzed

- Daily Active Users (DAU)  
- Monthly Active Users (MAU)  
- Churn Rate  
- Events per User  
- Active Days per User  
- Revenue by Plan  

---

## ⚠️ Notes

- All data in this project is **synthetic** and generated for demonstration purposes  
- Some patterns (e.g., feature usage distribution) reflect the data generation process rather than real-world behavior  

---

## 📬 Contact

stacey.mike@gmail.com  

Feel free to reach out or connect if you have feedback or opportunities!