# India's Digital Payments Boom: A Data Analysis of RBI Transaction Trends (2020–2025)

A data analytics project on how India's digital payment ecosystem has grown, comparing UPI and other payment systems by transaction volume, value and average transaction size.

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Table of Contents
1. [Problem Statement](#problem-statement)
2. [Dataset](#dataset)
3. [Tools](#tools)
4. [Project Workflow](#project-workflow)
5. [Data Cleaning](#data-cleaning)
6. [Key Insights](#key-insights)
7. [Visualizations](#visualizations)
8. [Conclusion and Recommendations](#conclusion-and-recommendations)
9. [Repository Structure](#repository-structure)
10. [How to Run](#how-to-run)
11. [Limitations](#limitations)
12. [Author](#author)

## Problem Statement
How has India's digital payment ecosystem evolved between 2020 and 2025, and how do UPI and other payment modes compare in volume, value and growth?

## Dataset
- **Source:** Reserve Bank of India (RBI), Daily Digital Payments data
- **Files:** `rbi_daily_digital_payments.csv` (original, unmodified) and `RBI_Daily_Digital_Payments_codebook.xlsx` (column descriptions)
- **Size:** 1,768 daily records and 50 columns
- **Period:** 1 June 2020 to 31 January 2025
- **Units:** volumes in lakhs, values in INR crores. Each payment system has a `_vol` and a `_val` column.

Payment systems covered: UPI, RTGS, NEFT, IMPS, NACH, AePS, FASTag, BBPS, cheque clearing, credit/debit/prepaid cards, ATM withdrawals, and securities, forex and derivatives clearing.

## Tools
Python (pandas, NumPy, matplotlib, seaborn, SciPy) in a Jupyter notebook, run in VS Code.

## Project Workflow
1. Data loading and overview
2. Data cleaning and derived columns
3. Exploratory data analysis with 13 visualizations
4. Insights, conclusion and recommendations

## Data Cleaning
- Found and removed **62 hidden duplicate rows**. They were identical except for the `id` column, so a normal duplicate check missed them. This left 1,706 rows, one per day.
- Converted `date` to datetime and sorted the data by date.
- Dropped 6 combined card columns that were reported only for Nov 2020 – Sep 2021 and are replaced by separate POS and e-commerce columns.
- Filled blanks with **0** where a payment system was closed (weekends and holidays), and left blanks as missing where a series had not started being reported yet.
- Added `year`, `month`, `quarter`, `weekday`, `is_weekend` and `upi_avg_ticket` (average UPI payment in rupees).

## Key Insights
1. **UPI growth is huge but slowing.** UPI volume rose 4.4× from 2021 to 2024 (about 39 to 172 billion transactions). Yearly growth slowed from 91% to 59% to 46%.
2. **Volume and value tell different stories.** In 2024, UPI was 85.5% of transactions but only 8.8% of value. RTGS was 0.1% of transactions but 69% of value.
3. **UPI payments are getting smaller.** The average UPI ticket fell about 22%, from ₹1,848 (2021) to ₹1,433 (2024).
4. **UPI never takes a day off.** UPI volume is steady across the week, while NEFT and RTGS fall sharply on weekends.
5. **Cash and debit cards are losing ground.** ATM transactions fell about 5% while UPI grew 4.4×. Credit card value grew 69–98%, while debit card value fell 28–36%.
6. **Everyday services are growing fast.** Bill payments (BBPS) grew 3.9× and FASTag 1.8×, while IMPS has levelled off.
7. **Festive season is the busiest.** December is the highest month every year, and the busiest day was 31 October 2024, around Diwali.

## Visualizations
The notebook contains 13 charts built with matplotlib and seaborn:

| Chart | What it shows |
|---|---|
| Histograms and boxplot | Distribution of daily UPI volume and ticket size |
| Monthly line charts | UPI volume and value by month |
| Annual bar charts | UPI volume and value per year (2021–2024) |
| Pie charts | Share of volume vs share of value by payment system (2024) |
| Line chart | Growth of NEFT, IMPS, NACH, FASTag and BBPS |
| Heatmap | Average daily UPI volume by year and month |
| Weekday bar charts | UPI, NEFT and RTGS volume by day of the week |
| Bar chart (log scale) | Average amount per transaction by payment system |
| Line chart | Average UPI ticket size by year |
| Correlation heatmap | How payment volumes move together |
| Scatter plot | UPI volume vs value |
| Line chart | Credit vs debit card payments |
| Line chart | UPI vs ATM transactions (2021 = 100) |

## Conclusion and Recommendations
UPI now handles most transactions by count, as the system of small, frequent payments (average about ₹1,400), while large-value payments still go through RTGS and NEFT. Cash withdrawals and debit cards are losing ground, while credit cards, bill payments and toll payments are expanding.

- **Banks and fintechs:** with smaller average payments, revenue depends on scale and extra services.
- **Infrastructure teams:** plan capacity for festive peaks.
- **Card issuers:** credit cards at e-commerce are growing fastest.
- **Next steps:** forecast UPI volume and update the analysis with newer RBI data.

## Repository Structure
```
├── data/
│   ├── rbi_daily_digital_payments.csv
│   └── RBI_Daily_Digital_Payments_codebook.xlsx
├── notebooks/
│   └── digital_payments_analysis.ipynb
├── README.md
└── requirements.txt
```

## How to Run
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook notebooks/digital_payments_analysis.ipynb
```
The notebook loads `rbi_daily_digital_payments.csv` from its own folder, so either copy the CSV next to the notebook or change the path in the first code cell, for example to `../data/rbi_daily_digital_payments.csv`.

## Limitations
- The data is national-level and daily, not customer-level, so it cannot explain individual behaviour.
- 2020 (June–December) and 2025 (January) are partial years, so yearly comparisons use 2021–2024.
- Some payment series start late, so some comparisons cover only part of the period.
- Findings show association, not cause.

## Author
**Sherin Kunjumon**
Junior Data Analyst | Power BI · Excel · MySQL · Python
[LinkedIn](https://www.linkedin.com/in/sherin-kunjumon-334b31277/) · [GitHub](https://github.com/sherink7072-blip)
