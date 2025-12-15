# 🚢 Titanic Dataset — Exploratory Data Analysis

## 📑 Table of Contents
- [🎯 Objective](#-objective)
- [📘 Project Description](#-project-description)
- [📊 Dashboard](#-dashboard)
- [💡 Observations and Key Insights](#-observations-and-key-insights)
  - [1. Overall Survival Trends](#1-overall-survival-trends)
  - [2. Survival by Class and Gender](#2-survival-by-class-and-gender)
  - [3. Age and Survival](#3-age-and-survival)
  - [4. Fare and Survival](#4-fare-and-survival)
  - [5. Embarkation Point](#5-embarkation-point)
  - [6. Age Distribution by Class](#6-age-distribution-by-class)
  - [7. Correlation Analysis](#7-correlation-analysis)
- [✅ Key Insights Summary](#-key-insights-summary)
- [💬 Overall Conclusion](#-overall-conclusion)
- [ How to Use](#-how-to-use)
- [👨‍💻 Authors and Contact](#-authors-and-contact)

---

## 🎯 Objective
To explore the **Titanic dataset** and analyze the demographic, social, and economic factors that influenced passenger survival during the tragic shipwreck of 1912.

The focus is on understanding how **gender, class, age, fare, and embarkation point** affected the likelihood of survival.

---

## 📘 Project Description
The **Titanic dataset** provides details about passengers aboard the RMS Titanic, including:
- **Demographics:** Age, Sex, Class  
- **Economic factors:** Fare, Embarked port  
- **Outcome:** Survival status (1 = Survived, 0 = Did not survive)

The goal of this EDA is to visualize survival trends, identify the strongest predictors of survival, and uncover the human and social patterns within the data.

---

## 📊 Dashboard

| Plot | Description |
|------|--------------|
| ![titanic_survival_gender_by_class](images/titanic_survival_gender_by_class.png) | Overall survival and survival by gender and class |
| ![titanic__survival_class_and_fare](images/titanic__survival_class_and_fare.png) | Age distribution across passenger class and fare differences by survival |
| ![titanic_embarkation_port](images/titanic_embarkation_port.png) | Survival among embarkation ports |
| ![titanic_survival_age_dist](images/titanic_survival_age_dist.png) | Overall age distribution among passengers |
| ![titanic_corr_heatmap](images/titanic_corr_heatmap.png) | Correlation matrix of numeric features |

---

## 💡 Observations and Key Insights

### 1. Overall Survival Trends
- Out of 891 passengers, **~38% survived**.  
- **Females** had a much higher survival rate than males — confirming the *“women and children first”* policy.  
- **1st-class passengers** had the highest survival rate, followed by 2nd class; **3rd class suffered the most fatalities**.

📊 **Interpretation:**  
Socioeconomic status and gender were decisive survival factors.

---

### 2. Survival by Class and Gender
- The bar plot of survival by **sex and class** shows:
  - Nearly **all 1st-class women survived**.  
  - Very few **3rd-class men** survived.  
- Males in lower classes had minimal survival chances (<20%), while upper-class females exceeded 90%.

📊 **Interpretation:**  
Class and gender combined created strong survival disparity — higher-class women had the best odds.

---

### 3. Age and Survival
- **Children (≤15 years)** had better survival rates, especially in 2nd and 3rd class.  
- The **KDE plot** shows survivors were more concentrated in the **younger age range**.  
- Elderly passengers (>50) had much lower survival chances.

📊 **Interpretation:**  
Age influenced rescue priority — younger passengers were more likely to be saved.

---

### 4. Fare and Survival
- Survivors paid **significantly higher fares** on average.  
- **Higher fare → higher survival probability**, indicating wealth and cabin location (closer to lifeboats) mattered.  
- Fare correlates moderately with survival (r ≈ 0.26).

📊 **Interpretation:**  
Economic class (via fare) is a reliable indicator of survival likelihood.

---

### 5. Embarkation Point
- Passengers embarking from **Cherbourg (C)** had the **highest survival rates**, followed by Queenstown (Q) and Southampton (S).  
- Cherbourg passengers were predominantly **1st class**, explaining this pattern.

📊 **Interpretation:**  
Boarding port indirectly reflects passenger wealth and class distribution.

---

### 6. Age Distribution by Class
- **1st class:** Older, wealthier travelers.  
- **2nd class:** Mix of families and professionals.  
- **3rd class:** Younger passengers and emigrants.  
- The **boxplot** clearly shows age decreasing with class level.

📊 **Interpretation:**  
Class not only represented wealth but also age demographics — another hidden survival factor.

---

### 7. Correlation Analysis
- **Fare** is positively correlated with **survival**.  
- **Pclass** is negatively correlated (lower class number = higher chance) as lower class has young people.  
- **Age** and **survival** show weak negative correlation (nonlinear effect).  
- Other correlations are minimal — most survival effects are categorical (class, sex).

📊 **Interpretation:**  
Survival was driven primarily by categorical attributes — gender and class — rather than continuous numerical values.

---

## ✅ Key Insights Summary

| Aspect | Insight |
|--------|----------|
| **Overall Survival** | ~38% survived; strong gender and class effects |
| **Gender Impact** | Females had far higher survival rates |
| **Class Impact** | 1st class passengers had highest survival; 3rd class lowest |
| **Age** | Children had higher survival; elderly low |
| **Fare** | Higher fare associated with greater survival odds |
| **Embarkation** | Cherbourg passengers fared best due to class mix |
| **Correlation** | Fare (+) and class (–) strongest predictors |
| **Pattern** | Clear evidence of social and economic difference in rescue outcomes |

---

## 💬 Overall Conclusion
The Titanic disaster reflects both **social hierarchy and human decision-making** in life-and-death conditions.  
Survival probability depended heavily on **gender, class, and wealth**, rather than age or random chance.  
Women and 1st-class passengers had overwhelming advantages, emphasizing how privilege shaped outcomes even in crisis.

---
eda-titanic-python/
├── README.md
├── notebook/
│   └── EDA-titanic.ipynb
├── images/
│   ├── titanic__survival_class_and_fare.png
│   ├── titanic_embarkation_port.png
│   ├── titanic_survival_age_dist.png
│   ├── titanic_corr_heatmap.png
│   └── titanic_survival_gender_by_class.png
└── requirements.txt

---

## 🚀 How to Use
1. Clone this repository.  
2. Navigate to the `notebook/` folder.  
3. Open the `.ipynb` files using **Jupyter Notebook**.  
4. Explore the jupyter file for deeper analysis.  

---

## 👨‍💻 Author & Contact
**Author:** Mohd Walid Ansari  
**Email:** [walidmohd2532001@gmail.com](mailto:walidmohd2532001@gmail.com)  
**GitHub:** [mohdwalid253](https://github.com/mohdwalid253)   
**LinkedIn:** [Mohd Walid Ansari](https://www.linkedin.com/in/mohdwalidansari/)