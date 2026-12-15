# Design Thinking: how the dashboard was planned

There is no single standard template for Design Thinking, so this document describes how it was understood and applied in this project. Two ideas guided every decision:

- **Human centric:** know who the dashboard is for, and how they take in information.
- **Problem space:** know exactly which problem is being solved. The dashboard is the solution space, and it has to stay tied to that problem. Anything that does not help solve it gets cut.

```mermaid
flowchart LR
    E[1. Empathize<br/>look wide] --> D[2. Define POV<br/>look deep]
    D --> I[3. Ideate]
    I --> P[4. Prototype]
    P --> R[5. Review]
    R -. iterate .-> E
```

---

## 1. Empathize: who is this for?

### 5W1H

| Question | Answer |
|---|---|
| Who reads it? | **Head of Retail Banking / Cards** (main), with the Fraud & Payments Manager |
| What problem does it solve? | Connects card spend, customer groups and risk, to decide which groups to push and which to hold back |
| When and where? | The monthly or quarterly card business review, and when approving offers or credit limits for the next period |
| Why now? | Card spend is flat vs last year. Growth has to come from somewhere, without adding risky debt or payment errors |
| How do they decide? | **Head of Cards:** checks spend and KPIs vs last year → picks groups to push or limit → checks risky debt before approving offers and limits → stops expanding if the risky debt share rises. **Fraud & Payments Manager:** compares error rates and warning signs by channel, card line and merchant category vs last year → picks where to check first → tightens authentication where errors are high |

**If only one stakeholder could be chosen:** the Head of Cards.

**The problem in one sentence:** the Head of Cards needs one report that connects card spend, customer groups and risk, to know *who* growth should come from and avoid growing by adding bad debt.

### Empathy map

| | |
|---|---|
| **Thinks and feels** | Wants more card spend but fears "bad growth": inviting customers with high debt or low credit scores. Not sure which numbers are reliable enough to act on. |
| **Sees** | 2024 spend almost equal to last year. Only a small share of customers actually use the card. Online payments fail more than other channels. |
| **Says** | "Where does growth come from? Who should we invite to use the card more? Where is the risky debt? Which payments fail?" |
| **Pains** | Does not know which customer groups still have room to grow. The data has no bad-debt flag or fraud label, so it is easy to over-conclude. |
| **Gains** | A list of customers to invite, groups to limit, and early warning signs to act on before risk happens. |

**The need, as one verb:** *grow (safely).*

### Key questions

1. Is card spend growing or flat, and where does the money go?
2. Which customer group should be pushed?
3. Where is the risky debt?
4. Which payments fail most, and where should checks start?

### The dataset

4 tables in a star schema: 1 fact (`transactions_data`, 157,224 rows) and 3 dimensions (`users_data` 2,000, `cards_data` 6,146, `mcc_codes` 109), plus a Date table built in Power BI. See [data overview](../src/data/README.md).

---

## 2. Define the point of view: what to measure

### North Star and guardrails

| | North Star 1: Net Card Spend | North Star 2: Debt at Risk % |
|---|---|---|
| **Value it measures** | Total card spend in the period, after refunds. The size of card use, and the source of card fees | Share of debt held by high-risk customers (score < 670 or debt > 3× yearly income) |
| **Success looks like** | Spend grows vs the same period last year, while risky debt and payment errors do not grow | Risky debt share does not rise as spend rises, and customers are not declined for low balance more than last year |
| **Why this metric** | It is in the data, measures card use directly and splits across all four views. Fee revenue is only an estimate, so it is not the main metric | It is the guardrail for growth: about a quarter of customers are high risk and hold roughly a quarter to a third of all debt. The data has no default flag, so this means "looks risky", not "did not pay" |

Error Rate is a second guardrail: every failed payment is lost spend.

### Growth formula

```
Net Card Spend = Purchases − Refunds
Purchases      = Active Customers × Purchases per Customer × Avg Purchase
Spend YoY %    = (Spend − Spend LY) / Spend LY        (same months only)
```

Active customers are flat (about 300 who transact), so growth has to come from **existing customers using the card more**. Purchases per Customer is the lever.

### Four points of view

| # | Point of view | What it shows | Why the stakeholder needs it | Formula breakdown |
|---|---|---|---|---|
| 1 | Business Summary | Spend, transactions, active customers and payment errors vs last year, by month, category, channel and card line | Know if the card business is growing or flat, and where the money goes, before going deeper | Spend by month vs LY; spend by card line (brand × type); Est. Fee Revenue = credit spend × 1.8% + debit/prepaid spend × 0.6% (assumed rates) |
| 2 | Customer Segments | Customers split into 4 groups by card use and risk: Core, Potential, Monitor, Restrict | Pick the group to push and the group to limit, with a contact list | Spend = Σ segment (customers × spend per customer); Spend % of Income; Room to Grow = (median % − customer %) × income |
| 3 | Credit Risk & Liquidity | Credit score distribution, debt by credit tier and debt-to-income, and customers running short of money | Know where risky debt sits and whether customers are short of cash, to adjust limits in time | Debt at Risk = Σ debt in the risky cells of Credit Tier × DTI Band; Insufficient Balance per 1K transactions |
| 4 | Fraud & Payment Risk | Error rate and warning signs (failed authentication, foreign payments, unusual amounts) by channel, card line and category | Know which payments fail and where to check first. These are warning signs, not confirmed fraud | Successful spend = transactions × (1 − error rate) × avg purchase; Warning Signs per 1K = (failed auth + foreign + unusual amount) / transactions × 1,000 |

A fifth page, **Insight & Recommendation**, turns the four views into actions.

### Customer segments

Customers are split on two axes: **how much of their income goes through the bank's card** (vs the median, 17%) and **whether they are high risk**.

| | Low risk | High risk |
|---|---|---|
| **Spend share ≥ median** | Core: keep and reward | Monitor: grow carefully, watch limits |
| **Spend share < median** | Potential: grow | Restrict: limit, credit-builder only |

Share of income is used instead of raw spend because raw spend mostly follows income: a "low spender" was usually just a low earner. Share of income finds customers who earn enough but use the card little. **Potential** is the key group: room to grow that adds no risky debt.

---

## 3. Ideate: what goes on each page

Each page holds three levels of information:

- **Very important (Layer 0):** KPI cards vs last year.
- **Important (Layer 1):** the metric broken down by one dimension.
- **Detail (Layer 2):** the metric broken down by two dimensions.

| | Very important | Important | Detail |
|---|---|---|---|
| **Business Summary** | 6 KPIs vs LY with sparklines: Spend, Transactions, Active Customers, Avg Purchase, Est. Fee Revenue, Error Rate | Is spend growing? (2024 vs LY by month, % YoY, average line) · Where does the money go? (top 10 categories) | How do customers pay? (channel) · Which cards carry the spend? · Performance by card line |
| **Customer Segments** | Who are our customers? (scatter: spend % of income × credit score, coloured by segment) · How big is each segment? | What drives spending? (field parameter) · Where should the offer focus? (by category) | How does each age group pay? · Who can become Core? (Potential customers closest to the Core line) |
| **Credit Risk & Liquidity** | KPIs: Debt at Risk %, high-risk debt, high-risk customers, subprime %, median debt-to-income · Where is the risky debt? (tier × DTI matrix) | Credit score distribution · What makes a customer risky? (field parameter) | Is money stress rising? (vs LY) · Who runs short of money? (by income) |
| **Fraud & Payment Risk** | 6 KPIs vs LY: Error Rate, Failed Auth, Chip Swiped, Foreign, Unusual Amount, Warning Signs / 1K | Are warning signs rising? (this year vs last) · Which channel fails most? | Which cards fail most? (bubble) · Where do errors happen? (error type × channel) · Where do warning signs cluster? |
| **Insight & Recommendation** | Key findings with numbers, each traced to a page | 2 recommendations, each with what to do, why, and what to watch | Evidence from pages 1–4 |

**Every chart title is the question it answers** ("Is spend growing?", "Who can become Core?"). Before presenting, 2–3 key messages are written per page, and each chart is evidence for one of them. A chart that supports no message gets changed or removed.

### What could be missed? (checked per page)

- **Business:** fee revenue is an estimate. 2024 has only 10 months, so it is compared with the same 10 months of 2023. Money Transfer is a transfer, not shopping.
- **Customers:** only about 300 of 2,000 customers transact. High-income groups are small, so read them as a trend only.
- **Credit risk:** no default or late-payment flag. The debt is owed to all lenders, not only Aurora Bank. Customer data has no dates, so these KPIs do not change by year.
- **Fraud:** no fraud label, so losses cannot be measured. A small category with a high rate is a place to check, not proof.
- **Recommendations:** targets are proposals for the stakeholder to approve. ROI is not calculated because there is no cost or interest data.

---

## 4. Prototype and review

Version 1 was built, then every page was reviewed on five criteria and each problem became a fix for version 2.

| Page | Information quality | Chart choice | Layout & colour | Labels | Fix for version 2 |
|---|---|---|---|---|---|
| Business Summary | KPI cards showed the last month only, while the table showed the full year: easy to misread. Fee revenue not marked as an estimate | Spend vs LY by month answers "Is spend growing?" well. A data bar hid the numbers | KPI → trend → mix → detail, one 16:9 page. Red numbers on red sparklines hard to read | Titles as questions (good). No "so what" line | KPIs to YTD, data bars that show numbers, note on estimated fees |
| Customer Segments | Segment numbers correct. Yearly Income showed "€" instead of "$" | Scatter shows the 4 groups but had no legend or split lines. Money Transfer led the offer chart | Segment colours consistent across scatter and table | Raw column names on the scatter axes. Age groups not in age order | Add split lines (median 17%, score 670), rename axes, sort ages, fix currency, drop Money Transfer from the offer chart |
| Credit Risk & Liquidity | Missing risky debt as a share of total | Green background on the biggest debt cells made risky debt look "good". Smoothed lines created fake peaks | Red / orange for Poor / Fair matches risk meaning | "2K" should be 2,000. No note that customer KPIs do not change by year | Neutral matrix colours with red text for risky cells, no smoothing, add % of total debt |
| Fraud & Payment Risk | "Change vs last year" had the wrong sign | Channel chart very clear (online 2.68% vs chip 1.66%). Smoothed line with too many labels | Balanced, no scrolling | Title said "fraud" although the data has no fraud label | Fix the sign, "lower is better" colours, sort the cluster table by warning signs |
| Insight & Recommendation | Empty in version 1 | | | | Write findings with numbers and 2 recommendations |

Design Thinking is a loop: when a page did not answer its question clearly, the work went back to the stakeholder's questions instead of adding more charts.

---

## 5. From insight to recommendation

Each recommendation follows the same shape: **because** (insight) → **the bank should** (action) → **to move** (metric) → **while watching** (guardrail).

**1. Turn Potential customers into Core.** Because spend has been flat and 117 low-risk customers barely use the bank's card, the bank should move them toward Core to grow Net Card Spend, while watching the cost of cashback.
- Start with the 16 customers already at 90%+ of the Core line. Together they need only about $4,109 more spend to become Core.
- Give cashback on the categories they already use most (utilities, groceries, telecom).
- Test it: offer to half of them, compare payments per month with the other half after 3 months.

**2. Improve credit scores and lower online payment errors.** Because a quarter of debt sits with high-risk customers and online payments fail most, the bank should build credit for thin-file customers and fix online failures to lower Debt at Risk % and stop losing spend, while watching fraud and approval rates.
- Offer a secured credit-builder card with lower starting limits to 1-card and low-score customers (45.9% of 1-card customers are high risk).
- Check debt ÷ income before any growth or limit offer.
- Online: warn customers before a payment that would hit a low balance, make authentication easier, and pilot on the online channel first. Matching chip's error rate would mean about 53 fewer failed payments in 2024 YTD.

![Insight & Recommendation](../src/img/05-insight-recommendation.png)
