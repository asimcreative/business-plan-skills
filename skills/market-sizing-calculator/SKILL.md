---
name: market-sizing-calculator
description: Calculates TAM, SAM and SOM for a business plan or pitch deck with a bottom-up count of real buyers, cross-checked against a top-down figure, every input tied to a cited source or marked as an assumption, and SOM capped by sales capacity. Use when someone asks "how big is my market", "calculate TAM SAM SOM", "how to calculate market size", "market size slide for my pitch deck", "is this market big enough", or pastes a figure from a market report and wants to know if it fits.
license: MIT
---

# Market Size Calculator for TAM, SAM and SOM

A market size is a chain of numbers multiplied together. Every link must be a counted fact with a source or an assumption the user owns. This skill builds that chain from the buyer up, then checks it against a top-down figure. It does not take a large number from a headline and shrink it by a convenient percentage.

## Define the terms the same way every time

- **TAM (total addressable market):** yearly revenue if every possible buyer of this kind of solution bought it from you, anywhere you could ever sell.
- **SAM (serviceable available market):** the part of TAM you can serve with your current product, price point, language, channel and regulations.
- **SOM (serviceable obtainable market):** the part of SAM you can realistically win in a stated time, usually three to five years, given your sales capacity and competitors.

Say the period (per year) and the currency on every figure. A market size with no year and no currency is not usable.

## Questions before any arithmetic

1. What exactly is sold, to whom, and how is it priced (per unit, per seat, per month, per visit)?
2. Which geography is in scope now, and which later?
3. Who is the buyer: a household, a person, a business of a certain size, a public body?
4. What does a buyer spend per year on this today, or what would they pay you?
5. What will the figure be used for? An investor deck, a bank plan and an internal go or no-go need different levels of caution.

## Bottom-up first

```text
SAM  = number of buyers who fit your segment in your current geography
       x share who have the problem and could buy now (assumption or source)
       x yearly spend per buyer at your price
TAM  = same formula with every segment and geography you could ever serve
SOM  = SAM x share you can win by year N
       and check: SOM <= customers your sales and delivery capacity can handle
```

Find the buyer count from an official or primary source, such as a national statistics office, a business register, a census table, an industry body or a licensing authority. The market-source-finder skill covers how to find and grade those sources. Never invent a count.

## Then top-down, as a cross-check

Take a published market figure for the wider category, note who produced it, the year, the definition and the method, then narrow it to the user's segment with stated filters. If top-down and bottom-up differ by more than a few times, one of them uses a different definition. Find out which before using either.

Published market reports often disagree with each other by large amounts because they define the market differently. Prefer the figure whose definition matches the user's product, and say which one was used.

## Worked example

All inputs are hypothetical and only show the method. Each would need a real source.

```text
Product: booking software for independent dental clinics, priced 60 per month.
Clinics in the country (business register, year X)          8,000
Share that are independent, not in a group (assumption)        60%   -> 4,800
Share with the problem (assumption: all take appointments)    100%   -> 4,800
Share already using paid booking software (survey, year Y)     35%
Yearly price per clinic: 60 x 12                               720
SAM: 4,800 x 720                                         3,456,000 per year
Of which already paying a competitor: 4,800 x 35%            1,680 clinics
  (these must be won by switching, which is slower; note it for SOM)
TAM: add group-owned clinics and the two neighbouring countries in scope
     later, each with its own count and price (repeat the chain)
SOM by year 3: sales capacity 1 rep, 15 closes per month, 36 months, with
               churn assumed at 2% a month -> about 390 clinics at most
               390 x 720 = 280,800 per year (about 8% of SAM)
```

The capacity check usually shrinks SOM far more than market share guesses do. A SOM that needs more sales than the team can make is not obtainable. Note that the SOM here is a yearly revenue run rate at the end of year 3, not the revenue earned over the three years, which is much lower because customers arrive gradually. Say which one a figure is.

## Traps to call out

- **The one-percent trick.** "If we get just 1% of a huge market" says nothing about how the 1% is won. Replace it with the capacity and channel chain above.
- **Wrong spend basis.** Using the total budget of the buyer (all marketing spend) instead of spend on this category (booking software) inflates the market many times.
- **Mixing units.** Users versus paying accounts, households versus people, one-time versus yearly revenue.
- **Old data presented as current.** State the year of every input. If the source is several years old, say so and note the direction it is likely to have moved only if a source supports it.
- **Growth rates without a source.** A compound annual growth rate must come from a named source with its definition, or be left out.
- **Double counting.** When adding segments, make sure one buyer does not appear in two of them.

## Output format

Return a table with one row per input: the value, unit, year, source name and link, or the word "assumption" with the reason. Then show TAM, SAM and SOM with the arithmetic, a low and high case for the two inputs with most doubt, and one sentence on which input would change the answer most. Tell the user to open each source and confirm the figure before the plan goes to anyone else.
