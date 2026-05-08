# Actuarial Cost Analysis: Health Insurance Risk Factors

A comprehensive statistical investigation into the drivers of healthcare costs. This project utilizes a dataset of insurance policyholders to analyze how lifestyle choices (smoking), demographics (sex, region), and family status (children) impact medical charges.

## 📊 Project Overview
The goal of this analysis was to provide actionable insights for an insurance provider's pricing team. The project follows a rigorous statistical pipeline, including data cleaning, descriptive analytics, and formal hypothesis testing.

### Key Investigations:
1.  **The Smoking Premium:** Quantifying the massive cost disparity between smokers and non-smokers.
2.  **Regional Disparities:** Analyzing if geographic location significantly impacts healthcare utilization.
3.  **Parental Status & BMI:** Investigating if having children correlates with higher Body Mass Index (BMI).
4.  **Statistical Rigor:** Applying **Bonferroni Corrections** for multiple comparisons, **Levene's Test** for variance equality, and **Cohen's d** for effect size measurement.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Libraries:** * `Pandas` & `NumPy` (Data Manipulation)
    * `SciPy.stats` (Inferential Statistics)
    * `Matplotlib` & `Seaborn` (Data Visualization)
* **Environment:** Jupyter Notebook

## 📈 Key Findings
* **Smoker Premium:** Smokers incur significantly higher charges, with male smokers paying a higher "premium" ($24,954) compared to female smokers ($21,916).
* **Effect Size:** The impact of smoking on charges is "massive" (Cohen's d > 3.0), making it the primary driver of insurance risk.
* **Parental BMI:** No statistically significant difference was found in the BMI of parents vs. non-parents ($p = 0.5567$), suggesting family size is not a reliable proxy for weight-related risk.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/actuarial-cost-analysis.git](https://github.com/YOUR_USERNAME/actuarial-cost-analysis.git)
