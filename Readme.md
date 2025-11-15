# Financial Performance Analysis

## Situation

The company, a consulting firm with offices in the USA and Canada, faced significant challenges in strategic decision-making. The root cause was a lack of a centralized, holistic view of its financial health.

The primary business pain points were:

- **Critical Data Fragmentation:** Financial data was completely fragmented, with USA and Canada performance recorded in separate, non-aggregated "financial models."
- **Zero Visibility on Distribution:** It was impossible for leadership to analyze revenue and profitability distribution across different locations, services, or clients.
- **Inability to Assess Performance:** The fragmented data made it difficult to assess the true financial impact (profitability) of different service lines (Accounting, AI, Marketing).
- **Lack of Cost Control:** There was no centralized way to track or analyze key cost drivers like COGS and OPEX across the entire organization.
- **Blocked Strategic Growth:** Ultimately, leadership was unable to make data-driven decisions to identify high-potential markets or support long-term growth.

## Task

My task was to build a complete solution to solve this data fragmentation. This was a two-part assignment:

1. **Data Engineering:** First, I had to aggregate the separate country data, transform it from its wide format, and merge it with margins data to create a single, clean, and analysis-ready "Profit and Loss" dataset.
2. **Dashboard Creation:** Second, I was tasked with building a dynamic, interactive Excel dashboard that would give leadership a holistic view of financial health and allow them to explore patterns by year, country, and service line.

## Action

To build the solution, I followed a structured data analytics process, from preparation to presentation.

### 1. Data Engineering (ETL) in Power Query

I selected **Power Query** as the primary tool to build an automated, scalable, and repeatable ETL (Extract, Transform, Load) process. My workflow was:

- **Append & Clean:** I connected to the two fragmented raw data files (`Financials USA.csv`, `Financials Canada.csv`) and **Appended** them into a single master query. I also removed unneeded subtotals and set all data types.
- **Transform (Unpivot):** I **Unpivoted** the wide-format year columns (2018, 2019, etc.) into a clean, long-format table (with 'Year' and 'Revenue' columns), making it suitable for analysis.
- **Merge (Enrich):** To add profitability data, I **Merged** the main query with the `Gross Profit & EBITDA.csv` file. I specifically used a **Left Join** to validate that all revenue records had a corresponding margin.
- **Calculate (Load):** Finally, I used the margin data to **Calculate** the final P&L metrics (COGS, OPEX, and OPEX Margin) directly in Power Query. This produced the final, clean `P&L Statement` table.

### 2. Analysis & Visualization in Excel

- **Process (Pivot Tables):** The clean `P&L Statement` was loaded into Excel, where I used **Pivot Tables** to aggregate the data by all required dimensions (Year, Country, Service Type, Customer Type).
- **Share (Dashboard):** These Pivot Tables served as the 'engine' to power the final, interactive dashboard charts, allowing for easy, dynamic filtering.

## Result

The final deliverable was a fully automated, interactive dashboard that solved the company's critical data fragmentation and provided a single source of truth for financial performance.

This solution delivered several key business benefits:

- **Solved Data Fragmentation:** Provided a centralized, aggregated view of all financials, eliminating the "separated files" problem and giving leadership a true holistic view of the organization's health.
- **Enabled Critical KPI Analysis:** The dashboard empowered leadership to *finally* perform key analyses that were previously impossible, including:
    - Visually analyzing **revenue and profitability distribution** by country, service line, and customer type.
    - Tracking **cost control** by comparing COGS and OPEX trends against revenue.
    - Identifying high-performing (and low-performing) service lines to make data-driven strategic decisions.
- **Created a Scalable, Automated Asset:** The Power Query backend is fully automated. Future financial data can be added to the source folder, and the entire report will update with one click ("Refresh"). This saves many hours of manual data work for each reporting period when new data becomes available.