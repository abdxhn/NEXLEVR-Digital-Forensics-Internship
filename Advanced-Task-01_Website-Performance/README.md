# Website performance report | November 2026

Abdullah Hussain · Digital Forensics · Advanced Task 01 · @nexlevr

[Read the four-page client report](Website-Performance-Report.pdf) · [Review the source data](Performance-Data.csv)

## What changed?

The Matomo demo store averaged 14,334 visits per day in November, up 1.35% from October. Daily orders rose just 0.15%. The shorter month explains why both monthly totals fell even as daily averages increased.

| November measure | Result |
|---|---:|
| Visits | 430,032 |
| Visits with any configured goal | 31,615 |
| Visits with a purchase | 11,367 |
| Orders | 11,628 |
| Purchase rate | 2.64% |

## Where to start

Search generated 55.26% of traffic but only 12.94% of purchasing visits. Social generated 33.65% of purchasing visits. Before reallocating spend, verify campaign labels and compare the kinds of pages visitors entered through. The report proposes a 30-day plan covering attribution, search intent, the Bali guide and checkout tracking.

## How to check the analysis

The CSV contains two site totals, six November channel rows and eight November page rows. Each row includes a Matomo API link. Blank cells indicate measures outside the scope of that row.

- Divide visits with a purchase by visits to calculate purchase rate. A visit may include multiple orders.
- Divide monthly totals by 31 for October and 30 for November before comparing daily averages.
- Sum only the six channel rows to reconcile November visits and purchasing visits. Page rows overlap because one visit can include multiple pages.
- Divide entry bounces by entrances for each page’s entry bounce rate.

Source: [Matomo public demo](https://demo.matomo.cloud/), site 1. The analysis uses aggregate demo data. The proposed tests have not been run.
