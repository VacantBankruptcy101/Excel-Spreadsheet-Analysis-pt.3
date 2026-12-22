# Analysis Notes — Week 6 Mortgage Quiz (Pt. 3)

Loan: $250,000 at 5.10% annual interest, compared over 30 years (360 payments) and 15 years (180 payments). Workbook: `Week_6_Quiz_Daniel_Fowler3.xlsx` (Cover page, 30 Year Mortgage, 15 Year Mortgage tabs).

## Workbook structure and formulas

- Inputs on each mortgage tab, row 1: initial amount $250,000.00 (C1), interest rate 5.10% (E1). The term is carried in the payment formula and schedule length, not a separate input cell.
- Monthly payment: `=-PMT($E$1/12,360,$C$1)` → $1,357.37; `=-PMT($E$1/12,180,$C$1)` → $1,990.03.
- Schedule columns (row 3): Period | Payment | Interest Paid | Principal Paid | Unpaid Balance. Interest `=$E$1/12*E4`, principal `=B5-C5`, balance `=E4-D5`.
- Totals are column sums: 30-year $488,654.80 paid, $238,654.80 interest, $250,000.00 principal; 15-year $358,205.68 paid, $108,205.68 interest, $250,000.00 principal. Both end at a $0.00 balance.

## Findings

- Monthly payment difference: $1,990.03 − $1,357.37 = **$632.66 more per month** on the 15-year loan (+46.6%).
- Total payments difference: $488,654.80 − $358,205.68 = **$130,449.12 more** on the 30-year loan, entirely interest, since principal is $250,000 either way.
- Interest is 48.8% of everything the 30-year borrower pays, versus 30.2% for the 15-year borrower.
- First payment: both loans charge $1,062.50 interest, so only $294.87 (21.7%) of the 30-year payment reduces principal, versus $927.53 (46.6%) of the 15-year payment. That early principal gap compounds: each month's interest is charged on a smaller balance.
- Equity: after 5 years, $20,104.51 (30-year) vs. $63,238.99 (15-year); after 10 years, $46,034.58 vs. $144,802.41; after 15 years, $79,478.28 vs. $250,000.00, with $170,521.72 still owed on the 30-year loan.
- The balance falls to half the original principal at month 243 (year 20.2) on the 30-year schedule, versus month 107 (year 8.9) on the 15-year schedule.

## Trade-off and limitations

The 30-year mortgage wins on monthly affordability and flexibility — $632.66 less per month, cash that could cover other expenses or be invested, and possibly easier qualification. The 15-year mortgage wins on lifetime cost and speed of ownership. The comparison holds the rate equal at 5.10% to isolate the term; in practice 15-year rates are usually lower, which would widen the saving. It excludes taxes, insurance, fees, refinancing, prepayment, inflation, and the opportunity cost of the higher monthly payment, and assumes every payment is made on time for the full term.

Full write-up: `../research-paper.md` (APA 7th edition).
