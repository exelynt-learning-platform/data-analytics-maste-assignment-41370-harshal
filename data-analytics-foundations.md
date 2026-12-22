# Data Analytics Foundations

## 1. What Is Data Analytics?

Data analytics is the process of collecting, organizing, cleaning, examining, and interpreting data to discover useful information, identify patterns, and support better decisions.

### Why Is Data Analytics Important?

- **Better decisions:** It helps businesses make decisions based on evidence rather than guesswork.
- **Understanding customers:** It reveals customer preferences, buying habits, and feedback.
- **Improving performance:** It helps identify which products, services, or processes are performing well and which need improvement.
- **Reducing costs and risks:** It can reveal waste, unusual activity, and operational problems.
- **Finding opportunities:** It can highlight trends and areas where a business could grow.

For example, a retailer can analyze sales data to identify its best-selling products and plan stock levels more effectively.

## 2. Types of Data Analytics

There are four commonly used types of analytics. They answer different business questions.

| Type | Main question | Explanation | Example |
|---|---|---|---|
| Descriptive analytics | What happened? | Summarizes historical data to show what has occurred. | A monthly report shows that sales were lower in November than in October. |
| Diagnostic analytics | Why did it happen? | Examines data to identify possible reasons behind an outcome. | A retailer compares sales by product, store, and week to investigate the sales decline. |
| Predictive analytics | What is likely to happen? | Uses historical data and statistical or machine-learning methods to estimate future outcomes. | A retailer forecasts demand for the next month. |
| Prescriptive analytics | What should we do? | Evaluates possible actions and recommends decisions that may improve an outcome. | A retailer uses demand forecasts and stock levels to decide how much of each product to reorder. |

## 3. Data Lifecycle

The data lifecycle is the set of stages through which data moves, from planning and collection to analysis, use, and eventual retention or disposal. The exact stages can vary between organizations. A common lifecycle is:

1. **Plan:** Define the business goal, the questions to answer, and the data required.  
   *Example:* A store wants to understand why monthly sales have decreased and decides to examine sales, product, and store data.

2. **Collect:** Gather data from relevant sources.  
   *Example:* Collect transaction records from the billing system and customer feedback from surveys.

3. **Store and organize:** Save the data in suitable systems and arrange it so it can be accessed.  
   *Example:* Store sales records in a database and organize them by date, product, and store.

4. **Process:** Combine, format, and prepare data for analysis.  
   *Example:* Combine sales files from different store locations and standardize date formats.

5. **Clean:** Find and correct or handle missing, duplicate, inconsistent, and inaccurate values.  
   *Example:* Remove duplicate transactions and investigate blank product IDs.

6. **Analyze:** Explore the prepared data to find trends, patterns, and relationships.  
   *Example:* Compare monthly revenue and product sales to identify which categories contributed most to the decline.

7. **Visualize and communicate:** Present findings in charts, dashboards, or reports and explain what they mean.  
   *Example:* Create a dashboard showing revenue by month, store, and product category.

8. **Act, monitor, and manage the data:** Use the findings, measure the results, retain data as required, and securely dispose of data when it is no longer needed.  
   *Example:* Adjust stock levels, monitor sales in the following months, and follow the store's data-retention policy.

### Simple Data Lifecycle Diagram

```mermaid
flowchart TD
    A[Plan business goal] --> B[Collect data]
    B --> C[Store and organize]
    C --> D[Process data]
    D --> E[Clean data]
    E --> F[Analyze data]
    F --> G[Visualize and communicate]
    G --> H[Act and monitor results]
    H --> I[Retain or securely dispose of data]
    H --> A
```

### Why Is Data Cleaning Important?

Data cleaning improves the quality and reliability of analysis. If data contains errors, duplicates, inconsistent formats, or missing values, the results may be misleading.

For example, if the same sale is recorded twice, reported revenue may be too high. If product categories are written in different ways, such as `Electronics` and `electronics`, a report may incorrectly treat them as separate categories.

Cleaning helps to:

- Reduce duplicate and inaccurate records.
- Handle missing values appropriately.
- Make formats and category names consistent.
- Improve the accuracy of calculations and reports.
- Build trust in the conclusions used for business decisions.

Cleaning does not mean deleting every row with a missing value. The analyst should understand why the value is missing and choose an appropriate method, such as correcting it from a reliable source, filling it where justified, flagging it, or excluding the record when necessary.

## 4. Roles in the Data Analytics Field

Different roles work with data at different stages and have different responsibilities.

| Role | Main responsibility | Example of work |
|---|---|---|
| Data Analyst | Examines data, answers business questions, and communicates findings. | Analyzes sales records to explain which products have declining revenue. |
| Business Analyst | Understands business needs and translates them into requirements or process improvements. | Meets with a store manager to define requirements for a sales performance report. |
| Data Scientist | Uses statistics, programming, and machine learning to investigate complex problems and build predictive models. | Builds a model to forecast customer demand or estimate customer churn risk. |
| Data Engineer | Builds and maintains systems and pipelines that collect, move, and prepare data. | Creates a pipeline that loads daily transactions into a data warehouse. |
| BI Analyst / BI Developer | Builds reports and dashboards that help people monitor business performance. | Develops a Power BI dashboard for store managers. |

The responsibilities can overlap, especially in smaller organizations. The main difference is the type of problem each role focuses on.

## 5. Types of Data

### Structured Data

Structured data is organized in a predefined format, usually rows and columns, with a consistent schema. It is easy to store and query in relational databases and spreadsheets.

**Examples:**
1. A sales table containing transaction ID, date, product ID, quantity, and price.
2. A customer table containing customer ID, name, city, and registration date.

### Semi-Structured Data

Semi-structured data does not always use a fixed table format, but it contains labels, keys, tags, or other organizational markers that make it possible to identify its elements.

**Examples:**
1. JSON records returned by a web application or API.
2. XML files containing product or order details.

### Unstructured Data

Unstructured data does not follow a predefined tabular structure. Its content may be text, images, audio, or video.

**Examples:**
1. Customer reviews, emails, and social media comments.
2. Product photographs, call recordings, and CCTV video.

### Challenges in Analyzing Unstructured Data

- **No fixed format:** Content is not already arranged into consistent rows and columns.
- **Large volume:** Images, audio, and video can require substantial storage and processing.
- **Complex preparation:** Text may contain spelling mistakes, slang, multiple languages, or irrelevant content.
- **Specialized tools:** Analysis may require methods such as natural language processing, speech recognition, or image recognition.
- **Context and meaning:** Sarcasm, tone, background, and context can be difficult for automated systems to interpret correctly.
- **Privacy and security:** Personal information may appear in messages, recordings, or images and must be handled appropriately.

## 6. Commonly Used Analytics Tools

| Tool | Purpose | Practical use case |
|---|---|---|
| Excel | Organizes data in spreadsheets and supports calculations, sorting, filtering, formulas, and charts. | A sales analyst uses a PivotTable to summarize monthly revenue by product category. |
| SQL | Queries and manages data stored in relational databases. | An analyst writes a query to find the top 10 products by total sales. |
| Python | Uses programming libraries to clean, transform, analyze, and visualize data, and to build statistical or machine-learning models. | An analyst uses pandas to combine sales files, handle missing values, and calculate monthly trends. |
| Power BI | Connects to data sources and creates interactive reports and dashboards for business users. | A retail manager uses a dashboard to monitor revenue, orders, and stockouts by store. |
| Tableau | Creates interactive visualizations and dashboards to explore and communicate data. | A business team explores sales trends by region using an interactive Tableau dashboard. |

### Excel vs. Python for Data Analysis

| Area | Excel | Python |
|---|---|---|
| How it is used | Spreadsheet application with a visual, cell-based interface. | Programming language used through code and libraries. |
| Best suited for | Small to medium-sized analyses, quick calculations, reports, and manual exploration. | Repeatable workflows, automation, larger or more complex analyses, and advanced methods. |
| Ease of learning | Often easier for beginners who are familiar with spreadsheets. | Requires learning programming concepts and syntax. |
| Repetition | Manual steps can be repeated, but they may take time and can be error-prone. | Code can be saved and rerun consistently on updated data. |
| Typical capabilities | Formulas, PivotTables, filters, charts, and spreadsheet-based reporting. | Data manipulation with pandas, visualization, statistical analysis, and machine learning with suitable libraries. |

**Summary:** Excel is useful for quick spreadsheet analysis and reporting. Python is useful when the work needs automation, repeatability, or more advanced analysis. Analysts may use both tools in the same project.

## 7. Converting a Business Problem into Data-Driven Questions

### Business Scenario: Retail Store

A retail store has noticed a decline in revenue and wants to improve its performance. The business can convert its problems into questions that can be answered using data.

| Business problem | Data-driven questions |
|---|---|
| 1. Monthly sales are decreasing. | How has revenue changed by month, store, product, and category? Which products or locations contributed most to the decline? |
| 2. Popular products are sometimes out of stock. | Which products have the most stockouts? How often do stockouts occur, and how do they relate to sales and customer demand? |
| 3. Customers are not making repeat purchases. | What percentage of customers make another purchase? How does repeat purchasing vary by customer group, location, or time since the first purchase? |

### Three KPIs to Measure Success

A Key Performance Indicator (KPI) is a measurable value used to track progress toward a business goal.

| KPI | What it measures | Example formula |
|---|---|---|
| Monthly Revenue Growth (%) | Whether revenue is increasing or decreasing compared with the previous month. | `((Current month revenue - Previous month revenue) / Previous month revenue) * 100` |
| Stockout Rate (%) | The proportion of tracked product-store checks where an item was out of stock. | `(Number of out-of-stock checks / Total product availability checks) * 100` |
| Repeat Purchase Rate (%) | The share of purchasing customers who made more than one purchase during the selected period. | `(Customers with more than one purchase / Total purchasing customers) * 100` |

The business should define the time period and counting method consistently before comparing these KPIs. For example, the repeat purchase rate should use the same customer and reporting-period rules each time.

## Conclusion

Data analytics turns raw data into information that can support business decisions. Understanding analytics types, the data lifecycle, data roles, data formats, and common tools helps analysts approach problems in a structured way. By converting business problems into data-driven questions and tracking relevant KPIs, organizations can measure performance and make better-informed improvements.
