# Databel Customer Churn Analytics (Power BI)

An end-to-end Power BI project that analyses customer churn for **Databel**, a telecom company. The report covers data preparation in Power Query, a simple data model with a dedicated measures table, DAX measures, and an interactive one-page dashboard that shows who churns, why they churn, and how much revenue is lost.

<img width="896" height="631" alt="image" src="https://github.com/user-attachments/assets/d25b0c1b-fd6f-4657-b6f8-514aed7bb8bd" />


---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Questions](#business-questions)
3. [Dataset](#dataset)
4. [Tools](#tools)
5. [Stage 1: Data Cleaning and Preparation (Power Query)](#stage-1-data-cleaning-and-preparation-power-query)
6. [Stage 2: Data Modeling](#stage-2-data-modeling)
7. [Stage 3: DAX Measures](#stage-3-dax-measures)
8. [Stage 4: Dashboard](#stage-4-dashboard)
9. [Key Insights](#key-insights)
10. [Recommendations](#recommendations)
11. [Repository Structure](#repository-structure)
12. [How to Use](#how-to-use)
13. [Author](#author)

---

## Project Overview

Customer churn directly hurts recurring revenue. This project turns a raw customer CSV file into a decision-ready dashboard that helps the business answer:

- How many customers are we losing, and what share of the base is that?
- Why are customers leaving?
- Which customer groups, states and age bands are most at risk?
- How much monthly revenue is lost to churn?

## Business Questions

| # | Question |
|---|----------|
| 1 | What are the overall churn rate and the number of churned and retained customers? |
| 2 | What are the main churn categories and reasons? |
| 3 | Does the number of customer service calls affect churn? |
| 4 | Which states have the highest churn? |
| 5 | How does churn change across age bands? |
| 6 | How much monthly revenue is lost because of churned customers? |

## Dataset

- **Source file:** `Databel - Data.csv`
- **Size:** 6,687 customers and 29 columns
- **Content:** Customer ID, churn label, account length, local and international calls and minutes, customer service calls, data usage and plans, state, gender, age, contract type, payment method, monthly and total charges, churn category and churn reason.

## Tools

- **Power BI Desktop**: Power Query, data model, DAX, report design
- **TMDL view**: used to export and document the model
- **Data source:** CSV file

---

## Stage 1: Data Cleaning and Preparation (Power Query)

The CSV file was loaded into Power Query and prepared with the following applied steps:

| Step | Action | Purpose |
|------|--------|---------|
| 1 | **Source:** load the CSV with `Csv.Document` (comma delimiter, 29 columns, Windows-1252 encoding) | Import the raw file with the correct encoding |
| 2 | **Promoted Headers** | Use the first row as column names |
| 3 | **Changed Type** | Set the correct data type for each column |

**Data types applied**

- **Text:** Customer ID, Churn Label, Intl Active, Intl Plan, Unlimited Data Plan, State, Phone Number, Gender, Under 30, Senior, Group, Device Protection & Online Backup, Contract Type, Payment Method, Churn Category, Churn Reason
- **Whole number:** Account Length (in months), Local Calls, Intl Calls, Extra International Charges, Customer Service Calls, Avg Monthly GB Download, Extra Data Charges, Age, Number of Customers in Group, Monthly Charge, Total Charges
- **Decimal number:** Local Mins, Intl Mins

**Power Query (M) code**

```powerquery
let
    Source = Csv.Document(
        File.Contents("...\Databel - Data.csv"),
        [Delimiter = ",", Columns = 29, Encoding = 1252, QuoteStyle = QuoteStyle.None]
    ),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers", {
        {"Customer ID", type text}, {"Churn Label", type text},
        {"Account Length (in months)", Int64.Type}, {"Local Calls", Int64.Type},
        {"Local Mins", type number}, {"Intl Calls", Int64.Type},
        {"Intl Mins", type number}, {"Intl Active", type text},
        {"Intl Plan", type text}, {"Extra International Charges", Int64.Type},
        {"Customer Service Calls", Int64.Type}, {"Avg Monthly GB Download", Int64.Type},
        {"Unlimited Data Plan", type text}, {"Extra Data Charges", Int64.Type},
        {"State", type text}, {"Phone Number", type text}, {"Gender", type text},
        {"Age", Int64.Type}, {"Under 30", type text}, {"Senior", type text},
        {"Group", type text}, {"Number of Customers in Group", Int64.Type},
        {"Device Protection & Online Backup", type text}, {"Contract Type", type text},
        {"Payment Method", type text}, {"Monthly Charge", Int64.Type},
        {"Total Charges", Int64.Type}, {"Churn Category", type text},
        {"Churn Reason", type text}
    })
in
    #"Changed Type"
```

**Calculated columns added in the model**

```dax
churn number =
IF ( 'Databel - Data'[Churn Label] = "yes", 1, 0 )
```

Converts the churn label into 1 (churned) and 0 (retained), so churn can be summed and averaged.

```dax
Age (bins) =
IF (
    ISBLANK ( 'Databel - Data'[Age] ),
    BLANK (),
    INT ( 'Databel - Data'[Age] / 5 ) * 5
)
```

Groups customers into 5-year age bands (15, 20, 25 ... 85) for the age analysis.

---

## Stage 2: Data Modeling

The model has two tables:

| Table | Role |
|-------|------|
| **Databel - Data** | A single flat customer table that holds all the columns and the two calculated columns |
| **_Measure** | A dedicated table that holds all DAX measures, which keeps the field list organised |

There are no relationships between the two tables, because the measures table only stores measures and does not filter anything.

> Add your screenshot here: `images/data_model.png`
>
> ![Data model](images/data_model.png)

---

## Stage 3: DAX Measures

All measures are stored in the `_Measure` table.

```dax
Total Customer =
COUNTA ( 'Databel - Data'[Customer ID] )

Churned Customer =
SUM ( 'Databel - Data'[churn number] )

Retained Customer =
[Total Customer] - [Churned Customer]

Churn rate =
[Churned Customer] / [Total Customer]

Avg Monthly Charge =
AVERAGE ( 'Databel - Data'[Monthly Charge] )

Total Charge =
SUM ( 'Databel - Data'[Total Charges] )

Monthly Lost =
CALCULATE (
    [Avg Monthly Charge],
    'Databel - Data'[churn number] = 1
) * [Churned Customer]
```

| Measure | Meaning |
|---------|---------|
| Total Customer | Number of customers |
| Churned Customer | Number of customers who left |
| Retained Customer | Customers who stayed |
| Churn rate | Share of customers who left |
| Avg Monthly Charge | Average monthly bill per customer |
| Total Charge | Total amount charged |
| Monthly Lost | Estimated monthly revenue lost: average monthly charge of churned customers multiplied by the number of churned customers |

---

## Stage 4: Dashboard

The one-page report, **Churn Analytics Overview**, gives a view of customer risk, retention and revenue impact.

**Slicers:** State, Contract, Group

**KPI cards**

| KPI | Value |
|-----|-------|
| Total Customer | 6,687 |
| Churned Customer | 1,796 |
| Retained Customer | 4,891 |
| Avg Monthly Charge | $31 |
| Monthly Lost | $66K |
| Churn rate | 26.86% |
| Total Charge | $7M |

**Visuals**

- **Churn rate by Customer Service Calls** (area chart)
- **Churned Customer by Churn Reason** (bar chart)
- **Churn rate by State** (map)
- **Churned Customer by Churn Category** (pie chart)
- **Total Customer and Churn rate by Age (bins)** (column and line combo chart)

> Add your screenshot here: `images/dashboard.png`
>
><img width="896" height="631" alt="image" src="https://github.com/user-attachments/assets/fc4fd667-c4d0-48cd-9184-903037ed8444" />

---

## Key Insights

- **26.86%** of customers churned (1,796 of 6,687).
- **Competitors are the main driver:** the *Competitor* category makes up **44.82%** of churn. The top reasons are *Competitor made better offer* (303) and *Competitor had better devices* (297), followed by *Attitude of support person* (203).
- **Customer service calls are a strong warning sign:** churn rate rises from **8.9%** for customers with 0 calls to **31.3%** at 1 call, **36.6%** at 2 calls, **87.5%** at 3 calls, and almost **100%** at 4 and 5 calls.
- **Age matters:** churn rate is highest in the oldest age bands, while the biggest customer groups are in the 20s to 50s.
- **Revenue impact:** churned customers cost roughly **$66K per month** in lost recurring revenue.

## Recommendations

1. **Competitive offers:** review pricing, data plans and devices against competitors, since most churn is competitor-driven.
2. **Early warning:** flag customers who call customer service 3 or more times and contact them proactively.
3. **Support quality:** train support staff, because attitude of support is a top-three reason for churn.
4. **Targeted retention:** build retention offers for high-churn states and older age groups.

---

## Repository Structure

```text
databel-churn-analytics-powerbi/
├── data/
│   └── Databel - Data.csv
├── images/
│   ├── data_model.png
│   └── dashboard.png
├── powerbi/
│   └── Databel_Churn_Dashboard.pbix
├── docs/
│   └── query_and_dax.txt
└── README.md
```

## How to Use

1. Clone or download this repository.
2. Open `powerbi/Databel_Churn_Dashboard.pbix` in **Power BI Desktop**.
3. If Power BI asks for the data source, go to **Transform data > Data source settings** and point it to `data/Databel - Data.csv`.
4. Click **Refresh** and explore the report with the slicers.

## Author

"mahmoud abdelhamed"
Gmail "melgamasy49@gmail.com
Linkedin"https://www.linkedin.com/in/mahmoud-abd-elhamed-8bb015238/
