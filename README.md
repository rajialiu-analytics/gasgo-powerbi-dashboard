#  GasGo Nigeria - Power BI Business Performance Dashboard

Power BI dashboard analyzing LPG sales, delivery performance, cylinder safety, customer churn and debt for GasGo Nigeria.
## Dashboard Preview
### Executive Summary
<img width="982" height="550" alt="Executive" src="https://github.com/user-attachments/assets/7ddbdc13-6c5e-4a41-875d-b062ff40dece" />

### Hub Summary
<img width="1135" height="366" alt="Hub Summary" src="https://github.com/user-attachments/assets/b224e313-c57b-487d-a5b1-b8d6bb55839a" />

### Cylinder Loss & Safety

<img width="971" height="547" alt="Cylinder Loss Safty" src="https://github.com/user-attachments/assets/c928a4b8-60e8-46c8-bf1f-3335fa1df2cf" />

### Rider Performance

<img width="541" height="448" alt="Rider Performance" src="https://github.com/user-attachments/assets/34e1ab8b-b51b-42b0-a197-28fe7272794c" />

### Customer Churn & Debt
<img width="971" height="535" alt="Customer Churn   Debt" src="https://github.com/user-attachments/assets/c15d728e-e433-45fb-802f-afb0d93c1b51" />

### Recommendations and next steps

<img width="803" height="390" alt="Recomendations and next steps" src="https://github.com/user-attachments/assets/c1ebbc3b-6c79-403f-a424-6edb353c43fd" />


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
- Total revenue was NGN114.6M, with NGN106.9M collected and NGN7.7M still outstanding as debt.
- Overall target achievement was 7.2%, while cash collection rate reached 93.3%.
- Cylinder loss rate was 1.2%, with expired and loss cylinders concentrated in specific hubs.
- Late deliveries were driven by a small group of riders, showing a routing and workload problem.
- Debt and customer inactivity were concentrated among a few customer types and top debtors. 
