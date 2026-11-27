LogiTrack | Logistics Operations Analytics

An End-to-End Data Analytics Capstone Project using Microsoft Power BI


Project Overview

LogiTrack is an end-to-end logistics analytics project developed to explore operational performance, identify business trends, and provide insights that can support data-driven decision-making.

The project involved exploring, cleaning, transforming, and analyzing logistics data to investigate business performance across deliveries, drivers, fleet utilization, fuel consumption, maintenance, customers, safety incidents, and financial performance.

Using Microsoft Power BI, Power Query, and DAX, I developed five interactive dashboards designed to provide operational and management-level insights into the business.

This project demonstrates my ability to approach a data analytics problem from raw data exploration and business understanding through data preparation, KPI development, analysis, visualization, and reporting.

Business Context & Problem Statement

The project began with 14 CSV files containing logistics-related data but no predefined business questions, analytical objectives, or expected deliverables.

The challenge was to explore the available data, understand the business context, identify relevant performance indicators, and develop an analytical approach capable of uncovering meaningful insights.

Rather than immediately building visualizations, I had to determine what the datasets could reveal about logistics operations, research relevant industry metrics, and establish objectives that would guide the analysis.

The project was therefore focused not only on analyzing data but also on developing the analytical direction from the ground up.

Business Objectives

The analysis was designed to investigate the following areas:

- Financial Performance: Evaluate revenue, estimated profit, costs, profit margin, and revenue per mile.
- Delivery Performance: Examine on-time delivery performance, delivery trends, route performance, and facility-level performance.
- Driver & Fleet Performance: Evaluate fleet utilization, driver activity, mileage, trips completed, and fuel efficiency.
- Fuel & Maintenance Efficiency: Analyze fuel consumption, fuel expenditure, maintenance costs, and maintenance patterns.
- Customer & Safety Performance: Examine customer revenue, customer activity, load distribution, safety incidents, and preventable incidents.


Tools

Tool| Purpose
Microsoft Power BI| Dashboard development, data visualization, and reporting
Power Query| Data cleaning, transformation, and data preparation
DAX| KPI calculations, analytical measures, and metrics
Microsoft Excel| Initial data consolidation and preparation
l

Project Workflow

1. Data Exploration & Business Understanding

I began by exploring the 14 CSV files to understand their structure, fields, and potential relationships.

With no predefined business questions, I researched logistics operations and relevant performance indicators to establish the analytical objectives and determine which metrics could provide useful business insights.

2. Data Consolidation & Cleaning

The 14 CSV files were consolidated into a single Excel workbook before being imported into Power BI.

Using Power Query, I performed data preparation activities including:

- Data type corrections.
- Duplicate identification and removal.
- Data quality checks.
- Examination of missing values.
- Data transformation and preparation for analysis.

I paid particular attention to records with missing driver, truck, and trailer identifiers in the trips dataset. Rather than automatically removing these records, I retained them to allow the analysis to investigate unassigned trips and resource allocation.

3. Data Modelling & DAX

I prepared the data model for analysis and developed DAX measures to calculate the KPIs required for the dashboards.

The measures supported the analysis of delivery performance, fleet utilization, fuel efficiency, financial performance, customer metrics, and safety-related indicators.

4. Dashboard Development

I developed five interactive dashboards to analyze different dimensions of logistics performance.

Each dashboard incorporated KPIs, charts, comparative analysis, and interactive filters to support exploration of the data.

5. Post-Submission Review & Improvement

After submitting the initial capstone, I revisited the dashboards to review the analytical coverage and identify metrics that could improve the overall reporting experience.

This review led to the development of an additional Executive Overview dashboard, consolidating key financial indicators into a management-level view of business performance.


Dashboard Showcase

1. Executive Overview 

The Executive Overview dashboard provides a high-level view of the company's financial performance, combining key financial indicators, monthly trends, annual comparisons, route revenue, customer profitability, and estimated profit margin.

Key KPIs:

- Total Revenue: $262.5M
- Estimated Total Profit: $161.2M
- Total Fuel Cost: $95.6M
- Total Maintenance Cost: $5.73M
- Revenue per Mile: $2.10
- Estimated Profit Margin: 61.4%

Key Insights:

- Total revenue stood at $262.5M, while estimated total profit was $161.2M.
- Estimated profit margin increased from 58.6% in 2022 to 63.3% in 2024.
- Annual revenue remained relatively stable across the three displayed years, at approximately $87M–$88M.
- Philadelphia, PA – Seattle, WA recorded the highest revenue among the displayed top 10 routes, at approximately $10.1M.
- First Group recorded the highest estimated profit among the displayed top 10 customers, at approximately $5.3M.

"Executive Overview Dashboard" (dashboards/executive-overview.png)

---

2. Operations & Delivery Performance

This dashboard examines delivery and operational performance, focusing on trip volume, delivery timeliness, routes, facilities, revenue, distance, and trip-related operational metrics.

Key KPIs:

- Total Trips: 85K
- Total Loads: 85K
- On-Time Delivery: 55.7%
- Total Revenue: $262.5M
- Total Distance: 122.16M Miles
- Average Trip Duration: 25.01 Hours
- Average Detention Time: 91.54 Minutes

Key Insights:

- The reported on-time delivery rate is 55.7%, highlighting delivery timeliness as an area that warrants further investigation.
- Houston Distribution Center recorded the highest on-time delivery rate among the displayed top five facilities, at 58.3%.
- The monthly trip trend shows fluctuations in trip activity throughout the year, with October recording the highest displayed monthly value of 7,339.
- Columbus, OH – Philadelphia, PA recorded the highest load volume among the displayed top five routes, at 1,628.
- The dashboard provides a basis for examining delivery performance across routes and facilities.

"Operations & Delivery Performance Dashboard" (dashboards/operations-delivery-performance.png)

---

3. Driver & Fleet Performance

This dashboard examines driver and fleet performance through fleet utilization, driver activity, fuel efficiency, completed trips, and vehicle-level utilization.

Key KPIs:

- Total Trucks: 120
- Total Drivers: 150
- Total Distance: 122.16M Miles
- Active Drivers: 124
- Average MPG: 6.50
- Fleet Utilization: 83.0%

Key Insights:

- Fleet utilization stands at 83.0%, providing an indicator of how effectively available fleet resources are being utilized.
- 124 active drivers were recorded against a total of 150 drivers.
- Average fuel efficiency across drivers is 6.50 MPG.
- Fleet utilization fluctuated throughout the displayed monthly trend, reaching 85.0% in November before declining to 80.1% in December.
- The dashboard compares trucks by mileage, drivers by completed trips, and trucks by utilization rate to support fleet and driver performance monitoring.

"Driver & Fleet Performance Dashboard" (dashboards/driver-fleet-performance.png)

---

4. Fuel & Maintenance Efficiency

This dashboard examines fuel expenditure, fuel consumption, fuel pricing, fuel cost per mile, maintenance costs, maintenance types, and route-level cost distribution.

Key KPIs:

- Total Fuel Cost: $95.6M
- Total Fuel Gallons: 24.5M
- Average Fuel Price: $3.90
- Fuel Cost per Mile: $0.78
- Total Maintenance Cost: $5.73M
- Total Downtime Hours: 72.23K

Key Insights:

- Total fuel expenditure amounted to $95.6M across 24.5M gallons of fuel.
- Average fuel price was $3.90, while fuel cost per mile was $0.78.
- Preventive maintenance recorded the highest displayed maintenance-type cost, at approximately $0.96M.
- Columbus, OH – Portland, OR recorded the highest displayed maintenance cost by route, at approximately $0.51M.
- The dashboard provides an opportunity to investigate the relationship between fuel consumption, operational mileage, maintenance expenditure, and downtime.

"Fuel & Maintenance Efficiency Dashboard" (dashboards/fuel-maintenance-analysis.png)

---

5. Customer & Safety Performance

This dashboard examines customer revenue trends, customer activity, load distribution by customer type, safety incidents, and preventable versus non-preventable incidents.

Key KPIs:

- Total Customers: 200
- Active Customers: 168
- Total Revenue: $262.5M
- Total Loads: 85K
- Safety Incidents: 170
- Preventable Incidents: 64

Key Insights:

- 168 out of 200 customers were recorded as active.
- First Group generated the highest displayed customer revenue, at approximately $9.1M.
- Contract customers accounted for approximately 32K loads, followed by Spot customers at approximately 27K and Dedicated customers at approximately 26K.
- Of the 170 recorded safety incidents, 64 were classified as preventable, representing 37.65%, while 106 were classified as non-preventable, representing 62.35%.
- DOT violations were the most frequently displayed incident type, with 39 incidents, followed by accidents and equipment damage, each with 35 incidents.

"Customer & Safety Performance Dashboard" (dashboards/customer-safety-performance.png)

---

Key Performance Indicators

The project incorporated KPIs across multiple dimensions of logistics performance.

Performance Area| KPI
Financial| Total Revenue
Financial| Estimated Total Profit
Financial| Estimated Profit Margin
Financial| Revenue per Mile
Financial| Total Fuel Cost
Financial| Total Maintenance Cost
Delivery| On-Time Delivery Rate
Delivery| Total Trips
Delivery| Average Trip Duration
Delivery| Average Detention Time
Fleet| Fleet Utilization
Fleet| Active Drivers
Fleet| Average MPG
Fuel| Total Fuel Gallons
Fuel| Average Fuel Price
Fuel| Fuel Cost per Mile
Maintenance| Total Downtime Hours
Customer| Active Customers
Safety| Total Safety Incidents
Safety| Preventable Incidents

---

Recommendations

Based on the areas explored in the dashboards, the following recommendations provide potential areas of operational investigation and improvement:

Delivery Operations

- Investigate delivery delays and identify factors contributing to the reported on-time delivery performance.
- Review route and facility-level performance to identify opportunities for improving delivery reliability.
- Monitor detention time and trip duration to identify operational bottlenecks.

Fleet Management

- Investigate periods of declining fleet utilization and identify opportunities for better resource allocation.
- Review unassigned trips and missing resource identifiers to improve fleet and trip assignment visibility.
- Monitor fuel efficiency across drivers and fleet resources.

Fuel & Maintenance

- Monitor fuel cost per mile and fuel consumption to identify potential cost-control opportunities.
- Review maintenance cost distribution across maintenance types.
- Investigate maintenance expenditure and downtime to support maintenance planning.

Customer & Safety

- Monitor customer revenue and activity to support customer performance analysis.
- Investigate preventable safety incidents and identify opportunities for strengthening safety processes.
- Review incident categories, particularly DOT violations, accidents, and equipment damage.

Management Reporting

- Use the Executive Overview to monitor financial performance and evaluate trends across revenue, profit, and operating costs.
- Integrate operational and financial indicators when assessing business performance.

---

Challenges & Lessons Learned

One of the biggest challenges of this project was working with 14 raw datasets without predefined business questions or deliverables.

I had to determine what the data could reveal about logistics operations before establishing the analytical objectives. This required researching the industry, exploring the datasets, identifying relevant KPIs, and structuring the analysis around business questions.

Another challenge was dealing with data quality issues, particularly missing identifiers in operational records. Rather than treating missing values as records to be discarded automatically, I considered how their absence could itself provide useful information for investigating unassigned trips.

The project also reinforced the importance of reviewing analytical work after completion. Following the initial submission, I identified the opportunity to improve the reporting experience by developing an Executive Overview dashboard.

I also used AI as a supporting tool to accelerate parts of the workflow, while making analytical decisions, validating calculations, and reviewing the dashboards.

The experience strengthened my understanding of exploratory data analysis, data preparation, KPI development, DAX, dashboard design, and business-oriented analytics.


Conclusion

LogiTrack represents an end-to-end analytics project in which I transformed raw logistics datasets into interactive dashboards designed to support business performance monitoring and decision-making.

Beyond developing visualizations, the project challenged me to define business questions, understand an unfamiliar industry, investigate data quality issues, develop analytical measures, and improve the final reporting experience.

It reflects my approach to data analytics: exploring data with curiosity, asking meaningful questions, developing practical analytical solutions, and continuously improving my work.


Project Details

- Project: LogiTrack – Logistics Operations Analytics
- Project Type: Data Analytics Capstone
- Industry: Logistics & Transportation
- Primary Tool: Microsoft Power BI
- Supporting Tools: Power Query, DAX, Microsoft Excel
- Dashboards: 5