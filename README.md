# Loan calculator

A simple loan calculator that runs entirely in the browser. It works out the repayment schedule and shows how overpayments change the total interest and the repayment period.

**Live:** https://wkm.io/loan-calc/ (also https://pywkm.github.io/loan-calc/)

## Features

- Fixed (annuity) or decreasing installments
- Overpayments and your own (higher) installments for any month; a value you enter carries over to the following months until you change it
- Overpayments can either lower the installment or shorten the repayment period
- Summary of the total paid, the interest, and the savings compared to the schedule without overpayments
- Charts of the outstanding capital and of how each payment splits into capital and interest
- Monthly and yearly views of the schedule, plus CSV export
- Every setting is stored in the URL, so **Copy link** shares the exact scenario
- Polish and English interface, several currencies, light and dark themes

## Running locally

There is no build step and nothing to install: it's a single `index.html` file. Open it in a browser.

## Disclaimer

The results are estimates. Your bank's schedule may differ because of rounding, day-count conventions, fees or rate changes. Nothing here is financial advice.
