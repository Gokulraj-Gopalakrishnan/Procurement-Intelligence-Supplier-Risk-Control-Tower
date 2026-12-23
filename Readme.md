Procurement Intelligence & Supplier Risk Control Tower:

An interactive Power BI project designed to analyse procurement spending, monitor supplier risk, evaluate supplier performance, and support data-driven procurement decisions in a pharmaceutical manufacturing environment.

Project Overview:

The Procurement Intelligence & Supplier Risk Control Tower brings procurement data together in an interactive dashboard environment. It provides visibility into purchasing expenditure, budget utilisation, supplier risk exposure, delivery performance, and sourcing concentration.

The project uses a synthetic procurement dataset representing an illustrative pharmaceutical manufacturing business.

Project Objectives:

- Analyse procurement expenditure and purchasing trends.
- Monitor actual procurement spending against allocated budgets.
- Identify suppliers with high and critical risk exposure.
- Evaluate supplier delivery performance and lead times.
- Analyse supplier spending concentration.
- Support procurement planning and supplier risk monitoring through interactive visualisations.

Tools & Technologies:

- **Microsoft Power BI** – Dashboard development and data visualisation.
- **Microsoft Excel** – Dataset management and data preparation.
- **Power Query** – Data transformation and preparation.
- **DAX** – Measures, KPIs and analytical calculations.
- **Data Modelling** – Fact and dimension table relationships.

Dashboard Overview:-

1. Executive Command Centre

Provides an overview of procurement operations through key performance indicators and expenditure analysis.

**Key insights and features:**
- Total Procurement Spend
- Purchase Order Count
- Active Suppliers
- Average Order Value
- Monthly Procurement Spend Trend
- Category-wise Spend Analysis
- Top 10 Suppliers by Procurement Spend
- Budget Utilisation
- Supplier Risk Distribution



2. Spend Intelligence

Focuses on procurement expenditure patterns, supplier contribution, category-level spending and budget performance.

**Key insights and features:**
- Spend Trend vs Budget
- Category-wise Spend Analysis
- Supplier Pareto Analysis
- Category vs Budget Comparison
- Budget Variance Analysis
- Procurement Spending Patterns



3. Supplier Risk Intelligence

Evaluates supplier risk exposure using an overall risk score and multiple risk dimensions.

**Key insights and features:**
- Supplier Risk Matrix
- Supplier Risk Distribution
- High and Critical Risk Supplier Identification
- Supplier Financial Risk
- Supplier Quality Risk
- Supplier Delivery Risk
- At-Risk Procurement Spend


4. Supply Resilience & Performance

Monitors supplier delivery performance, lead times and purchasing concentration to support supply resilience analysis.

**Key insights and features:**
- On-Time Delivery Percentage
- Average Lead Time
- Supplier Reliability
- Sourcing Concentration
- Delivery Status Distribution
- Average Lead Time by Supplier
- Supplier Delivery Performance
- Top 10 Suppliers by Procurement Spend


Dataset Information:-

The project uses a structured synthetic procurement dataset containing the following worksheets:

| Dataset Table | Description |
|---|---|
| Fact_PurchaseOrders | Purchase order line-level information |
| Dim_Supplier | Supplier master information |
| Dim_Material | Material and category information |
| Dim_Date | Calendar and date attributes |
| Supplier_Risk | Supplier risk assessments |
| Supplier_Performance_Monthly | Monthly supplier performance |
| Procurement_Budget | Monthly procurement budget information |
| Data_Dictionary | Dataset column definitions and descriptions |

**Dataset coverage:** January 2024 – November 2026 for purchase order records.

Data Modelling & Analysis:-

The project uses a dimensional data modelling approach with a purchase order fact table and supporting dimension tables.

DAX measures were developed to calculate procurement KPIs, budget performance, supplier risk exposure, delivery performance and sourcing concentration.

The dashboards include interactive filters to explore procurement information across relevant dimensions.



Repository Structure:-


Procurement-Intelligence-Supplier-Risk-Control-Tower
│
├── README.md
│
├── PowerBI/
│   └── Procurement_Intelligence.pbix
│
├── Dataset/
│   └── Procurement_Intelligence_Dataset.xlsx
│
├── Dashboard_Screenshots/
│   ├── 01_Executive_Command_Centre.png
│   ├── 02_Spend_Intelligence.png
│   ├── 03_Supplier_Risk_Intelligence.png
│   └── 04_Supply_Resilience_Performance.png
│
└── Documentation/
    ├── Project_Methodology.md
    └── DAX_Measures.md


Project Limitations & Data Disclaimer:-

- All supplier names, procurement transactions, material information, prices, budgets, risk scores and performance figures are synthetic.
- The dataset is created for educational, analytical and portfolio demonstration purposes.
- Price variance represents deviation from a reference unit price and should not be interpreted as realised procurement savings.
- Supplier spending concentration represents historical purchasing distribution and does not establish confirmed single-source dependency.
- The analysis should not be interpreted as actual company performance or verified supplier assessments.

Project Outcome:-

This project demonstrates the application of Power BI, data modelling, DAX and procurement analytics to develop an interactive procurement intelligence solution. It brings together spend analysis, budget monitoring, supplier risk assessment and supply performance evaluation in a four-page dashboard.



1. Developed as a Business Analytics Portfolio Project 
2. Domain: Procurement & Supply Chain Analytics  
3. Tool: Microsoft Power BI