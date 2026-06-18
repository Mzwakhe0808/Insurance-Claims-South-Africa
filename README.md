# Insurance Claims Analysis — South African Dataset

**Author:** Mzwakhe Sefo  
**Date:** June 2026  
**Tools:** SQL (Databricks) | Power BI | Jupyter Notebook

---

## Project Overview

This project performs exploratory data analysis (EDA), data cleaning, and fraud risk assessment on a South African insurance claims dataset from DataForge Africa. The analysis covers 481 insurance claims across 2024–2025, identifying key fraud patterns, control failures, and financial performance metrics.

**Key Finding:** 12.9% fraud rate concentrated in KwaZulu-Natal, Funeral/Home policies, and 18–24 age group. Additionally, 25 approved claims exist on lapsed (inactive) policies, indicating a critical control gap in claims adjudication.

## Methodology

### Data Cleaning Process
1. Load raw CSV → 481 records, 15 columns
2. Identify nulls, duplicates, inconsistent casing
3. Remove 62 duplicate rows (Customer_ID based)
4. Normalise categorical fields using CASE statements
5. Parse 4 date formats using COALESCE
6. Strip currency symbols and cast to numeric
7. Filter outliers (age < 18 or > 120)
8. Final clean dataset: 481 records

## Key Findings

### 1. Lapsed Policy Control Failure
- **25 approved claims on lapsed (inactive) policies** totalling R589,186
- 2 of these are also fraud-flagged
- **Implication:** Claims adjudication system does not validate policy status before approval

### 2. Fraud Concentration
| Dimension | Risk |
|---|---|
| **Province** | KwaZulu-Natal: 22.2% fraud rate |
| **Product** | Funeral: 22%, Home: 21.2% |
| **Age Group** | 18–24: 18.9% fraud rate |

### 3. Financial Health
- Loss Ratio: **70.73%** (healthy — insurer profitable on claims)
- Total Premiums: R15.53M
- Total Claims: R10.98M
- Claim Approval Rate: 64.28%

### 4. Seasonal Pattern
- Claims peak in **March and October**
- Trough in June–July and December
- Suggests operational resource planning opportunity

### Data Validation
1. Confirm premium payment frequency (monthly, quarterly, annual) to refine Loss Ratio
2. Re-run Policy_Status normalisation UPDATE on production database
3. Investigate Cancelled + Approved claims for same control failure pattern

### Future Analysis
- Build a fraud risk score combining province, age, and policy type
- Add claims adjuster dimension to identify individual-level approval patterns
- Expand dataset with policy inception dates for improved MonthsActive precision
