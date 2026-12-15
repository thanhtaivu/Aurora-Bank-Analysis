# Data

Card transactions of a US retail bank's customers, used for learning purposes. There are 4 Excel workbooks (`.xlsx`), one per table: one fact table and three dimension tables. Each is loaded into Power BI through Power Query with the **Excel Workbook** connector (Get Data → Excel workbook).

| File | Type | Rows | One row is | Key |
|---|---|---|---|---|
| `transactions_data.xlsx` | Fact | 157,224 | A card transaction (01/2022 – 10/2024) | `id` |
| `users_data.xlsx` | Dimension | 2,000 | A customer | `id` |
| `cards_data.xlsx` | Dimension | 6,146 | A card | `id` |
| `mcc_codes.xlsx` | Dimension | 109 | A merchant category code | `mcc_id` |

The files link through `client_id` → `users_data.id`, `card_id` → `cards_data.id` and `mcc` → `mcc_codes.mcc_id`.

## transactions_data (fact)

One row per card transaction.

| Column | Type | Role | Description | Values / notes |
|---|---|---|---|---|
| `id` | Integer | Key | Transaction ID, unique | 8 digits, e.g. 23565628 |
| `date` | DateTime | Date | Time of the transaction, to the minute | 01/2022 – 31/10/2024 |
| `client_id` | Integer | → `users_data.id` | Customer who made the transaction | |
| `card_id` | Integer | → `cards_data.id` | Card used | The card always belongs to the same customer |
| `amount` | Decimal | Measure | Amount in USD. **Negative = refund** | |
| `use_chip` | Text | Category | How the card was used | Chip Transaction, Swipe Transaction, Online Transaction |
| `merchant_id` | Integer | Attribute | Merchant ID (no merchant table) | |
| `merchant_city` | Text | Attribute | Merchant city. Online payments show `ONLINE` | |
| `merchant_state` | Text | Attribute | 2-letter US state. **Foreign payments show the country name**; empty for online | CA, TX, NY … Italy, Mexico |
| `zip` | Text | Attribute | Merchant postcode; empty for online and foreign | |
| `mcc` | Integer | → `mcc_codes.mcc_id` | Merchant category code | 4 digits, e.g. 5411, 5812 |
| `errors` | Text | Category | Errors on the transaction. **Empty = no error**. Several errors are separated by commas | Insufficient Balance, Bad PIN, Technical Glitch, Bad Card Number, Bad CVV, Bad Expiration, Bad Zipcode |

## users_data

One row per customer. 2,000 rows, no nulls, no duplicate IDs.

| Column | Type | Role | Description | Values / notes |
|---|---|---|---|---|
| `id` | Integer | Key | Customer ID | 0 – 1999 |
| `current_age` | Integer | Attribute | Age in years | 18 – 101, average 45.4 |
| `retirement_age` | Integer | Attribute | Planned retirement age | 50 – 79 |
| `birth_year` | Integer | Attribute | Year of birth | 1918 – 2002 |
| `birth_month` | Integer | Attribute | Month of birth | 1 – 12 |
| `gender` | Text | Category | Gender | Female 1,016 · Male 984 |
| `address` | Text | Attribute | Street address | |
| `latitude` | Decimal | Attribute | Home latitude | **45 cells were turned into dates by Excel** |
| `longitude` | Decimal | Attribute | Home longitude | |
| `per_capita_income` | Text with `$` | Measure | Per-capita income of the area (USD / year) | $0 – $163,145 |
| `yearly_income` | Text with `$` | Measure | Customer's yearly income (USD) | $1 – $307,018, average $45,716 |
| `total_debt` | Text with `$` | Measure | Customer's total debt (USD), to all lenders | $0 – $516,263, average $63,710 |
| `credit_score` | Integer | Measure | Credit score | 480 – 850 |
| `num_credit_cards` | Integer | Measure | Cards the customer holds; matches the rows in `cards_data` | 1 – 9 |

## cards_data

One row per card. 6,146 rows, no nulls. Every `client_id` matches `users_data`.

| Column | Type | Role | Description | Values / notes |
|---|---|---|---|---|
| `id` | Integer | Key | Card ID | 0 – 6145 |
| `client_id` | Integer | → `users_data.id` | Card owner | |
| `card_brand` | Text | Category | Card brand | Mastercard 3,209 · Visa 2,326 · Amex 402 · Discover 209 |
| `card_type` | Text | Category | Card type | Debit 3,511 · Credit 2,057 · Debit (Prepaid) 578 |
| `card_number` | Integer | Attribute | Card number (sensitive) | 15 – 16 digits |
| `expires` | Date | Date | Expiry month (stored as the 1st of the month) | 07/1997 – 12/2024 |
| `cvv` | Integer | Attribute | Security code (sensitive) | 617 codes lost their leading zero |
| `has_chip` | Text | Flag | Card has an EMV chip | YES 5,500 · NO 646 |
| `num_cards_issued` | Integer | Measure | Cards issued on the same account | 1, 2 or 3 |
| `credit_limit` | Text with `$` | Measure | Card limit (USD); also set on debit cards | $0 – $151,223, average $14,347 |
| `acct_open_date` | Date | Date | Account opening month | 01/1991 – 02/2020 |
| `year_pin_last_changed` | Integer | Attribute | Year the PIN was last changed | 2002 – 2020 |

## mcc_codes

109 merchant category codes, no duplicates.

| Column | Type | Role | Description | Example |
|---|---|---|---|---|
| `mcc_id` | Integer | Key | Merchant category code | 1711 – 9402 |
| `Description` | Text | Attribute | Category name | 5411 = Grocery Stores, Supermarkets · 4829 = Money Transfer |
