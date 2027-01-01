# Business Plan Skills: 19 agent skills for writing a business plan, from a lean canvas and TAM SAM SOM market size to startup costs, sales forecasts, break-even and a pitch deck

**Business Plan Skills is a free, open-source collection of 19 agent skills that help you write a business plan: a lean canvas, TAM, SAM and SOM market sizing with real sources, startup costs, a sales forecast and financial projections, break-even, a plan for a bank loan and a pitch deck, plus a strict review before you send it. Each skill is a SKILL.md file that teaches an AI agent the order of work, the traps and the checks for one planning task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/business-plan-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/business-plan-skills/actions/workflows/ci.yml) [![Skills: 19](https://img.shields.io/badge/skills-19-0c6b4e.svg)](#all-19-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/business-plan-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills help you plan and write. They are not financial, legal, tax or investment advice, and no plan or forecast can promise that a business will succeed or that funding will be approved. Rules on registration, licences, lending, tax and fundraising differ by country; check official sources and talk to a qualified accountant or lawyer before you borrow, raise money or sign anything.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/business-plan-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/business-plan-skills --skill lean-canvas-builder
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/business-plan-skills
/plugin install business-plan-skills@business-plan-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 19 skills

| Skill | What it does |
| --- | --- |
| [break-even-analysis](skills/break-even-analysis/SKILL.md) | Calculates the break-even point for a small business or startup in units and revenue, from fixed costs and contribution margin per unit, with a weighted margin for several products, owner pay, depreciation and loan repayments, a margin of safety and a daily or weekly sales target. |
| [business-plan-outline](skills/business-plan-outline/SKILL.md) | Sets up the structure of a business plan for its real reader, whether a bank, investor, grant panel, visa officer, landlord or the founders, with the sections, order, length and evidence each one expects and a gap list of missing proof. |
| [business-plan-review](skills/business-plan-review/SKILL.md) | Reviews a draft or finished business plan the way a demanding lender, investor or grant assessor would, checking that numbers agree across sections, totals add up, sources are real, assumptions are labelled, the ask is clear and the forecast is believable, then returns ranked fixes. |
| [competitor-landscape-map](skills/competitor-landscape-map/SKILL.md) | Writes the competitor analysis for a business plan or pitch deck from what customers use today, direct rivals, indirect substitutes, workarounds and doing nothing, with a dated comparison grid on the factors buyers choose by and an honest positioning statement. |
| [executive-summary-writer](skills/executive-summary-writer/SKILL.md) | Writes the executive summary of a business plan after the rest is done, in one to two pages that state the ask, the customer, the problem, the evidence, the financial headline and the team, with every number checked against the body of the plan. |
| [go-to-market-plan](skills/go-to-market-plan/SKILL.md) | Writes the marketing and sales section of a business plan as a go-to-market plan with a first-customers plan, named channels, a budget, customer acquisition cost and payback per channel, and a funnel worked back from the sales forecast. |
| [investor-one-pager](skills/investor-one-pager/SKILL.md) | Writes a one-page investor summary, also called a company one-pager or teaser, to send before a meeting or with an introduction, covering what the company does, for whom, dated evidence, team, market, the raise and use of funds, with nothing a reader could take as a promise. |
| [lean-canvas-builder](skills/lean-canvas-builder/SKILL.md) | Fills in a lean canvas, the one-page business model for a new startup or product, box by box in order of risk, and tags each box as known, believed or a guess so the riskiest assumption stands out. |
| [lender-ready-business-plan](skills/lender-ready-business-plan/SKILL.md) | Prepares a business plan for a bank loan or other lender, putting repayment first with a monthly cash flow, a loan payment schedule, debt service cover in the base and low case, the owner's stake, security, sources and uses and a document checklist, without promising approval. |
| [market-sizing-calculator](skills/market-sizing-calculator/SKILL.md) | Calculates TAM, SAM and SOM for a business plan or pitch deck with a bottom-up count of real buyers, cross-checked against a top-down figure, every input tied to a cited source or marked as an assumption, and SOM capped by sales capacity. |
| [market-source-finder](skills/market-source-finder/SKILL.md) | Finds, grades and cites the sources behind every market number in a business plan, from official statistics, census and business registers to regulators, company filings and trade bodies, and flags figures that cannot be traced. |
| [operations-and-milestones-plan](skills/operations-and-milestones-plan/SKILL.md) | Writes the operations plan, management team and milestones sections of a business plan, covering how the product is made or delivered, capacity limits, suppliers, premises, systems, hiring dates and a dated milestone table tied to the use of funds and the forecast. |
| [pitch-deck-outline](skills/pitch-deck-outline/SKILL.md) | Outlines a startup pitch deck for investors or partners slide by slide, with one claim per slide written as the headline, the evidence behind it, separate send-ahead and live versions, and the questions the audience is likely to ask. |
| [plan-risk-register](skills/plan-risk-register/SKILL.md) | Writes the risks section of a business plan as a short risk register of the real threats, each scored for likelihood and impact with an early warning sign, a response and an owner, plus a sensitivity table of the forecast assumptions that matter most. |
| [revenue-model-design](skills/revenue-model-design/SKILL.md) | Chooses and documents a business's revenue model and pricing, what is charged for, the pricing unit, a price range from cost floor, alternatives and customer value, payment timing, gross margin per sale and, for subscriptions, payback on the cost to win a customer. |
| [riskiest-assumption-test](skills/riskiest-assumption-test/SKILL.md) | Validates a business idea by turning its shakiest belief into a small, cheap test with a pass mark set before it runs, such as problem interviews, a landing page, a pre-sale or a manual concierge service, and records the result honestly. |
| [sales-forecast-builder](skills/sales-forecast-builder/SKILL.md) | Builds a monthly sales forecast and simple financial projections from drivers the business can observe, such as capacity, visitors, conversion, order size, repeat rate and churn, then rolls them into profit, cash flow and low, base and high cases. |
| [startup-cost-estimate](skills/startup-cost-estimate/SKILL.md) | Lists and prices everything needed to start a business, one-time setup costs, opening stock, deposits, pre-opening running costs, working capital and a contingency, with each line backed by a quote or marked as an estimate, and gives the total funding need. |
| [target-customer-profile](skills/target-customer-profile/SKILL.md) | Defines the target market and ideal customer profile for a business plan as a group that can be counted, found and reached, with user, buyer and payer separated, the trigger that makes them buy, and a first beachhead segment chosen on scored criteria. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I have a business idea. Does it hold together on one page? | [lean-canvas-builder](skills/lean-canvas-builder/SKILL.md) |
| How big is my market, and where do I get numbers I can cite? | [market-sizing-calculator](skills/market-sizing-calculator/SKILL.md) |
| The bank wants a business plan before it will look at my loan. | [lender-ready-business-plan](skills/lender-ready-business-plan/SKILL.md) |
| My forecast just grows 10% every month and nobody believes it. | [sales-forecast-builder](skills/sales-forecast-builder/SKILL.md) |
| How much money do I actually need to open? | [startup-cost-estimate](skills/startup-cost-estimate/SKILL.md) |
| My plan is done. Is it ready to send? | [business-plan-review](skills/business-plan-review/SKILL.md) |

## Who it is for

For first-time founders, small business owners, students and advisers who need a plan that a bank, investor, grant panel or their own team can rely on. You get skills that test the idea before the writing starts, count the market from real buyers with cited sources, build the forecast from drivers instead of growth percentages, shape the plan for its actual reader and review it the way a demanding assessor would. The skills never invent statistics, and they leave sending, signing and applying to you.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the lean-canvas-builder skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What should a business plan include?

Most plans cover the business and its owners, the customer and problem, the product, the market with sources, competition, marketing and sales, operations, team, milestones, risks and a financial plan with startup costs, forecast, cash flow and break-even. The order and depth depend on the reader, and if a bank, funder or programme publishes a template, follow theirs.

### How do you calculate TAM, SAM and SOM?

Count the buyers who fit your segment in the market you can serve now and multiply by what each spends per year on this kind of solution: that is SAM. Repeat for every segment and region you could ever serve to get TAM. SOM is the share of SAM you can win in a stated period, capped by how many customers your sales and delivery can handle, and every input needs a source and year or an assumption label.

### What is a lean canvas?

A lean canvas is a one-page business model with nine boxes: problem, customer segments, unique value proposition, solution, channels, revenue streams, cost structure, key metrics and unfair advantage. It is adapted from the Business Model Canvas and is meant for testing a new idea quickly, so each box should be marked as known, believed or guessed.

### How do I calculate my break-even point?

Subtract the variable cost of one unit from its price to get the contribution per unit, then divide fixed costs for the period by that contribution and round up. For example, fixed costs of 2,850 a month and a contribution of 11 per unit give 260 units a month. Include the owner's pay, and for a cash view add loan repayments.

### How do I make financial projections for a new business?

Build sales from drivers you can check, such as visitors, conversion and order value, or staff, hours and rate, with a ramp-up from opening and a cap at capacity. Turn them into profit and a separate monthly cash flow, then make low, base and high cases by changing the least certain drivers. Have an accountant review the projections before you use them to borrow or raise money.

### What do banks look for in a business plan?

Mainly whether the business can repay the loan from its own cash flow, even if sales come in lower than planned. They also look at how much the owner puts in, the owner's experience and credit history, any security, and how realistic the assumptions are. Each lender sets its own criteria, so ask for its requirements and document list.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/business-plan-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
