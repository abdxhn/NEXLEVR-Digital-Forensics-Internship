# Five insights from Matomo demo data

Abdullah Hussain · Digital Forensics · Beginner Task 02 · @nexlevr

[Read the illustrated report](Task-02_Data-Insights.pdf) · [Inspect the daily counts](Matomo-Daily.csv)

**Question** — Does the busiest day also have the highest share of visits reaching a goal?

Across 298,816 visits from 23 November to 13 December 2026, Sunday led in volume while Friday narrowly led in conversion rate.

| Finding | Evidence |
|---|---|
| Sunday traffic rose after Saturday on all three weekends | 15,428 vs 12,797 average visits |
| Friday led in conversion rate | 7.74% on Friday vs 7.67% on Sunday |
| Friday recorded the most actions per visit | 2.41 on Friday vs 2.26 on Monday |
| Monday recorded the highest bounce rate | 67.38% vs 66.00% on Friday |
| Weekly visits dipped and partly recovered | 100,250 → 98,913 → 99,653 |

## Check the numbers

The [Matomo public demo](https://demo.matomo.cloud/) provides the [original daily report](https://demo.matomo.cloud/index.php?module=API&method=VisitsSummary.get&idSite=1&period=day&date=2026-11-23,2026-12-13&format=JSON). The CSV preserves four aggregate counts for each of 21 dates. Group by weekday and sum each column before dividing.

- Goal conversion rate = nb_visits_converted / nb_visits × 100
- Bounce rate = bounce_count / nb_visits × 100
- Actions per visit = nb_actions / nb_visits

A visit can reach a configured goal without a sale. Compare traffic sources and landing pages over a longer period before changing a campaign schedule.
