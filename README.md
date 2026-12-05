# Flipkart Sales & Business Performance Dashboard
### Revenue Analytics | Customer Insights | Product Performance | Forecasting & Target Analysis

## Project Overview

The Flipkart Sales & Business Performance Dashboard is an interactive business intelligence project developed using Power BI to analyse e-commerce sales performance, customer behaviour, product trends, and profitability.

The objective is to transform transactional and business data into actionable insights that help stakeholders monitor key performance indicators, understand sales drivers, evaluate customer and product performance, and explore potential revenue and profit scenarios.

The dashboard brings together multiple business perspectives in a single reporting environment, enabling users to explore performance trends, compare business segments, and assess progress against defined targets.

## Business Objectives

The project focuses on answering key business questions:

1. **Sales Performance:** How are revenue, profit, order volume, and product sales performing over time?
2. **Order Analytics:** How do order status and delivery types contribute to overall order activity?
3. **Customer Intelligence:** How do customer demographics and geographic segments relate to sales performance?
4. **Product Performance:** Which product categories and subcategories contribute to revenue and product sales?
5. **Forecasting & Scenario Analysis:** How could changes in pricing and discount assumptions influence revenue and profitability?
6. **Target Monitoring:** How does current performance compare with defined revenue and profit targets?

## Dashboard Modules

### 1. Executive Dashboard

Provides a consolidated overview of business performance through key metrics and visualisations.

Key indicators:
- Total Revenue
- Total Profit
- Total Products Sold
- Total Orders
- Average Customer Rating

Visualisations:
- Revenue trends over time
- Revenue and profit trends
- Order and revenue performance by period
- Revenue distribution across customer zones

**Business value:** Enables leadership to monitor overall business health and identify changes in sales and profitability.

### 2. Order Analysis

Explores order distribution and customer purchasing patterns.

Key analysis:
- Total order volume
- Delivery type distribution
- Order status distribution
- Orders by customer gender
- Orders by customer age group
- Year and week-type filtering

**Business value:** Helps identify patterns in order fulfilment and understand how order activity varies across customer segments and delivery types.

### 3. Product Performance

Examines product category and subcategory performance.

Key analysis:
- Revenue by product category
- Revenue by subcategory
- Products sold over time
- Product sales by week type
- Product-level filtering by year and order status

**Business value:** Helps stakeholders identify product categories contributing to sales and investigate changes in product demand.

### 4. Customer Intelligence

Provides a customer-focused view of purchasing and revenue patterns.

Key analysis:
- Total customers
- Revenue per customer
- Customer rating
- Revenue trends by customer gender
- Customer distribution by location
- Age-group and rating filters

**Business value:** Supports customer segmentation, geographic analysis, and further investigation into customer engagement and value.

### 5. Forecasting & Scenario Analysis

Explores revenue and profit trends through scenario-based analysis.

Key capabilities:
- Revenue trend analysis
- Profit trend analysis
- Price-increment assumptions
- Discount assumptions
- Comparison of baseline and adjusted profit scenarios

**Business value:** Allows users to explore how pricing and discount assumptions may affect financial performance. These scenarios should be interpreted as assumption-based analysis rather than guaranteed forecasts.

### 6. Target Analysis

Provides a performance-monitoring view against defined business targets.

Key capabilities:
- Revenue against target
- Profit against target
- Price-increment scenario controls
- Revenue and profit comparisons across years

**Business value:** Helps stakeholders monitor target attainment and explore potential levers for improving financial performance.

## Technology

- Microsoft Power BI — data modelling, interactive reporting and visualisation
- DAX — measures, KPI calculations, target comparisons and scenario analysis
- Power Query — data preparation and transformation
- SQL / data preparation tools — where applicable to the underlying data workflow

## Key Analytical Concepts

- KPI monitoring and performance measurement
- Revenue and profitability analysis
- Customer segmentation
- Product and category performance analysis
- Order and delivery analysis
- Time-series trend analysis
- Scenario and what-if analysis
- Target versus actual performance monitoring

## Business Applications

The dashboard provides a foundation for further business investigation in the following areas:

| Business area | Potential application |
|---|---|
| Revenue growth | Identify periods and segments contributing to sales |
| Profitability | Evaluate pricing and discount assumptions |
| Customer strategy | Explore customer demographics and revenue patterns |
| Product strategy | Identify high-contributing categories and subcategories |
| Order operations | Investigate order status and delivery patterns |
| Performance management | Monitor progress against revenue and profit targets |

## Project Outcome

This project demonstrates how Power BI can be used to bring together sales, customer, product, order, and financial performance metrics into an interactive business reporting solution.

The emphasis is on moving beyond descriptive reporting towards business-oriented analysis, enabling stakeholders to explore performance drivers, investigate opportunities, and make more informed decisions.

## Repository Structure

```text
Flipkart-Sales-Dashboard/
│
├── powerbi/
│   └── Flipkart Sales Report.pbix
│
├── screenshots/
│   ├── executive_dashboard.png
│   ├── orders_analysis.png
│   ├── product_analysis.png
│   ├── customer_analysis.png
│   └── forecast_target_analysis.png
│
├── documentation/
│   └── business_insights.md
│
└── README.md
```

*Note: Dashboard findings and business recommendations should be interpreted in the context of the dataset, its definitions, and its observation period. Forecast and scenario outputs are dependent on the assumptions and measures configured in the report.*
