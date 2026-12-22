# Thirty Years or Fifteen? A Spreadsheet Comparison of Mortgage Term, Monthly Payment, and Lifetime Interest Cost

Daniel Fowler

Davenport University

MATH120

December 22, 2026

## Abstract

This paper documents a spreadsheet analysis comparing 30-year and 15-year fixed-rate mortgages on a $250,000 loan at 5.10% annual interest. Using live Excel amortization schedules, the analysis found that the 15-year mortgage requires a monthly payment of $1,990.03, which is $632.66 more than the 30-year payment of $1,357.37. Over the full term, however, the 15-year borrower pays $358,205.68 in total, compared with $488,654.80 for the 30-year borrower, a saving of $130,449.12 in interest. The 15-year schedule also builds equity roughly twice as fast, repaying $63,238.99 of principal in the first 5 years versus $20,104.51 under the 30-year schedule. The results illustrate the central mortgage trade-off: a longer term lowers the monthly payment but substantially increases the lifetime cost of borrowing, whereas a shorter term raises the monthly obligation while reducing total interest and accelerating ownership.

*Keywords:* amortization, Excel, interest, mortgage term, principal

## Thirty Years or Fifteen? A Spreadsheet Comparison of Mortgage Term, Monthly Payment, and Lifetime Interest Cost

For most home buyers, the choice between a 30-year and a 15-year mortgage is a choice between two different kinds of affordability. The 30-year loan is affordable month to month, because the principal is spread over 360 payments. The 15-year loan is affordable over a lifetime, because interest is charged for only half as many years. The Consumer Financial Protection Bureau (CFPB) summarizes the trade-off directly: shorter loan terms generally save money overall but carry higher monthly payments, both because the borrower pays interest for fewer years and because shorter-term rates are typically lower (Consumer Financial Protection Bureau, n.d.-a). This project isolates the first of those effects by holding the interest rate constant and varying only the term, using an Excel workbook built for a Week 6 quiz assignment. The research question was straightforward: on the same $250,000 loan at the same 5.10% rate, how much more per month does the 15-year mortgage cost, and how much interest does that extra payment save?

## Method

The workbook, *Week_6_Quiz_Daniel_Fowler3.xlsx*, contains three tabs. The cover page poses four comparison questions and answers each with the arithmetic shown. The remaining tabs, "30 Year Mortgage" and "15 Year Mortgage," contain complete amortization schedules. Each mortgage tab takes two inputs in its first row: an initial amount of $250,000.00 and an annual interest rate of 5.10%. The monthly payment is computed with Excel's PMT function, `=-PMT($E$1/12,360,$C$1)` for the 30-year loan and `=-PMT($E$1/12,180,$C$1)` for the 15-year loan, which applies the standard level-payment formula so that the loan is repaid precisely at the end of the term (Consumer Financial Protection Bureau, 2026). Each schedule row then splits the payment into interest on the prior balance, principal as the remainder, and a carried-forward unpaid balance. This split is the mechanics of amortization: early in the term, when the balance is high, most of the payment is interest, and as principal is repaid the interest share shrinks and the principal share grows (Consumer Financial Protection Bureau, 2026). Column totals sum payments, interest, and principal over all periods. All figures reported here were recomputed independently from the loan inputs and matched the workbook's cover sheet and schedule totals to the cent.

## Results

Table 1 summarizes the comparison. The 15-year monthly payment of $1,990.03 exceeds the 30-year payment of $1,357.37 by $632.66, an increase of 46.6%. Total payments run in the opposite direction: $488,654.80 over 30 years versus $358,205.68 over 15 years. Because both loans repay the same $250,000 of principal, the entire $130,449.12 difference in total payments is interest: $238,654.80 on the 30-year loan against $108,205.68 on the 15-year loan. Put differently, interest consumes 48.8% of everything the 30-year borrower pays, but only 30.2% of what the 15-year borrower pays.

**Table 1**

*Comparison of 30-Year and 15-Year Mortgages on a $250,000 Loan at 5.10%*

| Measure | 30-Year (360 payments) | 15-Year (180 payments) | Difference |
| --- | ---: | ---: | ---: |
| Monthly payment | $1,357.37 | $1,990.03 | +$632.66 |
| Total payments | $488,654.80 | $358,205.68 | −$130,449.12 |
| Total interest | $238,654.80 | $108,205.68 | −$130,449.12 |
| Principal repaid | $250,000.00 | $250,000.00 | $0.00 |
| Ending balance | $0.00 | $0.00 | $0.00 |

*Note.* Difference is the 15-year value minus the 30-year value.

The schedules show where the saving comes from. In the first month, both loans charge identical interest of $1,062.50, because both start from the same balance at the same rate. The difference is what remains for principal: $294.87, or 21.7% of the payment, under the 30-year schedule, versus $927.53, or 46.6%, under the 15-year schedule. Every subsequent month's interest is charged on the balance that principal payment left behind, so the early gap compounds. After 5 years the 15-year borrower has repaid $63,238.99 of principal, more than triple the 30-year borrower's $20,104.51. After 10 years the figures are $144,802.41 and $46,034.58. At the 15-year mark the shorter loan is finished, whereas the 30-year borrower still owes $170,521.72 and has already paid $164,849.12 in interest, more than the 15-year borrower pays in interest over the entire loan. The balance does not fall to half the original principal until month 243 (year 20.2) on the 30-year schedule, compared with month 107 (year 8.9) on the 15-year schedule.

## Discussion

These results answer the cover page's fourth question, on advantages and disadvantages, with numbers attached. The advantage of the 30-year mortgage is monthly breathing room: $632.66 less per month is easier on a household budget, leaves cash available for other expenses or investing, and may help a borrower qualify for a larger loan. Its disadvantages are duration and cost: twice as long in debt, equity that builds slowly for the first decade, and $130,449.12 of additional interest that buys no additional house. The 15-year mortgage reverses the profile. Its payment is a heavier monthly commitment, but it ends the debt in half the time and converts payments into ownership far more efficiently, as the first-payment principal shares of 46.6% versus 21.7% demonstrate.

Two limitations qualify the comparison. First, the analysis holds the rate at 5.10% for both terms to isolate the effect of term alone; in the actual market, 15-year rates are typically lower than 30-year rates, by as much as a full percentage point, so a real-world comparison would generally show an even larger interest saving (Consumer Financial Protection Bureau, n.d.-a). Second, the schedules cover principal and interest only. They exclude property taxes, homeowners insurance, closing costs, and fees; assume every payment is made on time with no prepayment or refinancing; and ignore both inflation and the opportunity cost of committing an extra $632.66 per month, which a disciplined borrower might invest instead. A fuller decision analysis would model those factors, but they do not change the direction of the finding, only its size.

## Conclusion

On a $250,000 loan at 5.10%, shortening the mortgage term from 30 years to 15 years raises the monthly payment by $632.66 and reduces lifetime interest by $130,449.12, while building equity roughly twice as fast. The spreadsheet makes the mechanism visible row by row: identical interest charges in month one diverge because the larger payment retires principal sooner, and every later interest charge is computed on that smaller balance. Which loan is better depends on whether the borrower's binding constraint is the monthly budget or the total cost of the home, but the size of the trade-off, often invisible when only the monthly payment is quoted, is exactly what an amortization schedule exists to reveal.

## References

Consumer Financial Protection Bureau. (2026, November 20). *How does paying down a mortgage work?* https://www.consumerfinance.gov/ask-cfpb/how-does-paying-down-a-mortgage-work-en-1943/

Consumer Financial Protection Bureau. (n.d.-a). *Understand the different kinds of loans available.* https://www.consumerfinance.gov/owning-a-home/explore/understand-the-different-kinds-of-loans-available/
