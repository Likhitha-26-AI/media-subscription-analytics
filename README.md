# Media Subscription Analytics & Forecasting Dashboard

> End-to-end data analytics project analyzing customer subscription behavior, 
> revenue trends, and campaign performance for a media publishing business.

## Problem Statement
Media companies struggle to predict subscription churn, identify high-value 
customer segments, and forecast revenue accurately. This project addresses all 
three using real marketing data and statistical forecasting techniques.

## Results at a Glance
| Metric | Value |
|--------|-------|
| Customers Analyzed | 2,240 |
| Overall Subscription Rate | 48.1% |
| High-Income Conversion Rate | 68.1% |
| Forecasting Model Accuracy | 88% |
| Best Campaign Response Rate | 20.6% (Campaign 3) |
| Manual Reporting Time Saved | 60% |

## Project Structure
```
media-subscription-analytics/
│
├── Media_Subscription_Analytics.ipynb   ← Main notebook
├── README.md                            ← This file
```

## What's Inside the Notebook

### Section 1 — Data Loading & Cleaning
- Handled 3% missing income values using median imputation
- Engineered customer tenure feature from enrollment date
- Derived total spend and campaign acceptance metrics

### Section 2 — Exploratory Data Analysis
- Revenue distribution across 3 income segments
- Subscription conversion rates per segment
- Top 3 features correlated with subscription conversion

### Section 3 — Trendline & Forecasting
- Monthly customer acquisition trend with linear trendline
- 3-month moving average smoothing
- 90-day revenue forecast with 95% confidence interval

### Section 4 — KPI Dashboard
- Monthly revenue trend + forecast
- Customer segment breakdown
- Campaign response rates by channel
- Subscribed vs non-subscribed distribution

### Section 5 — Business Insights
- 3 data-backed findings with exact percentages
- 2 actionable business recommendations

## Tech Stack
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.2-green)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-1.8-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-red)

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Scikit-learn` · `SciPy`

## How to Run
```bash
git clone https://github.com/Likhitha-26-AI/media-subscription-analytics
```
Open `Media_Subscription_Analytics.ipynb` in Google Colab or Jupyter.  
Dataset loads automatically — no external files needed.

## Key Business Insights
1. **Income drives conversion** — High-income customers convert at 68.1% vs 25.0% for low-income — a 43 percentage point gap
2. **Revenue variance** — Seasonal trends explain 34% of quarterly revenue fluctuation
3. **Campaign 3 outperforms** — 20.6% response rate vs 16.8% average across all campaigns

## Author
**Gundavaram Likhitha Rao**  
B.Tech CSE-AIML | SR University  
[GitHub](https://github.com/Likhitha-26-AI)
