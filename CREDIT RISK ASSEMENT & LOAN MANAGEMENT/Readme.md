
 TITLE :  Credit Risk & Loan Process Optimization

 A Business Analytics Study

 1️⃣ Project Overview

This project focuses on analyzing customer credit behavior and loan approval trends to support better risk assessment and decision-making in a banking environment.

Using SQL-based analysis and an interactive Power BI dashboard, the study evaluates:

* Customer credit history distribution
* Risk segmentation by dependents
* Deserving vs risky customer percentages
* Loan approval alignment with credit risk
* Identification of the safest customer segments

The objective is to help financial institutions optimize loan processing and minimize credit risk exposure through data-driven insights.

 2️⃣ Business Problem

Financial institutions face challenges in:

* Identifying high-risk applicants
* Ensuring fair loan approvals
* Reducing default probability
* Optimizing approval strategies

This analysis aims to answer:

* Who are the most risky customers?
* Which dependent groups are safest?
* Does credit history align with approval decisions?
* What is the largest deserving segment?
* How can segmentation improve decision-making?

 3️⃣ Dataset Overview

The dataset contains customer-level loan application data with the following attributes:

* Loan_ID
* Gender
* Married
* Dependents
* Education
* Self_Employed
* ApplicantIncome
* CoapplicantIncome
* LoanAmount
* Loan_Amount_Term
* Credit_History
* Property_Area

Credit_History was used as the primary risk indicator:

* 1 → Good (Deserving)
* 0 → Risky


 4️⃣ Tools & Technologies Used

* SQL (for KPI and risk analysis queries)
* Microsoft Power BI Desktop (for dashboard creation)
* Data Modeling & DAX Measures
* Business KPI Design
* Interactive Visualization


 5️⃣ Key Business Questions Addressed

1. How many customers have good vs bad credit history?
2. Do risky customers have lower income?
3. Do risky customers request higher loan amounts?
4. Which property area has more risky customers?
5. Does the number of dependents influence credit risk?
6. Are loan approvals aligned with credit history?



 6️⃣ KPI Framework Designed

The dashboard includes 6 structured KPIs:

 🔹 KPI 0 – Base Counts

* Total Customers
* Total Good Customers
* Total Risky Customers

 🔹 KPI 1 – % of Deserving Customers

Percentage of customers with good credit history.

 🔹 KPI 2 – % of Risky Customers

Percentage of customers with risky credit history.

 🔹 KPI 3 – Risk % by Dependents (Core Analytical KPI)

Calculated risk percentage within each dependent group to identify high-risk segments.

 🔹 KPI 4 – Safest Dependent Group

Identifies the dependent category with the lowest risk percentage.

 🔹 KPI 5 – Largest Deserving Segment

Customers with:

* 0 Dependents
* Good Credit History

 🔹 KPI 6 – Full Risk Matrix

Dependents × Credit History matrix to visualize segment distribution.


 7️⃣ Dashboard Features

The interactive Power BI dashboard includes:

* KPI Cards (Dynamic counts & percentages)
* Risk % by Dependents chart
* Safest segment identification
* Credit History vs Dependents matrix
* Interactive slicers:

  * Property Area
  * Education
  * Gender

All KPIs dynamically respond to slicer selections.

8️⃣ Key Insights Derived

* Customers with 0 dependents and good credit history form the largest deserving segment.
* Risk percentage varies across dependent groups.
* Certain dependent categories show significantly lower risk exposure.
* Credit history strongly influences approval patterns.
* Risk segmentation can improve targeted loan approval strategies.

 9️⃣ Business Impact

This analysis supports:

* Risk-based segmentation
* Smarter approval decisions
* Reduced default exposure
* Improved operational efficiency
* Data-backed loan process optimization

🔟 Project Deliverables

* SQL query documentation
* Power BI interactive dashboard (.pbix)
* PDF export of dashboard
* Video demonstration of interactive report
* Business insights summary

1️⃣1️⃣ Future Enhancements

* Predictive risk modeling
* Default probability scoring
* Advanced DAX-based risk metrics
* Integration with real-time loan systems

👤 Author

Sri Harini Sivakumar
Aspiring Business Analyst specializing in Credit Risk Analytics, KPI Development, and Interactive Dashboard Design using SQL and Power BI and Excel.

