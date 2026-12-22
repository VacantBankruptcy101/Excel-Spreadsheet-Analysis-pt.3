# Excel Spreadsheet Analysis Pt. 3 — Week 6 Mortgage Quiz

Portfolio showcase by **Daniel Fowler** (Davenport University, MATH120), part three of three.

This repository showcases the Week 6 Quiz Excel workbook comparing 30-year and 15-year fixed-rate mortgage amortization schedules for a **$250,000 loan at 5.10% annual interest**, plus an APA 7th edition research paper documenting the key findings.

Source workbook: `Week_6_Quiz_Daniel_Fowler3.xlsx` — [view the spreadsheet](https://docs.google.com/spreadsheets/d/1cFJ_94WlD9b3XnpLxoCnfGndP-kdFpKC/edit?usp=sharing). It has three tabs: **Cover page** (the four comparison questions, answered with work shown), **30 Year Mortgage** (periods 0–360), and **15 Year Mortgage** (periods 0–180).

## Key findings

| Measure | 30-Year (360 payments) | 15-Year (180 payments) | Difference |
| --- | ---: | ---: | ---: |
| Monthly payment | $1,357.37 | $1,990.03 | +$632.66 |
| Total payments | $488,654.80 | $358,205.68 | −$130,449.12 |
| Total interest | $238,654.80 | $108,205.68 | −$130,449.12 |
| Principal repaid | $250,000.00 | $250,000.00 | $0.00 |
| Ending balance | $0.00 | $0.00 | $0.00 |

The 15-year loan costs $632.66 more per month (46.6% more) but saves **$130,449.12 in interest** (54.7% less interest) and builds equity roughly twice as fast: $63,238.99 of principal repaid after 5 years versus $20,104.51 on the 30-year loan, and full ownership at year 15, when the 30-year borrower still owes $170,521.72. Both schedules amortize fully to a $0 balance using live Excel formulas.

## Contents

- `research-paper.md` — APA 7th edition research paper documenting the key findings
- `data/mortgage-comparison.csv` — summary comparison in CSV form
- `data/amortization-30-year.csv` — full 360-period schedule (period, payment, interest, principal, balance)
- `data/amortization-15-year.csv` — full 180-period schedule
- `docs/analysis.md` — analysis notes, formulas, and verification

## Method

Monthly payment computed in Excel with `=-PMT($E$1/12,360,$C$1)` (30-year) and `=-PMT($E$1/12,180,$C$1)` (15-year), where `C1` is the $250,000 initial amount and `E1` is the 5.10% annual rate. Each schedule row charges interest on the prior balance (`=$E$1/12*E4`), applies the remainder of the payment to principal (`=B5-C5`), and carries the balance forward (`=E4-D5`). Totals are sums of the schedule rows. Every figure in this repository was recomputed independently from those inputs and matches the workbook's cover sheet and schedule totals to the cent.
