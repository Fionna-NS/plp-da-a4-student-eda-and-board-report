# Assignment 4: Student Performance EDA and Duka Board Report

Two analyst engagements in one repository: finding the story in student data (exploratory data analysis) and telling it to a board (a one-page visual report and a live dashboard).

## The two engagements

**Engagement 1: County Education Office.** A County Director of Education needs evidence on which learners are most at risk of poor performance and what is associated with better results, to target a learner-support programme. I explored `student_performance.csv` (1,200 students, seed 55) using five EDA steps (Structure, Univariate, Bivariate, Multivariate, Hypotheses), created an `average_score` and a `performance_band` column, fitted a trend line of score against study hours, and wrote findings, recommendations and limitations.

**Engagement 2: Duka Electronics board.** The board wanted a single-page report on the first half of 2026 that they can read on their phones. I turned `duka_sales.csv` (1,000 orders, seed 2026) into a storyboard (audience, decision, Big Idea, SCR), a five-chart one-page report, a before-and-after chart makeover, and an interactive Looker Studio dashboard.

## How to run

```bash
pip install -r requirements.txt
python generate_data.py          # creates student_performance.csv and duka_sales.csv
```

Then open and run each notebook from top to bottom:
1. `student_eda.ipynb` (Engagement 1)
2. `board_report.ipynb` (Engagement 2; saves `figures/before.png`, `figures/after.png` and `reports/duka_board_report.png`)

## Repository contents

| Path | What it is |
|---|---|
| `generate_data.py` | Both dataset generators, unchanged (student performance, seed 55; Duka Electronics, seed 2026) |
| `student_eda.ipynb` | Student EDA, with Findings, Recommendations and Limitations |
| `board_report.ipynb` | Storyboard, charts, one-page layout and chart makeover |
| `figures/` | EDA charts, plus `before.png` and `after.png` from the makeover |
| `reports/duka_board_report.png` | The one-page board report |
| `dashboard.md` | Looker Studio link and screenshots |
| `requirements.txt` | Libraries used |

## Five key EDA insights (Engagement 1)

1. **Study time is the strongest factor.** Study hours correlate 0.70 with average score. The trend line is average_score = 61.3 + 2.12 x study_hours (R² = 0.495): each extra hour is associated with about 2.1 more points, and study hours alone explain about half of the variation.
2. **Attendance matters separately.** Attendance correlates 0.36 with average score and is almost unrelated to study hours (r = -0.03), so low attendance and low study time are distinct risks. 23.9% of learners with attendance below 70% are At Risk, against 2.6% of those above 85%.
3. **Private students score higher, and the gap persists.** Private students average 5.5 points more (95% CI 4.5 to 6.6), and the gap appears in every attendance band and study-hours quartile. 94 of the 99 At Risk learners (95%) are in Public schools. This is an association: the data cannot say why.
4. **At Risk learners are concentrated in the lowest study-time group.** 8.2% of learners (99) are At Risk overall, but 21.2% of the quarter who study least (under about 2.9 hours) are At Risk, and that group holds two-thirds of all At Risk learners. Only 1 of 299 learners in the top study quartile is At Risk.
5. **County and gender do not identify who is at risk.** County averages differ by about 2 points (71.0 to 73.1), and the At Risk share ranges from about 6.4% (Nakuru) to 9.2% (Nairobi), a difference of only a few students. Gender makes no detectable difference (0.18 points, 95% CI -0.85 to 1.21).

**Recommendations:** (1) target the programme at learners with low study time and low attendance, not at particular counties or genders; (2) prioritise Public schools within that targeting. All findings are associations, not proof of cause, so the programme should be piloted and its effect measured.

## Final one-page board report (Engagement 2)

![Duka board report](reports/duka_board_report.png)

**Dashboard:** see [dashboard.md](dashboard.md) for the live Looker Studio link and screenshots.

## Board Summary

Duka Electronics earned KES 71.8 million from 1,000 orders in the first half of 2026. Laptops and tablets bring in 85% of that money, and laptops alone bring in 58%. Cheap items such as headphones and chargers are over a third of our orders but less than 3% of our revenue. Nairobi is our biggest branch, with 36% of revenue, and 57% of sales happen in store. Monthly revenue climbed to KES 13.5 million in April, then fell 19% to KES 10.9 million in June. For the second half, we recommend keeping laptops and tablets well stocked and promoted, starting with Nairobi, and finding out why sales slipped after April before budgets are set.
