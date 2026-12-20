# Where do bookstore visitors leave?

Abdullah Hussain · Digital Forensics · Intermediate Task 01 · @nexlevr

[View the funnel map and three proposed fixes](Conversion-Funnel-Investigation.pdf) | [Download the demo counts](Funnel-Demo.csv)

## Finding

In this simulated bookstore, 195 of 1,000 sessions reached purchase. The largest loss occurred between viewing a book and adding it to the cart. This step accounted for 390 of 805 lost sessions (48.45%).

| Step | Reached | Advanced | Lost | Drop-off |
|---|---:|---:|---:|---:|
| Landing to product | 1,000 | 780 | 220 | 22.00% |
| Product to cart | 780 | 390 | 390 | 50.00% |
| Cart to checkout | 390 | 273 | 117 | 30.00% |
| Checkout to purchase | 273 | 195 | 78 | 28.57% |

## Method

This exercise uses synthetic stage totals for one closed, ordered funnel. Count a session once per stage and require all prior steps in order. Drop-off equals (reached − advanced) / reached. The 50% loss at the book page uses 780 as its denominator. Overall conversion uses all 1,000 starting sessions.

## What to test first

1. Show estimated delivery charges beside the book price.
2. Keep the mobile cart button visible as readers scroll.
3. Display price and availability for each edition together.

Test one change at a time against the existing page. Compare cart additions per product-view session and monitor completed purchases. These counts reveal where users stopped. They cannot explain why or establish that a proposed change will work.

[Assignment brief](https://www.nexlevr.app/resources/digital-forensics/intermediate)
