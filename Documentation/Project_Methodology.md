# Project Methodology

## 1. Project Approach

The Procurement Intelligence & Supplier Risk Control Tower was developed using a structured analytics approach to examine procurement expenditure, supplier risk and supply performance.

The project followed five major stages:

1. Dataset preparation
2. Data transformation
3. Data modelling
4. DAX measure development
5. Dashboard development and analysis

## 2. Dataset Preparation

A synthetic procurement dataset was used to represent purchasing activities in an illustrative pharmaceutical manufacturing environment.

The dataset contains purchase order transactions, supplier details, material information, supplier risk assessments, monthly supplier performance and procurement budgets.

The data was organised into separate worksheets to support structured analysis.

## 3. Data Transformation

Microsoft Power Query was used to prepare the dataset for analysis.

The preparation process included:

- Loading the required Excel worksheets into Power BI.
- Reviewing column names and data structures.
- Checking and correcting data types.
- Preparing date, numeric and categorical fields.
- Reviewing the tables before creating the data model.

## 4. Data Modelling

A dimensional modelling approach was used to organise the procurement dataset.

The purchase order table acts as the central transaction table, supported by supplier, material and date dimensions.

The model also includes separate supplier risk, monthly supplier performance and procurement budget tables.

The date dimension is connected to purchase order records through the order date.

The budget data is analysed at its appropriate monthly and category-level granularity to avoid duplicating budget values across purchase order lines.

## 5. DAX Measure Development

DAX measures were developed to calculate the key procurement performance indicators.

Major analytical calculations include:

- Total Procurement Spend
- Purchase Order Count
- Active Suppliers
- Average Order Value
- Budget Variance
- Budget Utilisation
- Supplier Risk Score
- At-Risk Procurement Spend
- On-Time Delivery Percentage
- Average Lead Time
- Supplier Reliability
- Sourcing Concentration

Additional DAX calculations were used for supplier ranking, cumulative spend and Pareto analysis.

## 6. Dashboard Development

Four interactive Power BI dashboard pages were developed.

### Dashboard 1: Executive Command Centre

Provides a consolidated overview of procurement operations, spending trends, supplier contribution and budget utilisation.

### Dashboard 2: Spend Intelligence

Examines procurement spending patterns, supplier contribution, category-level expenditure and budget performance.

### Dashboard 3: Supplier Risk Intelligence

Analyses supplier risk scores, risk classifications, risk dimensions and procurement spend associated with higher-risk suppliers.

### Dashboard 4: Supply Resilience & Performance

Evaluates delivery performance, supplier lead times, reliability and historical procurement spending concentration.

## 7. Data Visualisation

Different Power BI visualisations were selected according to the analytical purpose.

These include:

- KPI Cards
- Area and Line Charts
- Clustered Bar and Column Charts
- Donut Charts
- Scatter Charts
- Tables
- 100% Stacked Bar Charts
- Gauge Charts

Interactive slicers and navigation controls were incorporated to support dashboard exploration.

## 8. Analytical Considerations

The following considerations were maintained throughout the project:

- Supplier risk scores represent synthetic assessment values.
- Price variance is measured against a reference unit price and is not equivalent to realised savings.
- Procurement spending concentration represents historical purchasing distribution.
- Supplier delivery metrics are based on the available synthetic transaction records.
- Budget comparisons are performed at the appropriate reporting granularity.

## 9. Project Outcome

The completed solution combines procurement spend analysis, budget monitoring, supplier risk assessment and supply performance analysis in one interactive Power BI environment.

The project demonstrates practical application of data transformation, dimensional modelling, DAX calculations and business intelligence visualisation.

## 10. Tools Used

| Tool | Application |
|---|---|
| Microsoft Excel | Dataset management |
| Power BI | Dashboard development |
| Power Query | Data transformation |
| DAX | KPI and analytical calculations |

---

**Project:** Procurement Intelligence & Supplier Risk Control Tower  
**Domain:** Procurement & Supply Chain Analytics  
**Project Type:** Business Analytics Portfolio Project
