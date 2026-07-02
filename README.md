# Economic Growth and Employment Dashboard

## Project Overview

This capstone project analyzes **Economic Growth and Employment** using the **World Development Indicators (WDI)** dataset from the World Bank. The project focuses on understanding how economic growth, GDP per capita, employment, and unemployment vary across countries and over time.

The aim of the project is to clean, analyze, and visualize global development data in a way that supports better decision-making for policymakers, development agencies, researchers, and business stakeholders.

## Prepared By

**Bakare Joshua**

## Project Objective

The objective of this project is to explore the relationship between economic growth and employment using selected indicators from the World Bank dataset.

The project seeks to answer key questions such as:

* How has GDP growth changed over time?
* Which countries have the highest GDP growth?
* Which countries have the highest GDP per capita?
* Which countries have the highest employment and unemployment rates?
* What relationship exists between GDP growth and unemployment?
* How can these insights support economic and employment-related decisions?

## Dataset Description

The dataset used for this project was obtained from the **World Bank World Development Indicators (WDI)** database.

The cleaned dataset contains information on countries, indicators, years, and values relating to economic growth and employment.

### Key columns in the dataset include:

* Country Name
* Country Code
* Indicator Name
* Indicator Code
* Year
* Value

### Selected Indicators

The project focused on the following development indicators:

* GDP growth (annual %)
* GDP per capita (current US$)
* Employment to population ratio
* Unemployment rate
* Labour force participation rate
* Youth unemployment rate

## Tools Used

The following tools were used for the project:

* Python
* Pandas
* Jupyter Notebook
* Power BI
* DAX
* GitHub

## Data Cleaning Process

The raw WDI dataset was cleaned using Python before being imported into Power BI.

The cleaning process included:

1. Loading the raw CSV file into Python.
2. Selecting only indicators related to economic growth and employment.
3. Removing unnecessary columns.
4. Converting the dataset from wide format to long format.
5. Renaming and formatting columns.
6. Handling missing values.
7. Removing duplicate records.
8. Converting year and value fields to the correct data types.
9. Exporting the final cleaned dataset as a CSV file for Power BI analysis.

## Analysis Methodology

The analysis was carried out by creating measures and visuals in Power BI. The dashboard was designed to provide both summary-level and detailed insights.

The report contains four dashboard pages:

### 1. Executive Overview

This page provides a high-level summary of the dataset, including:

* Average GDP growth
* Average GDP per capita
* Total countries covered
* Average employment rate
* Average unemployment rate
* GDP growth trend
* Global GDP growth map

### 2. Economic Growth Analysis

This page focuses on economic performance across countries. It includes:

* Highest GDP growth
* Lowest GDP growth
* Average GDP per capita
* GDP growth trend over time
* Top 10 countries by GDP growth
* Top 10 countries by GDP per capita
* GDP per capita distribution

### 3. Employment Analysis

This page focuses on labour market performance. It includes:

* Highest employment rate
* Highest unemployment rate
* Average employment rate
* Average unemployment rate
* Employment trend over time
* Top 10 countries by employment rate
* Top 10 countries by unemployment rate
* Global employment map

### 4. Comparative Analysis

This page compares economic and employment indicators together. It includes:

* GDP growth vs unemployment
* Top 10 countries by GDP growth
* Countries with highest unemployment levels
* Country performance comparison table

## Key Insights

The analysis revealed the following insights:

1. **Global GDP growth shows clear fluctuations over time.**
   The dashboard shows a major decline around 2020, which reflects the economic slowdown experienced globally during the COVID-19 period. Growth later improved, suggesting a recovery across many economies.

2. **GDP growth varies significantly across countries.**
   Some countries recorded very high GDP growth, while others experienced negative growth. This shows that economic recovery and development are not evenly distributed.

3. **GDP per capita is concentrated among a small number of high-income countries.**
   Countries such as Monaco, Liechtenstein, Luxembourg, and Bermuda ranked highly in GDP per capita, showing a strong difference in income levels between countries.

4. **Employment rates differ widely across countries.**
   Some countries have strong employment performance, while others face weaker labour market outcomes.

5. **Unemployment remains a major development challenge.**
   Several countries recorded high unemployment rates, showing that economic growth does not always translate directly into job creation.

6. **GDP growth and unemployment should be analyzed together.**
   The comparative dashboard shows that a country can experience economic growth while still facing unemployment challenges. This makes it important to look beyond GDP alone when measuring development.

## Recommendations

Based on the analysis, the following recommendations are proposed:

1. **Policymakers should focus on inclusive economic growth.**
   Economic growth should be supported by policies that create jobs and improve living standards.

2. **Countries with high unemployment should invest in skills development.**
   Training, education, and workforce development programs can help improve employment outcomes.

3. **Governments should monitor both GDP growth and employment indicators.**
   GDP growth alone does not fully show whether citizens are benefiting from economic progress.

4. **Development agencies should support countries with weak labour markets.**
   Countries with high unemployment may require targeted support in job creation, entrepreneurship, and industrial development.

5. **Countries with strong GDP per capita should focus on maintaining sustainable growth.**
   High-income countries should continue to invest in innovation, productivity, and long-term economic stability.

6. **Decision-makers should use interactive dashboards for continuous monitoring.**
   Power BI dashboards can help track trends, identify risks, and support evidence-based planning.

## Dashboard Preview

The Power BI report contains four main dashboards:

* Executive Overview
* Economic Growth Analysis
* Employment Analysis
* Comparative Analysis

Screenshots of the dashboard can be added to the repository under an `images` folder.

Example:

```markdown
![Executive Overview](images/executive-overview.png)
![Economic Growth Analysis](images/economic-growth.png)
![Employment Analysis](images/employment-analysis.png)
![Comparative Analysis](images/comparative-analysis.png)
```

## Project Files

The repository may include the following files:

```text
Economic-Growth-and-Employment-Dashboard/
│
├── data/
│   └── WDI_cleaned_data.csv
│
├── notebook/
│   └── capstone_project.ipynb
│
├── dashboard/
│   └── Economic_Growth_Employment_Dashboard.pbix
│
├── report/
│   └── WDI_Economic_Growth_Employment_Final_Report.pdf
│
├── images/
│   ├── executive-overview.png
│   ├── economic-growth.png
│   ├── employment-analysis.png
│   └── comparative-analysis.png
│
└── README.md
```

## Skills Demonstrated

This project demonstrates the following data analytics skills:

* Data cleaning
* Data transformation
* Exploratory data analysis
* Data visualization
* Dashboard design
* Power BI reporting
* DAX measures
* Insight generation
* Business and policy recommendation
* Data storytelling

## Conclusion

This project shows how global economic and employment data can be transformed into meaningful insights using Python and Power BI. The dashboard provides a clear view of economic growth, GDP per capita, employment, and unemployment patterns across countries.

The findings show that economic growth is important, but it must be assessed together with employment outcomes to understand real development progress. This project highlights the value of data analytics in supporting better policy, investment, and development decisions.

## Data Source

World Bank – World Development Indicators (WDI)

## Author

**Bakare Joshua**
