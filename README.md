# \# Olist Customer \& Delivery Dashboard (Power BI)

# 

# \## Business Question

# Where does the marketplace lose customer satisfaction, and how much does delivery performance matter?

# 

# \## Data

# Olist Brazilian E-Commerce dataset (Kaggle), loaded from a MySQL database: about 99,000 orders across orders, items, customers, products, reviews, and category translation tables. Currency is Brazilian reais (R$).

# 

# \## Tools

# Power BI (Power Query, data model, DAX), MySQL.

# 

# \## Data Model

# Star-style model: orders connected one-to-many to items and reviews, products to items, and a Calendar table (marked as the date table) to orders.

# 

# \## Key DAX Measures

# \- Revenue (delivered orders only), Total Orders, Avg Review Score

# \- Delivery Status (calculated column: Late / On time)

# \- Late Delivery %

# 

# \## Validation

# Dashboard figures were reconciled against my separate SQL analysis: average review score for late orders 2.57 vs 4.29 for on-time orders, and monthly revenue peaking in November 2017.

# 

# \## Dashboard

# !\[Overview](page1.png)

# !\[Delivery and satisfaction](page2.png)

# 

# \## Key Insights

# 1\. Revenue grew quickly through 2017, peaked in November 2017, then levelled off in 2018.

# 2\. About 8% of delivered orders arrive late. They average 2.57 stars vs 4.29 for on-time orders.

# 3\. Late delivery vary by state, from about 6% in São Paulo and Minas Gerais to about 14% in BA. 

# 4\. Late delivery rose in November 2017 and peaked in March 2018 (reason not visible in the data).

# 5\. About 3% of orders never reached "delivered" status; most were shipped with no delivery recorded, or cancelled/unavailable.

# 

# \## Recommendations

# \- Focus delivery improvements on BA,RJ and SP

# \- Investigate the November 2017 and March 2018 spikes in late deliveries

# \- Review orders stuck in "shipped" status with no delivery date

# 

# \## Limitations

# \- Results show associations, not proven causes

# \- 2016 excluded from trends (almost no orders)

# \- About 1.4% of order items had products missing from the import and are excluded from category analysis

# \- Review scores exist only for orders where the customer left a review

