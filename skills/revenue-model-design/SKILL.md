---
name: revenue-model-design
description: Chooses and documents a business's revenue model and pricing, what is charged for, the pricing unit, a price range from cost floor, alternatives and customer value, payment timing, gross margin per sale and, for subscriptions, payback on the cost to win a customer. Use when someone asks "how should I price my product", "what revenue model should I use", "subscription or one-time payment", "how will my business make money", "pricing strategy for a startup", or needs the revenue section of a plan.
license: MIT
---

# Revenue Model and Pricing Strategy

The revenue model answers four questions: what exactly the customer pays for, in what unit, how much, and when the money arrives. Plans often get the price roughly right and the unit or timing wrong, and that is what breaks the cash flow. This skill works through each choice and ends with the margin per sale that the forecast will use.

## Facts to gather

- What the customer gets, and how often they need it.
- Who pays (see target-customer-profile if the user and payer differ).
- The direct cost of delivering one unit: materials, payment fees, delivery, hours of labour, hosting per user, platform commission.
- Prices of alternatives, with dates and sources. Check them fresh; do not rely on memory.
- Any evidence of willingness to pay: past sales, pre-orders, quotes accepted, interviews where people named a budget.
- Local rules that affect pricing, such as sales tax shown or not shown in prices, price display rules, or caps in regulated trades. These differ by country; tell the user to check.

## Choose the model

| Model | Fits when | Watch for |
| --- | --- | --- |
| One-time sale | Product bought rarely, value delivered at once | Repeat sales must be earned again each time |
| Subscription | Ongoing need, value delivered over time | Churn; month-one cash is small next to the cost to win a customer |
| Usage or metered | Use varies widely between customers | Revenue hard to predict; customers fear surprise bills |
| Per seat or per location | Value grows with team or site count | Buyers share logins or cap seats |
| Tiered | Clear groups with different needs and budgets | Too many tiers confuse; each tier needs a reason |
| Commission or take rate | Marketplace or agency in the middle of a sale | Both sides must see value; risk of buyers and sellers going around you |
| Service fee, hourly or fixed | Expert or custom work | Income capped by hours; fixed fees need tight scope |
| Freemium | Low cost per free user, clear reason to upgrade | Most users may never pay; plan on the paid share only |

A business can combine models, such as a setup fee plus a subscription. Keep it simple enough for a buyer to understand in one reading.

## The pricing unit

The unit should grow with the value the customer gets and be easy to count. Per order, per room, per student, per kilogram, per location and per active user are all units. A good unit lets a small customer start cheaply and a large customer pay more without negotiating. A bad unit makes customers change their behaviour to pay less, such as sharing one login.

## Set a price range

Work from three anchors:

1. **Floor:** direct cost per unit plus a share of fixed costs at a realistic volume. Below this, every sale loses money.
2. **Alternatives:** what the customer pays today for the current solution, including their own time if they would value it.
3. **Value:** what the problem costs the customer. A clinic that loses a set amount per missed appointment has a measurable value for a reminder system.

The price sits between the floor and the value, informed by the alternatives. Propose a range, not a single number, and suggest testing it with real offers. Do not present a price as "proven" without sales at that price.

## Margin per sale

```text
price (excluding sales tax)
- direct costs per unit (materials, fees, delivery, direct labour)
= gross profit per unit
gross margin % = gross profit per unit / price
```

Hypothetical: a cleaning service charges 80 per visit. Cleaner wage and travel 44, supplies 4, booking platform fee 6. Gross profit 26, gross margin 32.5%. Fixed costs come later in the break-even-analysis skill.

For subscriptions, also estimate the cost to win a customer and how many months of gross profit it takes to earn it back. If that period is longer than the time customers usually stay, the model loses money on each customer. Hypothetical: it costs 120 to win a customer who brings 20 of gross profit a month, so payback is 6 months. With 5% of customers leaving each month, the average stay is roughly 1 / 0.05 = 20 months, so a customer brings about 400 of gross profit against 120 to win. Use the business's own churn once it has some; early guesses are usually too optimistic.

## Payment timing

Ask when cash arrives compared with when costs are paid:

- Upfront (prepaid, deposit, annual billing) helps cash.
- On delivery is neutral.
- Invoiced on terms (30, 60 days) means paying staff and suppliers before being paid. The cash flow forecast must show this gap.
- Card and platform payouts arrive after a delay set by the provider.

## Write it up

The revenue section of the plan should state: the model, the unit, the price or range and how it was set, discounts and who gets them, payment timing, gross margin per unit with the cost lines, and what evidence supports the price. Mark each assumption. Pass the price, margin and timing into the sales-forecast-builder skill.
