<div align="center">

# Aurora Bank: Card Growth & Risk Analysis

A 5-page Power BI report that shows a bank's card team where spend can grow without adding risky debt or failed payments.

![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?logo=powerbi&logoColor=black)
![Pages](https://img.shields.io/badge/pages-5-2DD4BF)
![Data](https://img.shields.io/badge/data-157K%20transactions-56657A)
![Method](https://img.shields.io/badge/method-Design%20Thinking-22C55E)

**[View the full report (PDF)](report/Aurora_Bank.pdf)**

</div>

---

## Project snapshot

| | |
|---|---|
| **Repository** | `Aurora-Bank-Analysis` |
| **In-report brand** | Aurora Bank |
| **Purpose** | Find where card spend can grow without adding risky debt or failed payments |
| **Stakeholder** | Head of Retail Banking / Cards, with the Fraud & Payments Manager |
| **Report** | Aurora_Bank: Business Summary, Customer Segments, Credit Risk & Liquidity, Fraud & Payment Risk, Insight & Recommendation |
| **Canvas** | 5 report pages, 16:9, custom dark theme |
| **Model** | Star schema: `transactions_data` fact with customer, card, merchant category and Date dimensions |
| **Authoring** | Power BI Desktop, Power Query (M), DAX |
| Dataset | Banking card transactions (4 Excel workbooks), 157,224 transactions (01/2022 – 10/2024), 2,000 customers, 6,146 cards |
| Full report | [Aurora_Bank.pdf](report/Aurora_Bank.pdf) |

## Process

```mermaid
flowchart LR
    A[Raw data<br/>4 Excel workbooks .xlsx] --> B[Load & clean<br/>Power Query]
    B --> C[Star schema<br/>+ Date table]
    C --> D[Measures<br/>DAX]
    D --> E[5 report pages]
    E --> F[Insight &<br/>recommendation]
    F -. review & iterate .-> E
```

### Data cleansing & preparation

- 4 Excel workbooks (`.xlsx`) loaded into Power Query with the Excel Workbook connector (Get Data → Excel workbook), one sheet per table
- Star schema: 1 fact table (transactions), 3 dimensions (customers, cards, merchant categories) and a Date table
- Money stored as text converted to numbers; refunds (negative amounts) kept separate from purchases
- Multiple errors in one cell split into one row per error
- Online and foreign payments identified from the location fields
- Sensitive columns removed (card number, CVV, address)
- Customer fields added: credit tier, debt-to-income band, income band, age group, High Risk flag

### Dashboard design

- Built around one stakeholder (Head of Cards) and one need: grow card spend safely
- One North Star metric (Net Card Spend) with two guardrails (Debt at Risk %, Error Rate)
- 5 pages, each answering one question: summary → customers → credit risk → payment risk → recommendation
- Every page reads top to bottom: KPI cards vs last year → main breakdown → detail
- Chart titles written as questions; shared slicers (Year, Card Type, Channel) and page navigation
- Dark theme with one accent colour; green / amber / red used only for good / watch / bad

Full planning walkthrough: [design thinking](docs/design-thinking.md).

## Dashboard experience

| Page | Question it answers | Contents |
|---|---|---|
| **Business Summary** | Is card spend growing, and where does the money go? | 7 KPI cards vs last year with trend sparklines, monthly spend vs last year, top 10 merchant categories, channel and card-type mix, performance table per card line |
| **Customer Segments** | Which customers have room to grow? | Customer scatter (share of income × credit score) coloured by segment, segment size table, spending drivers, offer focus by category, "Who can become Core?" contact list |
| **Credit Risk & Liquidity** | Where is the risky debt, and are customers short of money? | 7 risk KPIs, credit score distribution, risk drivers, credit tier × debt-to-income matrix, low-balance declines by month and by income |
| **Fraud & Payment Risk** | Which payments fail most, and where are the warning signs? | 7 KPIs vs last year, error rate by card line and channel, error types, warning signs this year vs last, warning-sign table by merchant category |
| **Insight & Recommendation** | What should the bank do? | 8 finding cards with the key numbers, 2 recommendations with what to do and why |

**Navigation and filters.** A header bar on every page holds the page buttons. Pages 1–4 also share three slicers: **Year**, **Card Type** and **Channel**. Every KPI card shows the current value, last year's value and the change, so each number has context. Some charts have their own dropdown to change the view: *What drives spending?* and *What makes a customer risky?* switch the breakdown (income band, age group, credit tier and more), and *Where should the offer focus?* switches the customer segment.

<details>
<summary>Screenshots of all pages</summary>

| | |
|---|---|
| ![Business Summary](src/img/01-business-summary.png) | ![Customer Segments](src/img/02-customer-segments.png) |
| **Business Summary** | **Customer Segments** |
| ![Credit Risk & Liquidity](src/img/03-credit-risk-liquidity.png) | ![Fraud & Payment Risk](src/img/04-fraud-payment-risk.png) |
| **Credit Risk & Liquidity** | **Fraud & Payment Risk** |
| ![Insight & Recommendation](src/img/05-insight-recommendation.png) | |
| **Insight & Recommendation** | |

</details>

## Key findings

- **Spend is flat:** 2024 YTD is about the same as the same months of 2023, and the active customer base is flat (about 300).
- **The room to grow is low-risk:** 117 *Potential* customers put 11.6% of their income on the card vs 26.7% for Core customers, with similar credit scores.
- **A quarter of debt is risky:** about 25% of debt sits with high-risk customers. Customers with one card are the riskiest group.
- **Online payments fail most:** 2.68% vs 1.66% for chip.

**Recommendations:** Transform Potential customers to Core with cashback on the categories they already use, tested on half of them first, and offer a credit-builder card to 1-card and low-score customers and reduce online payment failures.

## Get started

### Just view the report

Open [`report/Aurora_Bank.pdf`](report/Aurora_Bank.pdf) in a browser. No software needed.

### Open it in Power BI

1. Clone the repository:

   ```bash
   git clone https://github.com/thanhtaivu/Aurora-Bank-Analysis.git
   cd Aurora-Bank-Analysis
   ```

   Or click **Code → Download ZIP** on GitHub and unzip it.

2. Open `report/Aurora_Bank.pbix` in Power BI Desktop. The data is already loaded inside the file, so the report works straight away.
3. Use the Year, Card Type and Channel slicers at the top, and the buttons to move between pages.

## Project structure

```
Aurora-Bank-Analysis/
├── README.md                      # Project overview (this file)
├── docs/
│   └── design-thinking.md         # How the dashboard was planned, step by step
├── report/
│   ├── Aurora_Bank.pbix           # Power BI report (open in Power BI Desktop)
│   └── Aurora_Bank.pdf            # PDF export of all 5 pages
└── src/
    ├── data/
    │   ├── README.md              # What is in each data file
    │   ├── transactions_data.xlsx # Fact: card transactions, 01/2022 – 10/2024
    │   ├── users_data.xlsx        # Dimension: customers
    │   ├── cards_data.xlsx        # Dimension: cards
    │   └── mcc_codes.xlsx         # Dimension: merchant category codes
    ├── img/                       # Page screenshots used in this README
    └── theme/
        └── aurora-dark-theme.json # Custom dark report theme
```

---

[Thanh Tai Vu](https://github.com/thanhtaivu)
