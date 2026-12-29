# Sales Performance & Business Insights Dashboard

## Project Overview

This project is an interactive Sales Analytics Dashboard developed using Power BI. The main objective is to analyze business performance through sales, profit, products, geographical regions, and customer data.

I used the AdventureWorks dataset from Maven Analytics and developed a four-page dashboard to explore different aspects of business performance through interactive visualizations.

## Tools and Technologies

- Power BI – Dashboard development and data visualization
- Power Query – Data cleaning and transformation
- AdventureWorks Dataset – Data source

## Data Preparation Using Power Query

Before developing the dashboard, I prepared the dataset using Power Query in Power BI. I organized the queries, renamed tables, changed data types, removed unnecessary columns, and created additional columns for analysis.

1. Query Organization

I renamed the original queries to make the tables easier to identify and manage:

- Product Lookup
- Territory Lookup
- Product Category Lookup
- Product Subcategory Lookup
- Customer Lookup
- Calendar Lookup
- Sales Data
- Return Data
- Measure Table

2. Product Lookup

The following transformations were performed:

- Changed column data types.
- Converted the Product Cost column to USD currency format.
- Removed the unnecessary Product Size column.
- Used delimiter-based extraction on Product SKU to create a separate SKU column.
- Renamed the extracted column to SKU Type.
- Applied row filtering.
- Replaced zero values with the required replacement value.
- Applied a multiplication calculation to Product Price using 0.9 to create a price adjustment.
- Set the appropriate currency format and renamed the resulting column.

3. Territory Lookup

- Applied row filtering to prepare the Territory Lookup table.

4. Product Category Lookup

- Used the original Product Category Lookup table without additional transformations.

5. Product Subcategory Lookup

- Promoted the first row as column headers.
- Changed Product Category Key to Whole Number (Int64).
- Changed Subcategory Name to Text.

6. Customer Lookup

The Customer Lookup table involved several data preparation steps:

- Promoted the first row as column headers.
- Changed the appropriate column data types for customer information.
- Removed errors from the Customer Key column.
- Filtered out invalid and null customer keys.
- Applied Capitalize Each Word formatting to relevant text columns.
- Created a Full Name column.
- Duplicated the Email Address column for additional text extraction.
- Renamed the duplicated column for domain-related processing.
- Used delimiter-based text extraction with the "@" symbol.
- Replaced separator characters with spaces and applied capitalization to the extracted text.

7. Calendar Lookup

I created a Calendar Lookup table using a separate CSV file containing date values.

The transformations included:

- Promoted the first row as column headers.
- Renamed the date column to Date.
- Changed the column data type to Date.
- Created additional date-related columns:
  - Day Name
  - Start of Week
  - Start of Month
  - Quarter
  - Month Name
  - Month Number
  - Start of Year
  - Year

These columns help organize the data for time-based analysis.

8. Sales Data

I prepared the Sales Data using Power Query's file-combination process.

The steps included:

- Filtered hidden files from the source folder.
- Invoked a custom function to process the source files.
- Renamed the resulting column.
- Removed unnecessary columns.
- Expanded the combined table.
- Changed column data types.
- Removed the source-name column after combining the data.

9. Return Data

- Changed the column data types to ensure the data was in the appropriate format.

10. Measure Table

- Used a separate Measure Table to organize the measures used for calculations and reporting in Power BI.

## Dashboard Pages

The final dashboard contains four pages, each focusing on a different area of business performance.

1. Overview

Provides a summary of overall business performance.

Key information includes:

- Total Revenue
- Total Profit
- Total Orders
- Return Rate
- Monthly Revenue Trends
- Orders by Category
- Top 10 Products
- Product Return Rate

2. Geographical Analysis

Explores sales performance across different geographical regions.

Key features:

- Country-level sales distribution using a map.
- Regional filtering for Europe, North America, and the Pacific.

3. Product Details

Focuses on individual product performance.

Key features:

- Monthly Orders, Revenue, and Profit.
- Performance compared with targets.
- Product return trends.
- Price adjustment parameter to explore changes in profit.
- Product metric selection.

4. Customer Details

Provides insights into customer behavior and contribution.

Key features:

- Unique Customer Count.
- Average Revenue per Customer.
- Customer distribution by Income Level and Occupation.
- Top 100 Customers.
- Customer Revenue Trends.
- Year filters.

Interactive Features

I included interactive elements to make the dashboard more useful for exploring business data.

- Filters and Slicers: Explore data by geographical region and year.
- Product Selection: View performance details for selected products.
- Metric Selection: Switch between different product performance measures.
- Price Adjustment Parameter: Explore how price changes affect profit.
- Interactive Visuals: Select data points and explore related information across the report.

## Key Business Metrics

The dashboard displays the following headline figures:

| Metric | Value |
|---|---:|
| Total Revenue | $19M |
| Total Profit | $8M |
| Total Orders | 23K |
| Return Rate | 2.1% |
| Unique Customers | 11K |
| Average Revenue per Customer | $1,490 |

Figures are based on the dashboard's displayed results

Project Files

- "Adventurefare Project.pbix" – Power BI report file.
- "Screenshot/" – Contains screenshots of the four dashboard pages.

What I Learned

Through this project, I gained practical experience in:

- Preparing and transforming data using Power Query.
- Working with lookup tables and business datasets.
- Creating calculated columns and organizing measures.
- Developing interactive dashboards in Power BI.
- Analyzing sales, product, geographical, and customer performance.
- Presenting business information through meaningful visualizations.

This project helped me understand how raw business data can be transformed into meaningful insights for business analysis and decision-making.

Dataset Source

AdventureWorks Sales Dataset – Maven Analytics.

---

👩‍💻 About the Author

Malavika P S

Aspiring Data Analyst | Power BI | Python | SQL

Developed this project to explore sales performance, customer insights, product analysis, and interactive business reporting using Power BI.

Project: Sales Performance & Business Insights Dashboard

Technologies: Power BI · Power Query

GitHub Profile: "MALU8082" (https://github.com/MALU8082)

---
