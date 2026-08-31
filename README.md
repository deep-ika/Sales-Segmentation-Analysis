# Sales-Segmentation-Analysis
An interactive Power BI dashboard that segments customers using the RFM (Recency, Frequency, Monetary) model, helping identify high-value, loyal, and at-risk customers from transactional sales data.

> **Credit:** This dashboard was built by following the "Sales RFM Analysis" portfolio project and tutorial by [Pivotalstats](https://pivotalstats.com/sales-rfm-analysis-portfolio-project/) ([YouTube walkthrough](https://www.youtube.com/watch?v=XUygyGimSwI)). I built it as a hands-on learning project to practice DAX, data modeling, and dashboard design in Power BI.

## Overview

RFM analysis is a customer segmentation technique that scores each customer on three dimensions:
- **Recency** – how recently they made a purchase
- **Frequency** – how often they purchase
- **Monetary** – how much they spend

This dashboard applies that model to a retail sales dataset to classify customers into actionable segments (e.g. Champions, Loyal Customers, At Risk) and surfaces the sales trends and category performance driving those segments.

## Dashboard Preview
<img width="2047" height="1200" alt="image" src="https://github.com/user-attachments/assets/d759a6b9-376b-4726-921e-386ab96ef60f" />
<img width="2046" height="1027" alt="image" src="https://github.com/user-attachments/assets/c9d67c98-b2d4-499f-88ff-a54b58077fa6" />

## Key Features

- **KPI Cards** – Total Sales, Average Recency, Average Frequency, and Average Monetary value at a glance
- **Year-over-Year Variance Cards** – tracks how Sales, Frequency, Monetary, and Recency have changed year over year
- **Interactive Year Slicer** – filter the entire dashboard by year
- **Monthly Trend Analysis** – a line chart tracking total sales over time, plus a combo chart overlaying sales against total customer count
- **Customer Segment Split** – clustered bar chart showing customer distribution across RFM segments
- **Category Performance** – clustered column chart showing customer distribution by product category
- **Customer-Level Detail Table** – drillable table listing each customer's ID, name, segment, and individual Recency, Frequency, and Monetary scores

## What I Practiced

- **Power BI Desktop** – data modeling and dashboard design
- **DAX** – writing measures for Recency, Frequency, Monetary scoring, customer segmentation logic, and year-over-year variance calculations
- **Data Modeling** – setting up relationships between sales, customer, and date tables to support time-based and segment-based analysis

## Dataset

Superstore-style retail sales dataset (customer orders, order dates, sales values), as provided in the Pivotalstats tutorial resources.

## How to View

1. Download `SalesRFMAnalysis.pbix` from this repository
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the year slicer and visuals to explore segment and sales trends interactively
