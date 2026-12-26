# UPI Transaction Dashboard (Power BI)

An interactive Power BI dashboard that analyses **250,000 UPI transactions from 2024**: payment mix, customer behaviour, success and failure patterns, bank-to-bank flows and fraud.

![Dashboard demo](images/dashboard-demo.gif)

## Highlights

| Metric | Value |
|---|---|
| Transactions | 250,000 |
| Total value | ₹327.9M (₹327,939,009) |
| Average ticket size | ₹1,312 (median ₹629) |
| Success rate | 95.05% (12,376 failed) |
| Fraud rate | 0.19% (480 transactions, ₹720K) |
| Cross-bank transactions | 85.5% |

## Dashboard pages

### 1. Overview
KPI cards, payment type mix, spend by category, monthly trend and top states by value. Slicers for state, transaction type, month and age group.

![Overview](images/overview.png)

### 2. Customers
Transaction preferences and spending patterns by age group, sender × receiver age matrix, device split, weekday vs weekend, and a day-by-hour activity heatmap.

![Customers](images/customers.png)

### 3. Performance
Failed transactions and failure rate by bank, device, network and hour, a bank performance summary (sent, received, net flow) and an interbank volume matrix.

![Performance](images/performance.png)

### 4. Fraud
Fraud counts, rate and value, fraud by amount range, time of day, state and payment type, with a transaction-level detail table.

![Fraud](images/fraud.png)

### 5. State Detail (drill-through)
Right-click a state on any page to open a state-level view of volume, value, success rate and fraud compared with the national average.

![State Detail](images/state-detail.png) 

## What the data shows

- **P2P is the largest payment type** (about 45% of transactions), followed by P2M (35%), bill payments (15%) and recharges (5%).
- **Shopping, grocery and utilities lead spend by category**, and **Maharashtra and Uttar Pradesh** are the top states by value.
- **Activity peaks in the evening**, with the busiest hour around 7 PM across all days of the week.
- **Android accounts for about 75% of transactions**, iOS about 20% and web about 5%.
- **Failures are spread evenly** (around 5%) across banks, devices, networks and hours, so no single factor stands out.
- **Fraud is rare (0.19%)** and spread thinly across states, payment types and amount ranges. Differences between segments are small, so they should be read cautiously.

## Data model

A star schema with one fact table and ten dimension tables.

`Fact_UPI` sits in the centre, and each dimension connects to it one-to-many (single direction).

| Table | Grain | Key columns |
|---|---|---|
| `Fact_UPI` | One row per transaction | Keys to every dimension, `Amount`, `TransactionStatus`, `IsFailed`, `FraudFlag`, `IsCrossBank` |
| `Dim_Date` | One row per day of 2024 | Year, Quarter, Month, Week, Day name, `IsWeekend` |
| `Dim_Time` | One row per hour | Hour label, time bucket, `IsPeakHour` |
| `Dim_Bank` / `Dim_ReceiverBank` | One row per bank | Bank name, type (Public / Private) |
| `Dim_State` | One row per sender state | Region, zone, latitude, longitude |
| `Dim_TransactionType` | P2P, P2M, Bill Payment, Recharge | Type group |
| `Dim_Category` | Merchant category | Group (Essentials / Lifestyle / Other) |
| `Dim_AgeGroup` / `Dim_ReceiverAgeGroup` | Age band | Generation, life stage, sort order |
| `Dim_Device`, `Dim_Network` | Device and network type | Platform family, speed tier |
| `Dim_AmountBand` | Amount range | Min, max, sort order |

Sender and receiver bank and age group each have their own dimension, so sender × receiver matrices work without inactive relationships.

![Data model](images/data-model.png)

## Key DAX measures

```DAX
Total Transactions = COUNTROWS(Fact_UPI)
Total Value        = SUM(Fact_UPI[Amount])
Avg Ticket Size    = DIVIDE([Total Value], [Total Transactions])
Success Rate %     = DIVIDE(CALCULATE([Total Transactions], Fact_UPI[TransactionStatus] = "SUCCESS"), [Total Transactions])
Failure Rate %     = DIVIDE(SUM(Fact_UPI[IsFailed]), [Total Transactions])
Fraud Rate %       = DIVIDE(SUM(Fact_UPI[FraudFlag]), [Total Transactions])
Cross-Bank Txn %   = DIVIDE(SUM(Fact_UPI[IsCrossBank]), [Total Transactions])

MoM Growth % =
IF(HASONE(Dim_Date[MonthNo]),
   DIVIDE([Total Value] - [Value LM], [Value LM]),
   BLANK())

Received Value =
CALCULATE([Total Value], USERELATIONSHIP(Fact_UPI[ReceiverBankKey], Dim_Bank[BankKey]))
```



## Dataset

- **File:** `upi_transactions_2024.csv`, 250,000 rows, 17 columns, no missing values, covering 1 Jan to 30 Dec 2024.
- **Columns:** transaction id, timestamp, transaction type, merchant category, amount (INR), transaction status, sender and receiver age group, sender state, sender and receiver bank, device type, network type, fraud flag, hour of day, day of week, is weekend.
- **Source:** [add the link to where you downloaded the dataset]
- **Limitation:** only the sender's state is recorded, so geographic analysis covers where payments came from, not where they went.

## Repository structure

```
upi-transaction-dashboard/
├── README.md
├── UPI_Dashboard.pbix
└── images/
    ├── dashboard-demo.gif
    ├── overview.png
    ├── customers.png
    ├── performance.png
    ├── fraud.png
    └── data-model.png
```

## How to open it

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download or clone this repository.
3. Open `UPI_Dashboard.pbix`.
4. If the data does not load, go to **Home → Transform data → Data source settings → Change Source** and point each query to the matching file in the `data/` folder, then click **Refresh**.

## Tools used

Power BI Desktop, Power Query (M), DAX, star-schema data modelling.

## Author

**Ashutosh Rastogi**
[GitHub](https://github.com/rastogiashutosh3-hue) · [LinkedIn](https://www.linkedin.com/in/ashutosh-rastogi-199b15227)
