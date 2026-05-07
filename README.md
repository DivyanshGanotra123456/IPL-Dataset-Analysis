# IPL Match Intelligence Project

## Overview
Analyzed IPL match data to extract insights on team performance, player impact, and match strategies using data analysis and machine learning.

---

## Data Preparation
- Cleaned team and venue names  
- Handled missing values  
- Created features: team1_win, decision_win, is_playoff  
- Combined team1 and team2 data to remove bias  

---

## Key Modules

### Team Clustering (K-Means)
- Used win %, toss dependency, and chasing performance  
- Identified strong, average, weak, and toss-dependent teams  

### Player of Match (KNN)
- Similarity-based approach  
- Recommends top performers based on past similar matches  

### Venue Recommendation
- Based on win % and match count  
- Suggests best-performing venues for teams  

### Performance Trends
- Year-wise win % analysis  
- Identified consistent, improving, and declining teams  

### Match Prediction (Logistic Regression)
- Predicts match outcome  
- ~70% accuracy  
- Key factors: team, venue, toss  

### Toss Strategy (Decision Tree)
- Recommends bat/field decision  
- Extracted simple, interpretable rules  

### Ensemble Models
- Random Forest (stable)  
- Gradient Boosting (higher accuracy)  
- Compared performance  

---

## Key Insights
- Team strength is the primary factor  
- Venue significantly impacts results  
- Toss has situational importance  
- Some teams are condition-dependent  

---

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  

---

## Conclusion
Focused on converting IPL data into practical and explainable insights for decision-making.
