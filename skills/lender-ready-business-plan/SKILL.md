---
name: lender-ready-business-plan
description: Prepares a business plan for a bank loan or other lender, putting repayment first with a monthly cash flow, a loan payment schedule, debt service cover in the base and low case, the owner's stake, security, sources and uses and a document checklist, without promising approval. Use when someone asks "business plan for a bank loan", "what do banks look for in a business plan", "small business loan application", "can my business afford this loan", "debt service coverage ratio", or "what documents does the bank need".
license: MIT
---

# Business Plan for a Bank Loan

A lender is not paid more if the business does very well. It is paid back, or it is not. So a lender reads a plan looking for one thing above all: can the business make the repayments from its own cash, even if things go worse than planned? This skill reshapes a plan around that question. It does not apply for the loan and cannot say whether a lender will approve it.

## Ask before starting

- Which lender or programme, and does it publish a plan template, required documents or an application form? Get that guidance from the user and follow it first.
- Loan amount, purpose, the term and repayment pattern being discussed, and the interest rate offered or assumed. If none is known yet, use a placeholder the user picks and label it.
- Is the business trading? For how long? Are there filed accounts or tax returns?
- How much is the owner putting in from their own money?
- What security or guarantee could be offered, if any? Tell the user to get legal advice before giving a personal guarantee or pledging a home.
- Existing debts of the business and the owner.

## What lenders tend to look at

Lenders differ, and each sets its own criteria. Common themes to cover:

- **Repayment from cash flow:** whether operating cash after costs covers loan payments, with room to spare.
- **Owner's stake:** how much of the project the owner funds, showing they share the risk.
- **Track record:** past accounts, the owner's experience in this trade, credit history.
- **Security:** assets the lender can rely on if repayments stop.
- **Plan quality:** realistic assumptions and evidence, especially for sales.

Do not quote minimum ratios or approval rules from memory; they vary by lender, country and product. Ask the user to get the lender's own requirements.

## Build the repayment view

Add the loan to the monthly cash flow from sales-forecast-builder:

```text
operating cash flow per month (receipts - payments, before loan payments)
- loan payments (interest + principal) from the repayment schedule
= cash after debt service
```

Then compute, per year:

```text
debt service cover = cash available for loan payments / total loan payments in the year
```

Cash available means operating cash after owner drawings and tax, before loan payments. Leaving out the owner's drawings makes the cover look better than it is, and lenders usually notice.

A figure below 1 means the business cannot pay from its own cash that year. Show this for the base and the low case. Many lenders run their own downside test, so show yours first. If the low case does not cover payments, say so and look at options with the user: a smaller loan, a longer term, a larger owner contribution, a phased opening, or lower costs.

Get the repayment schedule from the lender's quote if there is one. If not, compute an amortising schedule from the amount, rate and term, and label it as an estimate. Real payments can differ because of fees, how interest is calculated and any payment holiday.

```text
monthly payment = P x r / (1 - (1 + r)^-n)
P = loan amount, r = yearly rate / 12, n = number of months

Hypothetical: 35,000 at 9% a year over 5 years, so r = 0.0075 and n = 60
monthly payment = 35,000 x 0.0075 / (1 - 1.0075^-60) = about 726.54
loan payments in year 1 = about 8,718 (about 2,914 interest, 5,804 principal)
cash available in year 1: base 11,000 -> cover 1.26; low 8,000 -> cover 0.92
```

In this example the low case does not cover the payments, which is exactly what the plan must address before a lender finds it. The rate is a placeholder; use the rate the lender quotes.

## Plan layout for a lender

1. Summary with the loan request, purpose and how it is repaid.
2. The business, owners and their experience.
3. Past results, if trading: revenue, profit and cash for recent years, with explanations for big changes.
4. Use of the loan, line by line, with quotes for purchases.
5. Sources and uses table: owner's money, loan, other funding on one side; every use on the other. Both sides must total the same.
6. Cash flow forecast by month for at least the first year, with loan payments included.
7. Profit and loss and, for trading businesses, a balance sheet forecast.
8. Assumptions, low case and the plan if sales come in lower.
9. Security offered and existing debts.
10. Appendices: accounts, tax returns, bank statements, quotes, leases, licences, CVs.

## Sources and uses example

Hypothetical:

```text
Sources                      Uses
Owner cash          15,000   Equipment (quotes)     28,000
Bank loan           35,000   Fit-out (quotes)       12,000
                             Opening stock           4,000
                             Working capital         6,000
Total               50,000   Total                  50,000
Owner share of total: 30%
```

## Document checklist

Lenders set their own lists. Typical items to ask the user about: identity documents, business registration, recent business and personal bank statements, filed accounts and tax returns, a list of debts, quotes or invoices for the items to be bought, lease or premises documents, licences, and the plan with forecasts. Ask the user to get the lender's exact list.

## Honest limits

- Do not overstate sales to make the cover figure work. A lender will test the assumptions, and a plan that fails the test can harm the relationship.
- A loan is a legal commitment. The user should read the terms, including fees, early repayment terms, covenants and guarantees, and get advice from an accountant or lawyer before signing.
- The agent prepares documents only. It never submits an application, signs anything or shares the user's financial documents with anyone.

## Hand back

Return the restructured plan outline, the cash flow with loan payments, the cover figure by year for base and low case, the sources and uses table, the document checklist marked with what the user has, and the weakest point a lender is likely to question.
