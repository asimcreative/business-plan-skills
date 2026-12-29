---
name: break-even-analysis
description: Calculates the break-even point for a small business or startup in units and revenue, from fixed costs and contribution margin per unit, with a weighted margin for several products, owner pay, depreciation and loan repayments, a margin of safety and a daily or weekly sales target. Use when someone asks "what is my break-even point", "break-even formula", "how many sales do I need to cover costs", "when will my business be profitable", "break-even chart for my business plan", or wants to know if a price can work.
license: MIT
---

# Break-Even Point Calculator and Analysis

Break-even is the level of sales where the business neither makes nor loses money. It turns a pile of costs into one question a founder can test against reality: can we sell this many, this often? This skill computes it correctly, including the costs people forget, and translates it into a target per day or week.

## Split the costs

Ask for a monthly list of costs and sort each one:

- **Variable costs** rise with each unit sold: materials, packaging, payment fees, delivery, sales commission, direct labour paid per job.
- **Fixed costs** stay the same within a normal range of sales: rent, salaried staff, insurance, software, loan interest, accounting, base marketing.

Some costs are partly both, such as staff who are scheduled to busier hours. Split them by a reasonable rule and say which rule was used.

Two lines are often left out and should be asked about:

- **Owner pay.** If the founder must draw money to live, the business has not really broken even until that is covered. Calculate break-even with and without it.
- **Loan repayments.** Interest is a cost. The principal part of a repayment is not a cost in profit terms, but it is cash out. Show a cash break-even that includes it.
- **Depreciation.** The profit break-even counts depreciation of equipment and fit-out as a fixed cost. The cash break-even leaves it out, because no cash leaves the business for it each month, and adds loan principal and owner drawings instead. Label every figure as profit or cash so the two are never mixed.

## The formula

```text
contribution per unit = price per unit - variable cost per unit
contribution margin % = contribution per unit / price per unit
break-even units      = fixed costs per period / contribution per unit
break-even revenue    = fixed costs per period / contribution margin %
```

If contribution per unit is zero or negative, no volume will ever break even. Say that before anything else.

## Worked example

Hypothetical, for a small print shop selling custom T-shirts:

```text
Price per shirt (excluding sales tax)   20.00
Blank shirt, ink, packaging              7.50
Payment and platform fees                1.50
Contribution per shirt                  11.00   (55%)

Fixed costs per month
  Rent and utilities                   1,400
  Part-time helper (salaried)            900
  Software, insurance, accounts          300
  Base marketing                         250
  Total                                2,850

Break-even: 2,850 / 11.00 = 259.1 -> 260 shirts a month
With owner pay of 1,500:  4,350 / 11.00 = 395.5 -> 396 shirts a month
Open 22 days a month: about 12 shirts a day without owner pay, 18 with it
```

Round up, since a fraction of a unit does not cover the gap. The daily figure is the one to discuss: does the user believe 18 shirts every working day is reachable, and what is it based on?

## Several products

When the business sells many items, use a weighted contribution margin:

```text
weighted margin % = sum over products of (share of revenue x contribution margin %)
break-even revenue = fixed costs / weighted margin %
```

Ask for the expected sales mix. If the mix shifts toward low-margin items, break-even revenue rises. Show what happens if the mix moves by a reasonable amount the user chooses.

```text
Hypothetical cafe, fixed costs 5,800 a month
Drinks: 60% of revenue at 70% margin -> 0.60 x 0.70 = 0.42
Food:   40% of revenue at 40% margin -> 0.40 x 0.40 = 0.16
Weighted margin 58%  -> break-even revenue 5,800 / 0.58 = 10,000 a month
Mix moves to 50/50   -> 0.35 + 0.20 = 55% -> 5,800 / 0.55 = 10,546 a month
```

## Margin of safety and time to break even

- **Margin of safety** = (expected sales - break-even sales) / expected sales. A thin margin means a small drop in sales turns profit into loss. In the shirt example, if the forecast expects 330 shirts a month: (330 - 260) / 330 = 21%, so sales can fall about a fifth before the shop loses money, before owner pay.
- **Month of break-even** comes from the sales forecast: the first month where contribution covers fixed costs. Use the sales-forecast-builder output, and also give the month where the cumulative losses so far are earned back, which is later.

## Mistakes to point out

- Using gross margin from the accounts that excludes some variable costs, such as payment fees or delivery.
- Forgetting that fixed costs step up: a second staff member or a bigger unit changes the break-even once volume passes a point. Show the step.
- Treating a price that includes sales tax as revenue. Use prices net of sales tax where the business must pass it on; the user should confirm their tax position.
- Ignoring capacity. If break-even volume is more than the business can produce or serve, the model does not work without changes.

## Levers

If the break-even looks out of reach, show the effect of each lever on its own: a higher price, lower variable cost, lower fixed costs, or a different mix. Present the numbers and let the user decide which are realistic. Do not change their prices or costs in the plan without their agreement.

## Output

Return the cost split, the contribution per unit, break-even units and revenue with and without owner pay, the cash break-even if there are loan repayments, the per-day or per-week target, the margin of safety, and a short chart description or data table the user can plot: revenue line, total cost line and the crossing point.
