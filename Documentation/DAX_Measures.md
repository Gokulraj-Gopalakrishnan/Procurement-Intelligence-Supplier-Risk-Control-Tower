# DAX Measures Documentation

## Project: Procurement Intelligence & Supplier Risk Control Tower

This document describes the key DAX measures developed in Microsoft Power BI for procurement spend analysis, budget monitoring, supplier risk assessment and supply performance evaluation.

## 1. Procurement Overview Measures

### Total Procurement Spend
```dax
Total Procurement Spend =
SUM('Fact_PurchaseOrders'[LineValue])
```
Calculates total procurement expenditure.

### Purchase Order Count
```dax
Purchase Order Count =
DISTINCTCOUNT('Fact_PurchaseOrders'[PONumber])
```
Calculates the number of purchase orders.

### Active Suppliers
```dax
Active Suppliers =
DISTINCTCOUNT('Fact_PurchaseOrders'[SupplierID])
```
Counts suppliers with purchasing activity in the current filter context.

### Average Order Value
```dax
Average Order Value =
DIVIDE(
    [Total Procurement Spend],
    [Purchase Order Count],
    0
)
```
Calculates average procurement spend per purchase order.

## 2. Budget Analysis Measures

### Total Procurement Budget
```dax
Total Procurement Budget =
SUM('Procurement_Budget'[BudgetAmount])
```
Calculates the allocated procurement budget in the current reporting context.

### Budget Variance
```dax
Budget Variance =
[Total Procurement Spend] - [Total Procurement Budget]
```
Measures the difference between actual procurement spend and budget.

### Budget Utilisation %
```dax
Budget Utilisation % =
DIVIDE(
    [Total Procurement Spend],
    [Total Procurement Budget],
    0
)
```
Measures the percentage of the allocated budget utilised.

## 3. Supplier Risk Measures

### High Risk Suppliers
```dax
High Risk Suppliers =
CALCULATE(
    DISTINCTCOUNT('Supplier_Risk'[SupplierID]),
    'Supplier_Risk'[RiskBand] = "High"
)
```
Counts suppliers classified as High Risk.

### Average Risk Score
```dax
Average Risk Score =
AVERAGE('Supplier_Risk'[OverallRiskScore])
```
Calculates the average overall supplier risk score.

### At-Risk Spend
```dax
At-Risk Spend =
VAR AtRiskSuppliers =
    CALCULATETABLE(
        VALUES('Supplier_Risk'[SupplierID]),
        'Supplier_Risk'[RiskBand]
            IN {"High", "Critical"}
    )
RETURN
    CALCULATE(
        [Total Procurement Spend],
        TREATAS(
            AtRiskSuppliers,
            'Fact_PurchaseOrders'[SupplierID]
        )
    )
```
Calculates procurement spend associated with High and Critical risk suppliers.

### Critical Risk Suppliers
```dax
Critical Risk Suppliers =
CALCULATE(
    DISTINCTCOUNT('Supplier_Risk'[SupplierID]),
    'Supplier_Risk'[RiskBand] = "Critical"
)
```
Counts suppliers classified as Critical Risk.

### Risk Supplier Count
```dax
Risk Supplier Count =
DISTINCTCOUNT('Supplier_Risk'[SupplierID])
```
Counts suppliers for supplier risk distribution analysis.

## 4. Supplier Pareto Analysis Measures

### Supplier Spend Rank
```dax
Supplier Spend Rank =
RANKX(
    ALLSELECTED('Dim_Supplier'[SupplierName]),
    [Total Procurement Spend],
    ,
    DESC,
    DENSE
)
```
Ranks suppliers based on procurement expenditure.

### Supplier Cumulative Spend
```dax
Supplier Cumulative Spend =
VAR CurrentRank = [Supplier Spend Rank]
RETURN
CALCULATE(
    [Total Procurement Spend],
    FILTER(
        ALLSELECTED('Dim_Supplier'[SupplierName]),
        CALCULATE([Supplier Spend Rank]) <= CurrentRank
    )
)
```
Calculates cumulative procurement spend across ranked suppliers.

### Supplier Cumulative Spend %
```dax
Supplier Cumulative Spend % =
DIVIDE(
    [Supplier Cumulative Spend],
    CALCULATE(
        [Total Procurement Spend],
        ALLSELECTED('Dim_Supplier'[SupplierName])
    ),
    0
)
```
Calculates cumulative supplier spend as a percentage of total spend.

## 5. Supply Performance Measures

### On-Time Delivery %
```dax
On-Time Delivery % =
VAR DeliveredOrders =
    CALCULATE(
        COUNTROWS('Fact_PurchaseOrders'),
        'Fact_PurchaseOrders'[DeliveryStatus] = "Delivered"
    )
VAR OnTimeOrders =
    CALCULATE(
        COUNTROWS('Fact_PurchaseOrders'),
        'Fact_PurchaseOrders'[DeliveryStatus] = "Delivered",
        'Fact_PurchaseOrders'[DeliveryPerformance] = "On Time"
    )
RETURN
    DIVIDE(OnTimeOrders, DeliveredOrders, 0) * 100
```
Calculates the percentage of delivered purchase order lines received on time.

### Average Lead Time
```dax
Average Lead Time =
CALCULATE(
    AVERAGE('Fact_PurchaseOrders'[ActualLeadTimeDays]),
    'Fact_PurchaseOrders'[DeliveryStatus] = "Delivered"
)
```
Calculates average actual delivery lead time in days.

### Supplier Reliability %
```dax
Supplier Reliability % =
AVERAGEX(
    VALUES('Dim_Supplier'[SupplierID]),
    CALCULATE([On-Time Delivery %])
)
```
Calculates the average on-time delivery percentage across suppliers with records in the current context.

### Sourcing Concentration %
```dax
Sourcing Concentration % =
VAR TopFiveSuppliers =
    TOPN(
        5,
        ALLSELECTED('Dim_Supplier'[SupplierID]),
        [Total Procurement Spend],
        DESC
    )
VAR TopFiveSpend =
    SUMX(
        TopFiveSuppliers,
        [Total Procurement Spend]
    )
RETURN
    DIVIDE(
        TopFiveSpend,
        CALCULATE(
            [Total Procurement Spend],
            ALLSELECTED('Dim_Supplier'[SupplierID])
        ),
        0
    ) * 100
```
Calculates the percentage of procurement spend contributed by the five highest-spending suppliers.

## 6. DAX Implementation Notes

- `SUM()` is used for expenditure and budget calculations.
- `DISTINCTCOUNT()` is used for unique supplier and purchase order counts.
- `DIVIDE()` handles division safely.
- `CALCULATE()` modifies filter context for specific analytical conditions.
- `FILTER()` and `RANKX()` support supplier ranking and cumulative analysis.
- `TOPN()` identifies the five highest-spending suppliers.
- `TREATAS()` transfers supplier filtering to the purchase order fact table.
- `AVERAGEX()` calculates supplier-level average performance.

## 7. Important Analytical Considerations

1. Budget measures must respect the monthly and material-category grain of the budget table to avoid double counting.
2. Supplier risk calculations use the synthetic supplier risk assessment table.
3. On-time delivery is calculated using delivered purchase order lines.
4. Sourcing concentration measures historical purchasing distribution and does not confirm single-source dependency.
5. Price variance against a reference price must not be interpreted as realised procurement savings.

---

**Project:** Procurement Intelligence & Supplier Risk Control Tower  
**Platform:** Microsoft Power BI  
**Language:** Data Analysis Expressions (DAX)
