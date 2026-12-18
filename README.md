# us-mortgage-credit-risk-analysis
Mortgage credit risk analysis of 222,383 U.S. loans representing $66.8 billion in original loan balances, using Python, statistical analysis, and borrower risk segmentation.
# US Mortgage Credit Risk Analysis

## About the Project

I started this project to learn more about credit risk in the banking and mortgage industry while improving my Python and data analysis skills.

Using Freddie Mac's Single-Family Loan-Level Dataset, I am exploring how credit scores, debt-to-income ratios (DTI), and other loan characteristics relate to mortgage delinquency.

My goal is to understand how different borrower characteristics can help identify higher-risk loan segments.

## Dataset Overview

The project uses mortgage origination and performance data from the fourth quarter of 2022.

| Metric | Value |
|---|---:|
| Total loans | 222,383 |
| Total original loan balance | $66.8 billion |
| Average loan amount | $300,394.51 |
| Seriously delinquent loans | 8,264 |
| Serious delinquency rate | 3.72% |

**Data source:** [Freddie Mac Single-Family Loan-Level Dataset](https://www.freddiemac.com/research/datasets/sf-loanlevel-dataset)

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## What I Have Done So Far

- Cleaned and prepared the original datasets.
- Combined loan origination and performance data.
- Checked for missing values and duplicate loan IDs.
- Created a variable to identify serious delinquency.
- Grouped loans by credit score and debt-to-income ratio.
- Created visualizations and a risk matrix to compare different borrower segments.

For this analysis, serious delinquency refers to loans that reached 90 or more days of delinquency during the observed period.

## Key Findings

As expected, loans with lower credit scores generally showed higher delinquency rates. Higher DTI ratios were also associated with higher delinquency rates across most credit score groups.

One result I found particularly interesting was that borrowers with Very Good credit scores and a DTI between 43% and 50% had a delinquency rate of 2.68%, while borrowers with Good credit scores and a DTI between 0% and 20% had a similar rate of 2.61%.

This made me interested in exploring how different risk factors interact rather than looking at credit scores alone.
## Visualizations

### 1. Serious Delinquency by Credit Score

![Credit Score Risk](visualizations/credit_score_risk.png)

As expected, lower credit scores are associated with
higher serious delinquency rates. This provides a
starting point for exploring other risk factors.

### 2. Serious Delinquency by Debt-to-Income Ratio

![DTI Risk](visualizations/dti_risk.png)

The results show that borrowers with higher DTI ratios
generally have higher serious delinquency rates.

### 3. Combined Credit Risk Matrix

![Credit Risk Matrix](visualizations/credit_risk_matrix.png)

This heatmap combines credit score and DTI to compare
risk across different borrower groups.

One interesting observation is that a higher credit
score does not always translate into a lower observed
delinquency rate when debt burden is also considered.

### Notes

### 4. Loan-to-Value (LTV) Analysis

![LTV Risk](visualizations/ltv_risk.png)

I initially expected delinquency rates to increase
consistently with higher LTV ratios. However, the
60–70% LTV group showed a higher delinquency rate
(4.18%) than the 70–80% group (2.95%).

This unexpected result led me to investigate other
loan characteristics.

### 5. Investigating the Impact of Loan Purpose

![LTV Standardization](visualizations/ltv_standardization.png)

I found that cash-out refinancing represented 33.22%
of loans in the 60–70% LTV group, compared to only
13.23% in the 70–80% group.

To better understand this difference, I used direct
standardization to compare both groups using the
same distribution of loan purposes.

| Metric | Before Adjustment | After Adjustment |
|---|---:|---:|
| 60–70% LTV | 4.176% | 3.274% |
| 70–80% LTV | 2.948% | 3.169% |
| Delinquency Gap | 1.228 pp | 0.105 pp |

The observed delinquency gap decreased by **91.48%**
after adjusting for loan purpose.

This finding highlights the importance of considering
loan characteristics when comparing mortgage risk
across different LTV segments.

- Serious delinquency refers to loans that reached
  90 or more days of delinquency during the observed
  period.
- Segments with small sample sizes should be
  interpreted with caution.
- Source: Freddie Mac Single-Family Loan-Level
  Dataset, Q4 2022 origination cohort.
  
## Limitations

- The analysis currently covers only one quarterly loan cohort.
- Some borrower segments have very few observations.
- Some loans have missing credit score or DTI values.
- Loan performance observation periods may vary.
- The handling of special performance status codes still needs further review.
- Serious delinquency does not necessarily mean default or financial loss.
- The results show associations, not causation.

## Next Steps

- [x] Data cleaning and preparation
- [x] Credit score analysis
- [x] Debt-to-income analysis
- [x] Combined credit risk matrix
- [x] Loan-to-value (LTV) analysis
- [x] Loan purpose analysis
- [x] Direct standardization by loan purpose
- [ ] Financial risk concentration analysis
- [ ] Hidden risk among high-credit-score borrowers
- [ ] Combined analysis of Credit Score, DTI, and LTV
- [ ] Loan performance and delinquency trends over time
- [ ] Credit risk policy simulation
- [ ] Logistic regression and predictive modeling
- [ ] Interactive Tableau dashboard
- [ ] Final conclusions and business recommendations

## Project Status

This is an ongoing personal portfolio project. I will continue adding new analyses, visualizations, and findings as I develop my skills in data analytics and credit risk.

The original and processed loan-level datasets are not included in this repository.
