# Capstone 3: EmporiUm Regional Sales Analysis

A Power BI report analyzing four years of sales for EmporiUm, a "virtual student bookstore" that sells books and tech gear in stores and online. It was created for the **East** sales team, including the regional director, territory managers, and store managers.

**Scope:** East region (Connecticut and New York, 20 stores), in-store sales, January 2022 – December 2025.

## Video Demo
(https://yearuptemp-my.sharepoint.com/:v:/g/personal/amrapshtija_my_yearupunited_org/IQA890h_RLvST4IGvmAKEB8PAWZ9atsxCN2nKJpkZd8uEss?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=hQ6AWW)

## Questions Answered

- How have sales changed over the full period?
- Which product categories perform best?
- How do sales compare across the states in the region?
- Which general audience books, and which authors, sell the most?

## Report Pages

| Page | Visualizations |
|------|---------------|
| Page 1: Sales Overview | KPI cards (Total Sales, Transactions, Average Sale), monthly sales line chart for the full period, donut chart of sales by state, Year and State slicers |
| Page 2: Sales Growth & Category Performance | YoY Growth % column chart with drill-down (Year → Quarter → Month), sales by category bar chart with drill-down to subcategory and a category tooltip |
| Page 3: Top Selling Books | Top 10 general audience books with authors (textbooks excluded), book sales by subcategory |
| State Details (hidden) | Drillthrough from the state donut: dynamic header, Total Sales and YoY Growth % cards, sales by store with the top store highlighted, sales by month |

Every page has a header, page navigation buttons, and a Reset button (bookmark) that clears all filters.

## Key Insights

- **Sales trend:** East in-store sales totaled **$6.72M** from 48,417 transactions ($138.86 average sale). Yearly sales grew **124%**, from $1.09M in 2022 to $2.44M in 2025: +47.0% in 2023, +0.3% in 2024, and +52.0% in 2025. October is the strongest month every year, and **October 2025** was the best month at **$301K**.
- **Top category:** **Technology & Accessories** brings in **71.1%** of revenue ($4.78M) from only 20.9% of transactions. Stationery is the most frequent purchase (21.2% of transactions), and Books (General) grew fastest in 2025 (+127%).
- **Top state:** **New York** brings in **64.4%** of sales ($4.33M), led by the New York City ($622K) and Rochester ($607K) stores. **Connecticut** ($2.39M) grew faster in 2025 (+59.0% vs. +48.3%), and its top store is New London ($331K).
- **Best-selling book:** ***Harry Potter and the Sorcerer's Stone*** by J.K. Rowling ($3,499), followed by *The Art of War* by Sun Tzu ($3,458). Stephen Hawking is the only author with two books in the top 10.

## Recommendations

1. **Repeat October:** plan stock, staff, and promotions around the peak month.
2. **Bundle tech with supplies:** use frequent stationery visits to raise the average sale.
3. **Back Connecticut's growth:** its 8 stores are growing fast and perform evenly.
4. **Lift New York's mid-tier stores:** share what works in New York City and Rochester.
5. **Feature books and test prep:** the fastest-growing area in 2025.
6. **Check the data before setting targets:** some 2024 months repeat earlier months' data.

## Data Preparation

The data came from an Excel workbook of sales data and a text file of book titles and authors. I used Power Query to clean and shape it into a data model for the report.

- **Store Sales:** removed the Category column (16% empty, "General" instead of Books, trailing spaces) and used the category from the Products table instead.
- **Products:** changed Product to text before Trim and Clean, which fixed an error on the title *1984*.
- **Store Locations:** replaced "CT" and "NY" with full state names (Match entire cell contents) and trimmed extra spaces.
- **Management Team:** split three side-by-side tables with References and merged them into one **States / Region** table (state, store manager, region, director).
- **Book list:** split each line into Title and Author (90 books, 65 authors) and merged the authors into Products.
- **Not loaded:** Online Sales and Shipper List (online only, out of scope) and Inventory Categories (text descriptions only).
- **Model:** star schema with Sales as the fact table, plus Calendar, Products, Store Locations, and States / Region. All relationships are one-to-many in a single direction. The Calendar table is marked as the date table.
- **DAX measures:** Total Sales, Transactions, Average Sale, Sales Last Year, YoY Growth %, a dynamic State Title, and Top Store Color for conditional formatting.

## Repository Contents

- `Mrapshtija_capstone3.pbix`: Power BI report

## How to View

1. Clone or download this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Use the filters and click on the visuals to explore the results. Right-click a state on the donut chart and choose **Drill through → State Details** to see its stores.

## Tools Used

Power BI Desktop, Power Query, DAX, Git and GitHub

## Author

Ardita Mrapshtija, Year Up United Data Analytics Training Academy
