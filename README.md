🏦 HDFC Bank — Deposits vs Target, Loan Portfolio & Branch Performance Dashboard
Power BI-Based Star-Schema Modelling, DAX KPI Analysis, Visualisation & Interactive Reporting Project

"Turn raw banking data into clear insights and smarter decisions."

Author: Gosai Kishal
Project File: pr_3.pbix

📋 Table of Contents
📌 Overview
🎯 Problem Statement
✨ Key Features
🏗️ Project Structure
🔄 Project Workflow
📥 Part A — Dataset & Preparation
📊 Part B — Analysis, Visualisation & Dashboard
🛠️ Tech Stack
📈 Results & Insights
🚀 How to Use
🏆 Advantages
👤 Author
🙏 Acknowledgements
🔗 Project Files
📸 Screenshots
📌 Overview

The HDFC Bank Dashboard is an interactive three-page Microsoft Power BI report built on a synthetic retail-banking dataset. It tracks deposits against targets, the loan portfolio, and branch-level performance across 500 branches, 5 zones and 8 cities.

The report brings deposit growth, target achievement, loan book exposure, EMI collections and transaction activity into one navigable dashboard with drill-down and a "Clear Filter" button.

This project demonstrates how to:

Model banking data in a star schema (dimensions + fact tables).
Write DAX for deposits, targets, achievement %, variance, YoY growth and loan KPIs.
Show Cr-formatted KPI cards for deposits, targets and loan book.
Use drill-down line charts (Year → Quarter → Month).
Build map, treemap, donut, matrix and scorecard visuals.
Add dropdown slicers, page navigation and a Clear All Slicers button.
Write a short Key Insights panel on each page.
🎯 Problem Statement

Objective: Analyse a bank's deposits, loan book and branch transactions to measure performance against targets and communicate findings through an interactive Power BI dashboard.

Task	Skills Tested	Project Implementation
1. Dataset Import	Multi-file CSV loading	7 CSV tables loaded (5 dimension/target tables + 2 fact tables + date)
2. Data Preparation	Power Query	Promoted headers, typed columns, added a date column from DateKey
3. Data Modelling	Star schema, relationships	Facts linked to DimBranch, DimAccount, DimProduct, DimDate
4. DAX Measures	KPI logic	Deposits, targets, achievement %, variance, YoY growth, loan book, EMI, active loans
5. Deposits vs Target	Target tracking	Column chart + KPI cards + branch matrix
6. Loan Portfolio	Portfolio analysis	Treemap, bar, donut, map and EMI trend
7. Branch Performance	Ranking and scorecards	Branch map, hierarchy bar, scorecard matrix, best-branch card
8. Interactivity	Slicers and navigation	Year, Quarter, Month, Zone, Region, Branch, City and Product slicers
✨ Key Features
Feature	Description
💰 Total Deposits (Cr)	Sum of transaction amount, shown in ₹ Cr
🎯 Deposit Target (Cr)	Sum of branch targets, shown in ₹ Cr
📈 Achievement %	Deposits ÷ Target
📊 YoY Deposit Growth	Same-period-last-year comparison
📉 Deposits Trend	Line chart with Year → Quarter → Month drill-down
🆚 Deposits vs Target	Clustered column by month
🥧 Deposits by Product Type	Donut chart
🗺️ Deposits by City	Map
🏠 Total Loan Book (Cr)	Sum of outstanding balance
🔁 EMI Collection (Cr)	Sum of EMI amounts
📋 Active Loans / Total Repayments	Distinct accounts and repayments
🌳 Loan Portfolio by Product	Treemap
🗺️ Loan Exposure by Geography	Map
🏢 Total Branches / Total Transactions / Avg Transaction Value	Branch KPIs
🏆 Best Performing Branch	Top branch by transaction count (DAX TOPN)
📋 Branch Performance Scorecard	Matrix with deposits, target, loan book and achievement %
🔀 Navigation + Clear Filter	Page buttons and Clear All Slicers button
📝 Key Insights panels	Text summary on every page
🏗️ Project Structure
📦 hdfc-bank-dashboard/
│
├── 📄 pr_3.pbix                         ← Main Power BI report
│   ├── Page 1 (Deposits v/s Target)     ← Deposit KPIs, trend, target comparison, map, scorecard
│   ├── Page 2 (Loan Portfolio)          ← Loan book, EMI, active loans, product and geography
│   └── Page 3 (Branch Performance)      ← Branch network, transactions, scorecard
│
├── 📁 Dataset/                          ← Source CSV files (not embedded)
│
└── 📄 README.md                         ← Project documentation
Report Pages
Page	Title on Report	Contents
Page 1	Deposits v/s Target Dashboard	Total Deposits, Deposit Target, Achievement %, YoY growth; deposit trend; deposits vs target; deposits by product; city map; branch scorecard; 8 slicers
Page 2	Loan Portfolio Breakdown	Total Loan Book, Active Loans, Total Repayments, EMI Collection; loan portfolio treemap; outstanding by product; loan distribution donut; EMI trend; loan map; branch table
Page 3	Branch Performance Dashboard	Total Branches, Total Transactions, Avg Transaction Value, Best Branch; transaction trend; branch hierarchy bar; transaction type donut; branch type performance; branch map; scorecard
🔄 Project Workflow
 CSV Source Files
        │
        ▼
 Power Query (headers, types, date key)
        │
        ▼
 Star-Schema Data Model
 (DimBranch · DimAccount · DimProduct · DimDate)
 (FactTransactions · FactLoanRepayments · BranchDepositTargets)
        │
        ▼
 DAX Measures (Measure Table)
        │
        ├──────────────┬───────────────┐
        ▼              ▼               ▼
 Deposits vs Target  Loan Portfolio  Branch Performance
        │              │               │
        └──────────────┴───────┬───────┘
                               ▼
                 Interactive 3-Page Dashboard
📥 Part A — Dataset & Preparation
📝 1. Dataset
Table	Rows	Type	Key Fields
FactTransactions	500,000	Fact	TransactionID, DateKey, AccountID, BranchID, ProductCode, TransactionType, Amount
FactLoanRepayments	150,000	Fact	RepaymentID, DateKey, AccountID, BranchID, ProductCode, EMIAmount, OutstandingBalance
BranchDepositTargets	18,000	Fact	BranchID, Year, Month, DepositTarget
DimAccount	100,000	Dimension	AccountID, BranchID, ProductCode, CustomerName
DimBranch	500	Dimension	BranchID, BranchName, City, Zone, Region
DimProduct	10	Dimension	ProductCode, ProductName
DimDate	1,096	Dimension	Date, Year, Quarter, Month, MonthName
Period covered: 01 Jan 2023 – 31 Dec 2025.
Products: Savings, Current, Salary, Fixed Deposit, Home Loan, Personal Loan, Vehicle Loan, Education Loan, Business Loan (and one more product code).
Transaction types: EMI, ATM, RTGS, NEFT, Withdrawal, UPI, Deposit.
Geography: 500 branches, 5 zones/regions (North, South, East, West, Central), 8 cities.
🧹 2. Data Preparation (Power Query)
Promoted headers on all CSVs.
Changed column types on BranchDepositTargets, DimDate, FactTransactions and FactLoanRepayments.
Added a custom date column (from DateKey) on both fact tables.
Created Target Month Date = DATE(Year, Month, 1) on BranchDepositTargets so targets can join to the date table.
Created Month Year in DimDate and Loan Product (loan products only) in DimProduct.
🔗 3. Data Model Relationships
From	To
FactTransactions[BranchID / AccountID / ProductCode / DateKey]	DimBranch, DimAccount, DimProduct, DimDate
FactLoanRepayments[BranchID / AccountID / ProductCode / DateKey]	DimBranch, DimAccount, DimProduct, DimDate
BranchDepositTargets[BranchID]	DimBranch[BranchID]
BranchDepositTargets[Target Month Date]	DimDate[Date]
DimAccount[BranchID / ProductCode]	DimBranch, DimProduct

All relationships are many-to-one.

📊 Part B — Analysis, Visualisation & Dashboard
💳 4. DAX Measures
Measure	Logic
Total Deposits (Cr)	SUM(Amount) / 10,000,000, formatted as "₹ … Cr"
Deposit Target (Cr)	SUM(DepositTarget) / 10,000,000
Achievement % / Target Achievement %	Deposits ÷ Deposit Target
YoY Deposit Growth	(Current − Same Period Last Year) ÷ Same Period Last Year
Variance (Cr)	Deposits (Cr) − Target (Cr)
Total Loan Book (Cr)	SUM(OutstandingBalance) / 10,000,000
Active Loans	DISTINCTCOUNT(AccountID) on loan repayments
EMI Collection (Cr)	SUM(EMIAmount) / 10,000,000
Total Repayments	DISTINCTCOUNT(RepaymentID)
Total Branches	DISTINCTCOUNT(BranchID)
Total Transactions	DISTINCTCOUNT(TransactionID)
Avg Transaction Value	Total amount ÷ distinct transactions
Best Performing Branch	TOPN(1, branches, transaction count) with CONCATENATEX
📉 5. Charts & Visuals
Page	Visual	Type
1	Deposits Trend (Year > Quarter > Month drill-down)	Line chart
1	Total Deposits v/s Deposit Target	Clustered column
1	Deposits by Product Type	Donut
1	Deposits by City	Map
1	Branch scorecard (Deposits, Target, Variance, Achievement %)	Matrix
2	Loan Portfolio by Product	Treemap
2	Outstanding Loan Amount by Product	Clustered bar
2	Loan distribution by Region	Donut
2	EMI Collection trend	Line chart
2	Loan Exposure by Geography	Map
2	Branch-level loan and EMI table	Matrix
3	Transaction Trend	Line chart
3	Branch hierarchy (by Region)	Clustered bar
3	Transaction Type Distribution	Donut
3	Branch Type Performance	Clustered column
3	Branch Network Performance	Map
3	Branch Performance Scorecard	Matrix
🎚️ 6. Filters & Interactivity
Slicers (dropdown): Year, Quarter, Month, Zone, Region, Branch, City, Product.
Drill-down on the deposit trend (Year → Quarter → Month).
Page navigation buttons on every page.
Clear All Slicers button on every page.
Date stamp: "Date as on: 26-Nov-2026".
🛠️ Tech Stack
Tool / Feature	Purpose
📊 Microsoft Power BI Desktop	Report and dashboard
🧹 Power Query	Cleaning and typing data
🧮 DAX	Banking KPIs, targets, YoY, ranking
🔗 Star Schema	Dimension and fact modelling
🗺️ Map, Treemap, Donut, Matrix	Geographic and portfolio analysis
🎚️ Slicers, Buttons, Drill-down	Interactivity
🎨 Custom layout	Consistent bank-style dashboard
📈 Results & Insights

Calculated from the loaded data with no filters applied (all years, 2023–2025):

Metric	Value
Total transaction amount ("deposits")	₹12,508.72 Cr
Total deposit target	₹49,321.03 Cr
Target achievement	25.36%
Total loan book (outstanding)	₹37,566.79 Cr
EMI collected	₹382.67 Cr
Active loans (distinct accounts)	77,775
Repayments recorded	150,000
Branches	500
Transactions	500,000
Average transaction value	₹2,50,174

Findings shown in the dashboard

Deposits reached about a quarter of the 3-year target, leaving a large gap.
The dashboard text reports deposits up 49.86% year-on-year.
Business Loans (7.56K Cr) and Vehicle Loans (7.54K Cr) lead the loan portfolio.
The North region leads in transaction activity, followed by South and Central.

Things to check before submitting

Typo in Key Insights (Page 1): the text says deposits are ₹12,805.72 Cr and the gap is ₹36,515.31 Cr. The data gives ₹12,508.72 Cr and a gap of ₹36,812.31 Cr (the 25.36% figure already matches 12,508.72).
"Recorded during 2025": with no Year slicer selected, the total covers 2023–2025, and the target (₹49,321 Cr) also covers all three years. Either select 2025 or change the wording.
"Total Deposits" sums every transaction type, including Withdrawal, ATM, EMI, UPI, NEFT and RTGS. If you want true deposits, filter TransactionType = "Deposit", or rename the measure to "Total Transaction Value".
Donut title mismatch (Page 2): "Loan Status Distribution" is built on Region, not loan status.
Duplicate measures: Loan Book Amount (Cr) and Outstanding Loan Amount (Cr) use the same formula, and Total Deposits and Total Deposits (Cr) both exist (one numeric, one text). Fine to keep, but mention it if asked.
Source paths are local. Update them if the CSVs move.
🚀 How to Use
Open pr_3.pbix in Microsoft Power BI Desktop.
If prompted, point Power Query to the folder with the CSV files.
Click Refresh.
Start on Page 1 to review deposits vs target; drill the trend from Year to Month.
Use the Year, Quarter, Zone, Region, Branch, City and Product slicers.
Open Page 2 for the loan portfolio and EMI collections.
Open Page 3 for branch network, transactions and the scorecard.
Click Clear Filter to reset all slicers.
🏆 Advantages
Advantage	Detail
🎯 Target-Driven	Deposits compared directly with targets
🧮 DAX-Rich	Achievement %, variance, YoY and ranking measures
🔗 Clean Star Schema	Easy to extend with new facts or dimensions
🗺️ Geographic View	Maps for deposits, loans and branches
🎚️ Highly Interactive	8 slicers, drill-down, navigation, clear filter
📝 Narrative	Key Insights panel on each page
👤 Author

Gosai Kishal 🎓 Role: Student | Power BI & Data Analysis Enthusiast

🛠️ Skills Demonstrated:

Data Modelling (Star Schema)
DAX Measures
KPI & Target Analysis
Data Visualisation
Interactive Dashboards

"Good dashboards don't just show data — they make the next question easier to ask."

🙏 Acknowledgements
Dataset: Synthetic retail-banking dataset (branches, accounts, transactions, loan repayments, targets). Add the exact source if provided by your institute.
Tool: Microsoft Power BI Desktop.
🔗 Project Files

Access the project explanation video:

📂 https://drive.google.com/file/d/1uqop8iXThaurBJx9q393oLw3F2oXwS3J/view?usp=sharing

📸 Screenshots

Screenshot 1 — Deposits v/s Target !


<img width="518" height="342" alt="page 1" src="https://github.com/user-attachments/assets/04f5455b-9bff-4abd-8a55-0a13aaa778ae" />


Screenshot 2 — Loan Portfolio !

<img width="523" height="352" alt="page 2" src="https://github.com/user-attachments/assets/9eaf63c4-085f-4311-9808-d292b4bf14ff" />

Screenshot 3 — Branch Performance !

<img width="522" height="341" alt="page 3" src="https://github.com/user-attachments/assets/3523272a-8a18-4e42-a7c6-d499099a5a9d" />


Made with ❤️ and ☕

Last updated: 30 November, 2026
