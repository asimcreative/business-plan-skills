---
name: sales-forecast-builder
description: Builds a monthly sales forecast and simple financial projections from drivers the business can observe, such as capacity, visitors, conversion, order size, repeat rate and churn, then rolls them into profit, cash flow and low, base and high cases. Use when someone asks "forecast my sales", "sales projections for a new business", "three year financial projections", "cash flow forecast for my business plan", "how many customers will I have", or has a forecast that grows by a fixed percent every month.
license: MIT
---

# Sales Forecast and Financial Projections

A forecast that says "grow 10% a month" tells a reviewer nothing about how the sales happen. A driver-based forecast does: it shows how many people the business reaches, how many buy, how much they spend and how often they return. Each driver can be checked against evidence and changed on its own. This skill builds that model month by month, then turns it into profit and cash.

## Pick the driver chain

Choose the chain that matches how the business sells.

```text
Shop or cafe      : open days x customers per day x average spend
Service business  : billable staff x billable hours x hourly rate x utilisation
Online store      : visitors x conversion rate x average order value (+ repeat orders)
Subscription      : new subscribers + existing - churned, x price per month
Business sales    : sales reps x meetings per rep x close rate x deal size
Manufacturing     : capacity per month x share sold x price per unit
```

Capacity always caps the chain. A cafe cannot serve more customers than its seats, staff and hours allow. Ask what the capacity is and check every month against it.

## Set each driver

For each driver, write the value, the evidence, and how it changes over time:

- Use the business's own history first if it is trading.
- Use test results second: pilots, pre-orders, landing page conversion.
- Use comparable public data third, such as a competitor's published figures, and say so.
- Where nothing exists, make an assumption, mark it, and give a low and high value.

Do not use national averages for conversion rates or spend unless their source and definition match the business. Conversion on a paid ad for a niche product and on a well-known store are not comparable.

Model the ramp-up. A new business rarely hits its steady level in month one. Ask the user how long they expect it to take to reach full trade and why, and reflect it month by month.

Include seasonality if the trade has it: holidays, school terms, weather, exam periods, festivals. Ask the user which months are strong and weak.

## Subscription arithmetic

```text
customers_end = customers_start + new - round(customers_start x monthly_churn)
revenue       = average customers in month x price
```

Hypothetical: start with 0, add 40 a month, churn 5% a month. Month 1 ends with 40, month 2 with 40 + 40 - 2 = 78, month 3 with 78 + 40 - 4 = 114. Growth slows over time because churn grows with the base. With these inputs the base levels off near new / churn = 800. Show the user this ceiling; it is often a surprise.

## From sales to profit and cash

Lay out by month for the first year or two, then by quarter or year:

```text
Revenue (excluding sales tax)
- Direct costs (from the margin per unit)
= Gross profit
- Fixed costs: rent, salaries, software, insurance, marketing
= Operating profit before interest and tax

Cash: opening balance
+ cash received (shift by payment terms: invoices paid 30 days later arrive next month)
- cash paid (stock bought ahead of sales, deposits, loan repayments, equipment)
= closing balance
```

Profit and cash differ. A growing business that sells on credit or buys stock ahead can be profitable and run out of cash. Run the cash view once with an opening balance of zero after setup costs: the deepest negative balance it reaches, plus a margin, is the working capital the startup budget needs. Name that month for the user. If the business collects sales tax, the cash view should also show it coming in and being paid over, since the timing can strain cash even though it is not income.

Leave tax lines to the user's accountant, or use a rate the user confirms for their place. Tax rules and rates differ by country and change; do not assume one.

## Three cases

Make low, base and high cases by changing the two or three drivers with the least evidence, not by scaling the whole forecast up and down. For each case, show revenue, the cash low point and the break-even month. The base case should be what the user really expects, not a hopeful one. A lender will often focus on the low case.

## Sanity checks

- Does revenue per staff member, per square metre or per seat stay within what the team and premises can deliver?
- Does marketing spend grow with the new customers it is supposed to bring?
- Do customer counts in the forecast match the share of market in the market-sizing work?
- Are hiring dates in the forecast the same as in the milestones and operations plan?
- Is month one realistic for a business that just opened?
- Cross-check the arithmetic: customers times average price should equal the revenue line in each month, and each month's closing cash should equal the next month's opening cash. These two checks catch most spreadsheet formula errors.
- Are strong and weak months kept as they are, not smoothed into an average that hides the cash low point?

## Deliver

Return the driver table with sources and assumption labels, the monthly forecast, the profit and cash summary, the three cases, and a short list of the drivers that move the result most. Build it in a spreadsheet when the user has one, keeping drivers in one input area so that every number can be traced. Ask before changing a spreadsheet the user already has, and work in a copy unless they say otherwise. Say clearly that a forecast is an estimate, not a promise, and suggest an accountant review it before it is used to borrow or raise money.
