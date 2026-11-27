# Gadget Sales Performance Analysis

## Table of Contents
1. [Project Title](#gadget-sales-performance-Analysis)
2. [Project Overview](#project-overview)
3. [Business Objectives](#business-objectives)
4. [Business Questions](#business-questions)
5. [Dataset Description](#dataset-description)
6. [DAX Measures Used](#dax-measures-used)
7. [Tools Used](#tools-used)
8. [Data Cleaning Process](#data-cleaning-process)
9. [KPIs](#kpis)
10. [Visualizations Created](#visualizations-created)
11. [Key Findings](#key-findings)
12. [Business Insights](#business-insights)
13. [Recommendations](#recommendations)
14. [Skills Demonstrated](#skills-demonstrated)
15. [Conclusion](#conclusion)
16. [Author](#author)

---

## Project Overview
This project analyzes gadget sales data (laptops, phones, tablets, monitors, keyboards, mice and headphones) across four regions. I cleaned the raw Excel data, built a star-schema data model in Power BI, and designed an interactive dashboard that tracks revenue, cost, profit and customer performance. The project was completed as part of the TS Academics Power BI assessment.

## Business Objectives
- Track overall sales performance through core KPIs (revenue, cost, profit, customers).
- Identify the most profitable brand and the best-selling product color.
- Understand revenue trends over time and spot the weakest-performing month.
- Determine which customer income segment contributes the most profit.
- Provide data-driven recommendations to improve sales and profitability.

## Business Questions
1. Which brand is the most profitable?
2. Which product color is purchased the most?
3. What is the total yearly revenue?
4. Which month is the worst performing in terms of revenue and customers?
5. Which income level generates the most profit?

## Dataset Description
Source: `Power_BI_project_TSA.xlsx`, containing three related tables.

| Table | Rows | Key Columns |
|---|---|---|
| **Products** | 250 | ProductID, ProductName, Category, Brand, Color, Weight |
| **Customers** | 250 | CustomerID, CustomerName, Region, Age, Gender, IncomeLevel, SignupDate |
| **Sales** | 5,200 | SaleID, ProductID, CustomerID, Quantity, SaleDate, SalesAmount, Unit Cost |

Relationships: `Sales[ProductID] → Products[ProductID]` and `Sales[CustomerID] → Customers[CustomerID]` (many-to-one). Sales cover **January to March 2023**.

## DAX Measures Used
> Calculated columns and measures as used in the report. Confirm the exact formulas against your model before publishing.

```DAX
-- Calculated columns (Sales table)
Revenue = Sales[Quantity] * Sales[SalesAmount]
Cost    = Sales[Quantity] * Sales[Unit Cost]
Profit  = Sales[Revenue] - Sales[Cost]

-- Measures
Total sales.     = SUM(Sales[Revenue])
Total cost.      = SUM(Sales[Cost])
Total Profits.   = SUM(Sales[Profit])
Total customers. = DISTINCTCOUNT(Customers[CustomerID])
```

## Tools Used
- **Microsoft Excel**: source data and initial inspection
- **Power BI Desktop**: Power Query (cleaning), data modeling, DAX, dashboard design
- **GitHub**: project documentation and version control

## Data Cleaning Process
Cleaning was done column by column and table by table in Power Query:

| Table | Issue Found | Fix |
|---|---|---|
| Customers | `Region` had inconsistent text (`" north "` vs `"North"`) | Trimmed whitespace and standardized to proper case |
| Customers | `Gender` had mixed case (`female` vs `Female`) | Standardized to proper case |
| Customers | `SignupDate` stored as text in two formats (`2020-05-01` and `2020/05/01`) | Unified separators and converted to Date type |
| Sales | `SaleDate` stored as text in two formats (`2023-01-01` and `2023/02/15`) | Unified separators and converted to Date type |
| Sales | `Unit Cost` was an Excel formula (70% of `SalesAmount`) | Loaded as a numeric value |
| All | Duplicates, nulls and key integrity | Checked: no duplicate IDs, no blanks, all keys matched |
| All | Data types | Set correct types for IDs, numbers and dates |

**Data quality notes:** Only 4 distinct customer names appear across 250 customer IDs, so `CustomerID` (not name) is used for all customer counts. Some products also have mismatched labels (e.g., a "Laptop" categorized as "Accessories"), so Category was not used for analysis.

## KPIs

| Total Sales | Total Cost | Total Profit | Total Customers |
|:---:|:---:|:---:|:---:|
| **$3.1M** | **$2.2M** | **$931.9K** | **250** |

Overall profit margin: **30%**.

## Visualizations Created
- **KPI cards**: Total sales, cost, profit and customers
- **Bar chart**: Brand by Profit
- **Donut chart**: Color by Total Purchase
- **Column chart**: Income Level by Profit
- **Column chart**: Yearly Revenue
- **Line chart**: Monthly Customers (monthly sales transactions)
- **Slicers**: Region and Brand
- **Insights panel**: Text summary of top takeaways

## Key Findings
Answers to the business questions:

1. **Most profitable brand: Apple**, with $197K profit (about 21% of total), followed by Lenovo and Samsung at $160K each. Dell is lowest at $126K.
2. **Most purchased color: White**, at $410K (39.6%), then Gray at $345K (33.3%) and Black at $280K (27.1%).
3. **Yearly revenue: $3.1M for 2023**, the only year in the data (January 1 to March 10).
4. **Worst performing month: February**, with the lowest customer activity (1,719 against 1,741 in January and 1,740 in March) and the lowest revenue ($1.025M against $1.035M and $1.047M). March has the highest sales, and the gap between months is small, about 2%.
5. **Top income level: Medium**, with $0.35M profit, ahead of High ($0.30M) and Low ($0.28M).

## Business Insights
- Apple's lead comes from higher sales volume, not higher margins, since every product earns the same 30% margin.
- Sales are strongly tied to color, with white and gray making up about 73% of purchases.
- The middle-income segment is the most valuable, and the other two segments are close behind, so demand is fairly broad.
- Revenue remained fairly consistent each month, with only a slight decrease in February.
- The North region generates the highest profit at $289K, while the West generates $193K
## Recommendations
1. **Prioritize Apple** in inventory and marketing, and review Dell's pricing and promotions to lift its performance.
2. **Stock more white and gray products**, and use promotions to improve black color sales.
3. **Target medium-income customers** with tailored bundles, while running value offers to grow the low-income segment.
4. **Run a February campaign** (seasonal discounts or loyalty offers) to avoid the monthly decrease.
5. **Improve margins**, since a flat 30% margin leaves room to adjust pricing or negotiate supplier costs.
6. **Boost West and South** to build sales through regional marketing and investigate what is driving stronger profit in the North.

      

## Skills Demonstrated
- Data cleaning and transformation (Power Query)
- Data modeling (relationships, star schema)
- DAX (calculated columns and measures)
- KPI design and dashboard storytelling
- Data visualization and slicer-based interactivity
- Business insight generation and recommendations
- Documentation (GitHub README)

## Conclusion
The business generated **$3.1M in sales and $931.9K in profit** at a 30% margin. Apple is the top brand, white is the top color, medium-income customers contribute the most profit, and February is the weakest month. Focusing on these segments, while addressing the lower performers, offers the clearest path to growth.

## Author
**Udeme Jackson**
Data Analyst (Entry Level)
[LinkedIn](www.linkedin.com/in/udeme-jackson-0a0887144) | [GitHub](https://github.com/udeme054/Gadget-Sales-Performance-Analysis.git) | [Email](udemejackson2016@gmail.com)

# Project Gallery
![alt text](https://github.com/udeme054/Gadget-Sales-Performance-Analysis/blob/034f0355babb4dcadf88ebd326f7a09bd5d5e062/Gadget%20Sales%20Performance%20Dashboard.png)

