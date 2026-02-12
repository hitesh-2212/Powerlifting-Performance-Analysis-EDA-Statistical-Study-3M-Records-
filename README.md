# 🏋️ Powerlifting Performance Analysis  
### Exploratory & Statistical Study on 3M+ Competition Records

---

## 📌 Project Overview

This project analyzes a large-scale powerlifting dataset (3+ million records) sourced from OpenPowerlifting.  
The objective was to explore participation patterns, performance distributions, and validate key relationships using statistical testing.

This is a **descriptive + exploratory + inferential analytics project**.

---

## 📂 Dataset Information

- Source: OpenPowerlifting (Public Domain - CC0)
- Records: 3,043,013
- Columns: 41
- Events: SBD, Bench-only, Deadlift-only, etc.
- Global participation across multiple federations and countries

---

## 🎯 Objectives

- Understand demographic structure of lifters
- Analyze performance distributions
- Study relationship between bodyweight and strength
- Evaluate equipment impact on total performance
- Validate findings using statistical testing

---

## 🧹 Data Cleaning & Preparation

- Converted Date to datetime and extracted Year
- Removed invalid Age values (e.g., Age = 0)
- Excluded "Unknown" AgeClass for statistical testing
- Restricted performance analysis to SBD events
- Excluded extremely small categories where necessary (e.g., Mx)

---

## 📊 Exploratory Data Analysis (EDA)

### Participation Structure
- ~75% Male, ~25% Female participation
- SBD is the dominant event (~69%)
- Raw and Single-ply equipment dominate (~45% each)
- Open division is most common
- USA hosts majority of meets

### Demographic Insights
- Peak participation: Age 24–34
- Bodyweight distribution is right-skewed with realistic heavy tail
- Age distribution required minor corrections

### Performance Insights
- TotalKg distribution balanced (mean ≈ median)
- Lift distributions show moderate right skew
- Extreme values represent elite performance, not data errors

---

## 📈 Statistical Analysis

### 1️⃣ Sex vs TotalKg (Mann–Whitney U Test)

- Extremely large effect size (~0.85)
- Strong distribution separation
- Biological differences strongly influence total performance

---

### 2️⃣ Bodyweight vs TotalKg (Spearman Correlation)

- ρ ≈ 0.669 (Strong positive association)
- Heavier lifters tend to lift higher totals
- Bodyweight is a major structural performance driver

---

### 3️⃣ Equipment vs TotalKg (Kruskal / ANOVA Equivalent)

- Statistically significant
- Effect size small (~0.03)
- Equipment influences performance, but weakly relative to biological factors

---

### 4️⃣ Sex vs Equipment (Chi-Square Test)

- Statistically significant
- Cramér’s V ≈ 0.08 (Very small effect)
- Equipment participation differs slightly by sex

---

## 🧠 Integrated Findings

Ranking performance drivers by influence:

1. Sex (Strongest effect)
2. Bodyweight (Strong effect)
3. Equipment (Small effect)
4. Structural participation differences (Minimal effect)

Biological and size-related variables explain performance variation far more strongly than equipment differences.

---

## ⚖️ Limitations

- Large sample size inflates statistical significance
- TotalKg not normalized for bodyweight (relative strength not tested)
- Federation rule differences not controlled
- Cross-sectional analysis (no causal inference)

---

## 🛠 Tools & Libraries

- Python
- Pandas
- NumPy
- Seaborn / Matplotlib
- SciPy
- Statsmodels

---

## 📌 Project Type

This is a:
- Descriptive Analytics Project
- Exploratory Data Analysis (EDA)
- Inferential Statistical Study
- Sports Analytics Case Study

---

## 🚀 Key Takeaway

Powerlifting performance is primarily influenced by biological and bodyweight factors, while equipment differences contribute only marginally when evaluating raw total strength.

---

## 👤 Author

[Hitesh Sirswa]

