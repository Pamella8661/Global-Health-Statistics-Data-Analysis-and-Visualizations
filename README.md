# GLOBAL HEALTH STATISTICS DATA ANALYSIS AND VISUALIZATIONS USING PYTHON
**Global Health Statistics Data Analysis Report**   

---

## NOTE: VIEW THE ATTACHED PDFs FOR DETAILED REPORTS

---
## 📝 Abstract
This project utilizes Python to analyze global health statistics, focusing on mortality, recovery, and treatment outcomes across multiple countries. Results show that while demographic factors (age, gender) and treatment type strongly influence outcomes, healthcare access and treatment cost had no significant relationship with mortality. Findings emphasize the importance of preventive care, targeting high-risk groups, and focusing on treatment effectiveness over cost.  

---

## 📊 Dataset Overview
This dataset provides comprehensive global health statistics across multiple countries and years, covering diseases, treatments, and outcomes.  
It includes prevalence, incidence, mortality, recovery, healthcare access, treatment types, and socio-economic indicators.  

- **Source:** [Kaggle - Global Health Statistics](https://www.kaggle.com/datasets/malaiarasugraj/global-health-statistics)  
- **Structure:** Single table with multiple columns, including:
  - Country, Year, Disease, Category, Prevalence/Incidence/Mortality Rate  
  - Age, Gender, Population Affected  
  - Healthcare Access, Doctors per 1000, Hospital Beds per 1000  
  - Treatment Type, Treatment Cost, Vaccine Availability, Recovery Rate  
  - DALYs, Per Capita Income, Education Index, Urbanization Rate  

---

## 🎯 Objectives
- Clean and prepare health data using Python (pandas).  
- Define research questions and extract insights.  
- Apply exploratory data analysis (EDA), correlation, and hypothesis testing.  
- Provide actionable recommendations for improving global health outcomes.  

---

## ❓ Research Questions
1. What is the impact of categorical features (gender, age, treatment type, disease) on mortality and recovery?  
2. How does healthcare access affect mortality rates?  
3. What is the relationship between treatment cost and mortality?  
4. Which demographic and treatment patterns influence health outcomes the most?  

---

## 🛠️ Tools & Libraries
- **Python** (Jupyter Notebook)  
- **Libraries:** pandas, matplotlib, seaborn, scipy.stats  

---

## 🔍 Methodology
1. **Data Importation** – Loaded dataset into Jupyter using pandas.  
2. **Data Cleaning** – Handled missing values, ensured correct data types, and removed duplicates.  
3. **EDA (Exploratory Data Analysis):**  
   - Value counts, descriptive statistics.  
   - Bar charts, line charts, scatter plots.  
4. **Grouped Analysis** – Aggregated mortality & recovery rates by categorical features.  
5. **Trend Analysis** – Mortality and recovery changes over time.  
6. **Statistical Testing:**  
   - Welch’s t-test (healthcare access vs mortality).  
   - Pearson correlation (treatment cost vs mortality, healthcare access vs mortality).  

---

## 🔑 Key Findings
- **Gender & Age:**  
  - Males (5.05%) and individuals aged 36–60 had slightly higher mortality rates.  
  - Children (0–18) had the best recovery rates.  

- **Treatment Type:**  
  - Surgery had the highest mortality (severe cases) but also the highest recovery (effective interventions).  
  - Vaccination proved preventive, with the lowest mortality.  

- **Healthcare Access:**  
  - Statistical tests showed **no significant difference** in mortality based on access alone.  
  - Access does not guarantee survival without quality care and timely intervention.  

- **Treatment Cost:**  
  - No meaningful relationship between treatment cost and mortality.  
  - Expensive care ≠ better survival outcomes.  

- **Recovery Rates:**  
  - Generally high across categories (~74%).  
  - Younger age groups and vaccination-linked cases had slightly better recovery.  

---

## 💡 Recommendations
- **Target High-Risk Groups:**  
  Focus on males and middle-aged adults with awareness and early screening.  

- **Strengthen Preventive Care:**  
  Increase vaccination and early treatment access, proven to reduce mortality.  

- **Go Beyond Just Access:**  
  Improve **quality, affordability, and timeliness** of healthcare.  

- **Monitor Treatment Effectiveness, Not Cost:**  
  Evaluate medical interventions based on outcomes, not cost.  

---

## ⚡ Challenges Faced
1. **Visualizing Small Differences:**  
   Mortality/recovery rates were very close → solved by adjusting Y-axis scaling.  

2. **Large Dataset Rendering:**  
   Correlation heatmaps didn’t load due to dataset size → solved by optimizing code.  

3. **Power/Electricity Issues:**  
   Overcame by working in alternative locations to complete the project.  


---

## NOTE: VIEW THE ATTACHED PDFs FOR DETAILED REPORT
---

## 👩‍💻 Author
**Pamella Ishiwu**  
Data Analyst | Python | Global Health Data Insights  
