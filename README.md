# 📱 Vodafone Cash: Is Cashback Costing More Than It Earns? | Excel Dashboard

<p align="center">
  <b>Digital Wallet Profitability, Transaction Behaviour & Cashback Policy Simulation in Microsoft Excel</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Microsoft Excel" />
  <img src="https://img.shields.io/badge/Power_Pivot-Data_Model-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power Pivot" />
  <img src="https://img.shields.io/badge/DAX-Measures-4472C4?style=for-the-badge" alt="DAX" />
  <img src="https://img.shields.io/badge/What--If-Policy_Simulator-C8102E?style=for-the-badge" alt="What-If Analysis" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

---

## What this answers

- Whether cashback costs the wallet more than fees earn: EGP 24.79M of product value earned EGP 125.9K in fees and paid out EGP 253.3K in cashback, a net **-EGP 127.3K**, and 76% of the 5,000 transactions lose money.
- Where the money moves: Android carries 60.7% of paid value, Urban 69.6%, Bank Transfer the largest payment method at EGP 5.19M, and all 20 product categories sit between 4.1% and 5.9% of revenue, so no single category carries the book.
- What a different cashback policy saves: at a 2% rate, an EGP 50 cap, a 70% fee share and cashback blocked on failed payments, cashback falls from EGP 253.3K to EGP 79.1K, a saving of EGP 174.2K.

## Data

> **Data:** the dataset in this repository is a training dataset, not real Vodafone Egypt data. The figures in this README and in the workbook are illustrative and do not represent actual Vodafone financial or operational performance. This project is not affiliated with, endorsed by, or sponsored by Vodafone.

### 📊 Dataset Snapshot

One transaction table of 5,000 records covering 12 months of digital wallet activity in Egypt, one row per transaction with its user, merchant, product, payment method, device and location.

| Area | Dataset observation |
| :--- | :--- |
| **Period** | 19 Aug 2023 to 18 Aug 2024, one full year |
| **Transactions** | 5,000 records, of which 4,755 successful, 146 failed and 99 pending |
| **Users** | 3,932 unique users, 1.27 transactions and EGP 6,272 paid per user on average |
| **Merchants** | 97 merchant names across 987 merchant ids |
| **Catalogue** | 20 product categories and 100 distinct products |
| **Product value** | EGP 24,787,513.61 |
| **Paid amount** | EGP 24,660,164.07 after fees and cashback, EGP 4,932 per transaction |
| **Fees earned** | EGP 125,944.37, a 0.51% fee ratio on product value |
| **Cashback paid** | EGP 253,293.91, a 1.02% cashback ratio on product value |
| **Net revenue** | **-EGP 127,349.54** |
| **Loyalty points** | 2,493,952 issued, 499 per transaction on average |

*All amounts are in Egyptian pounds, the currency of the workbook. The dataset gives no currency column of its own.*

### 🏗️ Data Model

The workbook uses **Power Pivot** with a star schema around one fact table, plus four single-value tables that drive the What-If page:

- **Fact table**
  - `fact_digital_wallet` (5,000 rows): keys for user, product, merchant, payment method, device, location and transaction status, plus `transaction_date`, `product_amount`, `transaction_fee`, `cashback`, `paid_amount`, `loyalty_points`, the calculated `amount_band` column and the cashback coverage and non-positive-payment flags used by the Problem page.
- **Dimension tables**
  - `dim_user`: `user_key`, `user_id`, `count_users`.
  - `dim_merchant`: `merchant_key`, `merchant_name`.
  - `dim_product`: `product_key`, `product_category`, `product_name`.
  - `dim_payment_method`: `payment_method_key`, `payment_method`.
  - `dim_device_type`: `device_type_key`, `device_type`.
  - `dim_location`: `location_key`, `location`.
  - `dim_transaction_status`: `transaction_status_key`, `transaction_status`.
  - `dim_date`: calendar table with year, month, month number, month name and day-of-week fields.
- **What-If parameter tables**
  - `cashback_rate`, `cashback_cap`, `fee_share` and `block_failed`, each a single value that the Policy Simulator on the What-If page reads through a slicer.

### 🗂️ Workbook Layout

`Vodafone Cash.xlsm` holds the dashboards, the pivot layer and the model. `Data/digital_wallet_transactions.xlsx` holds the source table that feeds them:

| Sheet group | What it holds |
| :--- | :--- |
| `Home`, `Main Dashboard`, `Category & Product Dashboard`, `User & Merchant Dashboard`, `Method & D.Type Dashboards`, `Analytics1 Dashboard`, `Analytics2 Dashboard` | The dashboard pages: navigation, KPIs, charts and slicers |
| `digital_wallet_transactions` | The raw 5,000-row transaction table |
| `Main Pivot Tables`, `Category & Product Pivot Tables`, `User & Merchant Pivot Tables`, `Method & D.Type Pivot Tables`, `Analytics1 Pivot Tables`, `Analytics2 Pivot Tables` | The PivotTables and helper ranges each dashboard reads, inside `Vodafone Cash.xlsm` |

## Getting Started

1. Open `Vodafone Cash.xlsm` in Microsoft Excel 2019 or Microsoft 365 with macros and data connections enabled. The workbook uses Power Pivot, so Excel for the web will not open the model.
2. The source data is `Data/digital_wallet_transactions.xlsx`, sheet `digital_wallet_transactions`. If Excel asks for the source location, point it at the `Data/` folder and refresh the pivot tables and the data model.
3. `Dashboard Previews/` holds a screenshot of every page, so the report can be followed without opening the workbook.
4. On the What-If page, pick one value per parameter (cashback rate, cashback cap, fee share, block cashback on failed payments) and read the savings, the monthly cashback against fees, and the cashback by amount band.

What is in the repository: the macro-enabled workbook, the `Data/` workbook, the `Dashboard Previews/` screenshots, the `Assets/` logo and cover images used in the report, the README and the licence.

### 📁 Repository Structure

```text
Vodafone-Cash-Dashboard/
├── Dashboard Previews/
│   ├── Home Page.png
│   ├── Problem Page.png
│   ├── 1- Overview Page.png
│   ├── 2- Overview Page.png
│   ├── What-If Page.png
│   └── Model.png
├── Assets/
│   ├── Vodafone Cash Logo.png
│   ├── Dark Home.jpg
│   └── Light Home.jpg
├── Data/
│   └── digital_wallet_transactions.xlsx
├── Vodafone Cash.xlsm
├── LICENSE
└── README.md
```

### 🛠️ Tools & Technologies

- **Microsoft Excel:** dashboard layout, conditional formatting, KPI cards and the light and dark themes.
- **Power Pivot:** star schema model, relationships and the single-value What-If tables.
- **DAX:** measures for paid amount, fees, cashback, net revenue, cashback coverage, ratios and the simulated cashback.
- **PivotTables and PivotCharts:** the aggregation layer behind every visual.
- **Slicers and timelines:** device, location, payment method and transaction status filters on the Overview page.
- **What-If parameters:** the four policy inputs that reprice cashback across the whole year.

## Dashboard Preview

### 1. Home Page
<p align="center">
  <img src="./Dashboard%20Previews/Home%20Page.png" alt="Vodafone Cash: Is Cashback Costing More Than It Earns, home page" width="95%">
</p>

The landing page states the question, shows the three headline numbers (EGP 24.66M paid, EGP 253.3K cashback, -EGP 127.3K net revenue) and routes to the Overview, Problem and What-If pages.

### 2. Overview, Page 1
<p align="center">
  <img src="./Dashboard%20Previews/1-%20Overview%20Page.png" alt="Vodafone Cash: overview page in light mode" width="95%">
</p>

Transaction count, users, paid amount and average transaction, the monthly paid amount line, device share, paid amount by location and by payment method, with the filter panel on the left.

### 3. Overview, Page 2 (dark mode)
<p align="center">
  <img src="./Dashboard%20Previews/2-%20Overview%20Page.png" alt="Vodafone Cash: overview page in dark mode" width="95%">
</p>

The same Overview page in the workbook's dark theme. The theme switch sits in the header on every page.

### 4. The Problem
<p align="center">
  <img src="./Dashboard%20Previews/Problem%20Page.png" alt="Vodafone Cash: the problem page" width="95%">
</p>

Five KPI cards (product, fees earned, cashback paid, paid amount, net revenue), the fees to cashback to net bridge, the 76% losing-transaction share, the status split, net revenue as a share of amount by band, and average cashback against average fee.

### 5. What-If, Policy Simulator
<p align="center">
  <img src="./Dashboard%20Previews/What-If%20Page.png" alt="Vodafone Cash: what-if policy simulator" width="95%">
</p>

Current cashback, new cashback, savings and the cashback to fee ratio, then monthly cashback against fees under the new policy and cashback by amount band, current against new.

### 6. Data Model
<p align="center">
  <img src="./Dashboard%20Previews/Model.png" alt="Vodafone Cash: Power Pivot data model" width="95%">
</p>

`fact_digital_wallet` joined to the eight dimensions, with the four What-If tables on the right.

## Analysis

### 📌 Executive Overview

The **Vodafone Cash digital wallet dashboard** follows one year of wallet activity (5,000 transactions from 3,932 users between August 2023 and August 2024) and asks a single commercial question: does the cashback programme earn its keep?

On this data it does not. The wallet took EGP 125.9K in fees and gave back EGP 253.3K in cashback, so the programme runs at **-EGP 127.3K**, and 3,798 of the 5,000 transactions (76.0%) paid out more cashback than the fee they earned. Cashback averages EGP 50.66 against an average fee of EGP 25.19, so cashback is 201% of fee income.

### 📊 Core KPIs

| Metric | Value | What it means |
| :--- | :---: | :--- |
| **Transactions** | **5,000** | One year of wallet activity |
| **Unique users** | **3,932** | 1.27 transactions per user |
| **Product value** | **EGP 24.79M** | Value of goods and services paid through the wallet |
| **Paid amount** | **EGP 24.66M** | What left the wallet after fees and cashback, EGP 4,932 per transaction |
| **Fees earned** | **EGP 125.9K** | 0.51% of product value |
| **Cashback paid** | **EGP 253.3K** | 1.02% of product value, 201% of fees |
| **Net revenue** | **-EGP 127.3K** | Fees minus cashback, -0.51% of product value |
| **Losing transactions** | **3,798 (76.0%)** | Cashback higher than the fee on the same transaction |
| **Successful transactions** | **4,755 (95.1%)** | 146 failed and 99 pending in the data |
| **Cashback on non-successful payments** | **EGP 11.8K** | Paid on failed and pending transactions that earned only EGP 6.0K in fees |

### 📉 Net Revenue by Amount Band

Small tickets lose the most in percentage terms, because the fee barely covers the cashback:

| Amount band (EGP) | Transactions | Product value (EGP) | Fees (EGP) | Cashback (EGP) | Net (EGP) | Net as % of amount |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **0 to 1K** | 494 | 245,655.95 | 12,499.50 | 24,800.89 | -12,301.39 | **-5.01%** |
| **1K to 2.5K** | 782 | 1,363,931.99 | 19,111.85 | 39,537.71 | -20,425.86 | **-1.50%** |
| **2.5K to 5K** | 1,252 | 4,662,728.50 | 32,028.88 | 62,845.22 | -30,816.34 | **-0.66%** |
| **5K to 7.5K** | 1,251 | 7,828,599.96 | 31,423.41 | 63,229.18 | -31,805.77 | **-0.41%** |
| **7.5K to 10K** | 1,221 | 10,686,597.21 | 30,880.73 | 62,880.91 | -32,000.18 | **-0.30%** |
| **Total** | **5,000** | **24,787,513.61** | **125,944.37** | **253,293.91** | **-127,349.54** | **-0.51%** |

### 🛒 Category Performance

Revenue is spread almost evenly across the 20 categories. The top category is only 5.9% of paid value and the smallest is 4.1%, so the loss is a policy outcome rather than a mix problem:

| Category | Transactions | Users | Paid amount (EGP) | Share |
| :--- | :---: | :---: | :---: | :---: |
| **Streaming Service** | 299 | 295 | 1,454,863.45 | **5.90%** |
| **Water Bill** | 273 | 271 | 1,393,430.57 | 5.65% |
| **Gas Bill** | 250 | 247 | 1,355,831.55 | 5.50% |
| **Education Fee** | 286 | 283 | 1,342,392.08 | 5.44% |
| **Movie Ticket** | 272 | 270 | 1,329,755.49 | 5.39% |
| **Hotel Booking** | 274 | 268 | 1,312,839.55 | 5.32% |
| **Food Delivery** | 259 | 259 | 1,310,114.57 | 5.31% |
| **Taxi Fare** | 256 | 253 | 1,299,937.06 | 5.27% |
| **Rent Payment** | 251 | 247 | 1,251,552.50 | 5.08% |
| **Internet Bill** | 233 | 228 | 1,241,431.18 | 5.03% |
| *Remaining 10 categories* | 2,347 | 2,097 | 11,368,016.07 | 46.1% |
| **Total** | **5,000** | **3,932 unique** | **24,660,164.07** | **100%** |

*Utilities, bills and subscriptions (water, gas, electricity, internet, rent, loan repayment, insurance and streaming) are 2,028 transactions and EGP 10.17M, 41.2% of paid value, which is the low-fee, high-cashback kind of traffic.*

### 💳 Channel, Device and Geography

| Dimension | Segment | Transactions | Users | Paid amount (EGP) | Share |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Payment method** | Bank Transfer | 1,045 | 982 | 5,191,536.36 | 21.05% |
| | Debit Card | 1,022 | 983 | 5,133,610.08 | 20.82% |
| | UPI | 999 | 956 | 4,872,313.25 | 19.76% |
| | Credit Card | 992 | 951 | 4,863,563.03 | 19.72% |
| | Wallet Balance | 942 | 902 | 4,599,141.35 | 18.65% |
| **Device** | Android | 2,995 | 2,588 | 14,962,297.69 | 60.67% |
| | iOS | 1,526 | 1,414 | 7,355,828.91 | 29.83% |
| | Web | 479 | 466 | 2,342,037.47 | 9.50% |
| **Location** | Urban | 3,485 | 2,928 | 17,159,632.86 | 69.58% |
| | Suburban | 1,017 | 963 | 4,988,364.99 | 20.23% |
| | Rural | 498 | 485 | 2,512,166.22 | 10.19% |

### 📅 Monthly Activity

Paid amount is flat through the year: between EGP 1.94M and EGP 2.19M every full month, with the July 2024 peak at EGP 2.19M. August 2023 (EGP 0.80M) and August 2024 (EGP 1.31M) are partial months at the two ends of the window. Volume is steady, so the loss is not a seasonal spike.

### 💡 Key Insights

1. **Cashback is 2x fee income.** EGP 253.3K paid against EGP 125.9K earned, a 201% coverage ratio and a net -EGP 127.3K on EGP 24.66M of paid value.
2. **76% of transactions lose money on their own terms.** On 3,798 of 5,000 transactions the cashback exceeded the fee, so the programme is underwater at the transaction level, not just in aggregate.
3. **Small tickets are the worst offenders.** The 0 to 1K band loses 5.01% of its amount while the 7.5K to 10K band loses 0.30%, because the flat cashback on a small payment dwarfs the percentage fee.
4. **Failed payments still earn cashback.** Failed and pending transactions received EGP 11.8K in cashback against EGP 6.0K in fees, a -EGP 5.8K loss on traffic that produced no completed payment.
5. **The base is wide but shallow.** 3,932 users made 5,000 transactions in a year, 1.27 each, so cashback is buying little repeat usage for what it costs.
6. **The fix is policy, not mix.** With no category above 5.9% and no payment method above 21%, the same book becomes profitable when the cashback rules change.

### 🎛️ The What-If Policy Simulator

The What-If page reprices the whole year from four parameters: cashback rate, cashback cap, fee share (the maximum share of the fee that cashback may consume) and whether failed payments earn cashback. The new cashback on a transaction is the smallest of the rate times the amount, the cap, and the fee share times the fee.

With the settings in the screenshot (2% rate, EGP 50 cap, 70% fee share, cashback blocked on failed payments):

| Metric | Current policy | Simulated policy |
| :--- | :---: | :---: |
| **Cashback paid** | EGP 253.3K | **EGP 79.1K** |
| **Saving** | | **EGP 174.2K** |
| **Cashback as % of fees** | 201% | **63%** |
| **Net revenue** | -EGP 127.3K | **about +EGP 47K** |

The saving is 69% of the current cashback cost, and it turns the programme from a 127.3K loss into roughly 47K of net revenue on the same transactions. The simulation is arithmetic on the supplied data, not a forecast of customer behaviour: it does not model users leaving because the cashback changed.

### 📐 Measure Logic

| Measure | Definition | Value on this data |
| :--- | :--- | :---: |
| Paid amount | Product amount plus fee minus cashback | EGP 24,660,164.07 |
| Fees earned | Sum of transaction fee | EGP 125,944.37 |
| Cashback paid | Sum of cashback | EGP 253,293.91 |
| Net revenue | Fees earned minus cashback paid | -EGP 127,349.54 |
| Fee ratio | Fees earned divided by product value | 0.51% |
| Cashback ratio | Cashback paid divided by product value | 1.02% |
| Cashback coverage | Cashback paid divided by fees earned | 201% |
| Losing transactions | Transactions where cashback exceeds fee, as a share of all transactions | 3,798 of 5,000 (76.0%) |
| Amount band | Calculated column: 0 to 1K, 1K to 2.5K, 2.5K to 5K, 5K to 7.5K, 7.5K to 10K | covers all 5,000 rows |
| New cashback | Minimum of rate times amount, cap, and fee share times fee; zero on failed and pending rows when the block is on | EGP 79.1K at 2%, 50, 70% |

## Notes and limitations

- Every figure in this README is computed from the training dataset in `Data/`. Treat the numbers as an illustration of the analysis, not as a report on a real wallet.
- The Problem page's **Failed** card reads 245, which is the 146 failed plus the 99 pending transactions. The data keeps the two statuses apart, and this README reports them separately.
- `merchant_id` is more granular than `merchant_name` (987 ids against 97 names), so merchant counts should be read at the name level.
- The What-If page is a repricing of the same transactions under a different rule set. It does not model churn, fraud, or the cost of running the programme.
- The screenshots in `Dashboard Previews/` are static. Interactivity (slicers, the theme switch, the policy parameters) needs the `.xlsm` file opened in Excel.

### 📜 License & Author

- **Author:** Kerelos Nakhla ([GitHub Profile](https://github.com/Kerelos-Nakhla) • [Portfolio](https://kerelos-nakhla.github.io/Portfolio/))
- **License:** MIT License. See [LICENSE](./LICENSE) for details.
