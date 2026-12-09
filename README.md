# PLP DA Assignment 4: Student EDA and Duka Board Report

Two engagements, one repository. Engagement 1 explores student performance for a county education office. Engagement 2 turns Duka Electronics sales into a one-page board report and a live dashboard.

## Summary of the two engagements

**Engagement 1: County education office.** The County Director of Education needs evidence on which learners are most at risk and what is associated with better results. `student_eda.ipynb` applies five EDA steps (Structure, Univariate, Bivariate, Multivariate, Hypotheses) to 1,200 students and ends with Findings, Recommendations and Limitations.

**Engagement 2: Duka Electronics board.** The board meets to review H1 2026 and needs a single page it can read on a phone. `board_report.ipynb` writes the storyboard first, then builds every chart in code, with a before-and-after chart makeover. The result is `reports/duka_board_report.png`. The notebook also reconciles its numbers with the Week 3 branch summary workbook (`data/duka_branch_summary.xlsx`) and reuses the workbook's region mapping as a label on the branch chart. That mapping is an analyst assumption, not part of the source data, and the report says so. A Looker Studio dashboard is linked in `dashboard.md`.

## How to run

```bash
pip install -r requirements.txt
python generate_data.py          # creates student_performance.csv (seed 55) and duka_sales.csv (seed 2026)
jupyter lab                      # then restart the kernel and run each notebook top to bottom
```

Run the notebooks in this order: `student_eda.ipynb`, `board_report.ipynb`. Each notebook runs `generate_data.py` itself if its CSV is missing. `labs_4_1_to_4_3.ipynb` holds the practice labs on the same student data.

## Repository contents

| Path | What it holds |
|---|---|
| `generate_data.py` | Student generator (seed 55) and Duka generator (seed 2026), both unchanged |
| `student_eda.ipynb` | Engagement 1 EDA, with outputs |
| `board_report.ipynb` | Engagement 2 storyboard, charts, makeover and dashboard export |
| `labs_4_1_to_4_3.ipynb` | Practice labs 4.1 to 4.3 |
| `data/duka_branch_summary.xlsx` | Week 3 branch summary workbook (branch totals, branch by channel pivot, region mapping), reconciled against the notebook |
| `figures/` | EDA charts, `before.png`, `after.png`, and the four-panel overview |
| `reports/duka_board_report.png` | The one-page board report |
| `dashboard.md` | Looker Studio link and screenshots |
| `duka_dashboard_data.csv` | Data for the dashboard (produced by `board_report.ipynb`) |
| `requirements.txt` | Libraries used |

## Five key EDA insights (Engagement 1)

All five are associations in observational data, not proven causes.

1. **About 1 in 12 learners is At Risk.** 99 of 1,200 students (8.3%) average below 60. Another 56% are Meeting and 36% are Exceeding.
2. **Study hours are the strongest factor.** The correlation with average score is r = 0.70, and the trend line gives about +2.1 points per extra weekly hour (R² = 0.50). In the lowest study-hour quartile 21% of learners are At Risk, against 0.3% in the highest.
3. **Attendance matters, but less.** The correlation is r = 0.36. Learners below 70% attendance score about 7 points lower in private schools and about 9 points lower in public schools than those above 85%.
4. **Public-school learners carry most of the risk.** 94 of the 99 At Risk learners attend public schools (10.9% of public-school learners against 1.5% of private). Private schools score about 5.5 points higher, and the gap persists in every attendance band and study-hour quartile.
5. **Gender and county are weak signals.** Girls and boys differ by about 0.2 points. County averages span about 2 points, and Nairobi has the highest At Risk share (9.2%), but several counties are close behind and the samples are small.

**Recommendations.** Target public-school learners with low study time and low attendance rather than whole counties or genders, and pilot the programme with a comparison group before scaling the budget. **Limitations.** Cross-sectional synthetic data, so no causal claims. R² is 0.50, so the trend line is not safe for predicting individuals. County samples are small. Full detail is in `student_eda.ipynb`.

## Final one-page board report (Engagement 2)

![Duka Electronics H1 2026 board report](https://datastudio.google.com/reporting/ffb6621f-7e9b-4ff8-ab9e-16aeaec35fbd)

## Board Summary (150 words)

Duka Electronics sold KES 71.8 million of goods across 1,000 orders between January and June 2026. Laptops and tablets drive the business: together they bring in 85% of revenue, while chargers and headphones add under 3%. Nairobi is our largest branch, with 36% of revenue. The warning sign is the trend. Monthly revenue peaked at KES 13.5 million in April and slipped to KES 10.9 million in June, a fall of 19%. Laptops explain most of this, with sales down 30% from April to June. Our sales records show what changed but not why, so the cause is unknown. For the second half we recommend three actions. First, protect laptop and tablet sales with stock, promotions and sales attention. Second, find out why laptop sales fell before setting targets. Third, treat chargers and headphones as add-ons, not growth drivers. This covers only six months, so read the trend with care.

## Dashboard

See [dashboard.md](dashboard.md) for the public Looker Studio link and screenshots.
