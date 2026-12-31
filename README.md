#  GasGo Nigeria - Power BI Business Performance Dashboard

Power BI dashboard analyzing LPG sales, delivery performance, cylinder safety, customer churn and debt for GasGo Nigeria.

## Business Problem
GasGo delivers cooking gas cylinders to households and businesses, collects empty cylinders, and allows cash, transfer and part-payment. Management needs to track revenue against target, late deliveries, cylinder loss and expiry risk, customer churn and outstanding debt.

## Tools Used
- Power BI
    - Power Query
    - Data Modeling
    - DAX
    - Report View

## Data Model
Star schema with fact tables for orders, payments and cylinder movement, connected to customer, cylinder, rider, hub, location and date dimensions.

## Dashboard Pages
1. Executive Overview - revenue, orders, target vs actual
2. Operations - Late delivery and rider performance
3. Cylinder Safety - Expired, leaking and lost cylinders
4. Customer and Debt - Churn, repeat orders and outstanding balance

## Key DAX Mesures
- Total Revenue
- Revenue vs Target %
- Late Delivery %
- Cylinder Loss Rate
- Churned Customers

## Key Insights
