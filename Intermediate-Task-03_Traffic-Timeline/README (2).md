# Traffic timeline | November 2026

Abdullah Hussain · Digital Forensics · Intermediate Task 03 · @nexlevr

[Open the illustrated investigation](Traffic-Timeline.pdf) · [Inspect all 30 daily records](Daily-Traffic.csv)

## Was 22 November unusual?

Visits rose 21.68% from Saturday to Sunday, the largest daily increase of the month. All four Saturday-to-Sunday comparisons rose by at least 19%. Relative to the previous Sunday, 22 November was up only 3.31%.

| Date | Event | Visits |
|---|---|---:|
| 3 Nov | Monthly high | 15,744 |
| 4 Nov | Largest daily decline | 14,433 |
| 14 Nov | Monthly low | 12,672 |
| 22 Nov | Largest daily increase | 15,687 |
| 30 Nov | Final day | 14,649 |

Search supplied 1,941 of the 2,795 additional visits on 22 November. Compare search landing pages across Sundays before attributing this change to a campaign.

## Data and verification

Matomo public demo, site 1. [Daily visits](https://demo.matomo.cloud/index.php?module=API&method=VisitsSummary.get&idSite=1&period=day&date=2026-11-01,2026-11-30&format=JSON) and [referral channels](https://demo.matomo.cloud/index.php?module=API&method=Referrers.getReferrerType&idSite=1&period=day&date=2026-11-01,2026-11-30&format=JSON) cover 1–30 November 2026. The six channel counts reconcile to total visits every day and sum to 430,032 for the month.

Daily change compares each date with the day before. Same-weekday change compares it with seven days earlier. Percentage columns are in percentage units. Blank cells indicate that the comparison date falls outside November.

These are aggregate demo visits. The figures cannot establish individual identities or the cause of the weekly pattern.
