# Project Case Study: Supply Chain Control Tower

Unifying Logistics, Inventory, and Demand Forecasting in Power BI

Tools Used: Power BI, Python (Pandas/Prophet), SQL, DAX
Role: End-to-End Data Analyst & Developer

## 1. The Business Challenge: Data Silos

In a typical supply chain, transportation analysts monitor carriers, inventory planners monitor stock levels, and demand planners look at future sales. These three functions often operate in isolation, leading to costly disconnects:

- The Disconnect: High-level logistics decisions are often made without visibility into product-level stock risks. Without a unified view, a firm might rely on an unreliable carrier for high-volume lanes, jeopardizing the replenishment of critical inventory.

- The Goal: To break down these silos by building a centralized "Control Tower" dashboard. This tool visualizes the dependencies between Inbound Logistics (Macro View), Warehouse Risk (Micro View), and Future Demand (Predictive View).

## 2. The Solution: A Unified Executive Dashboard

I designed and built a multi-page Power BI application that serves as the "Front End" for three distinct analytical back-end models.

### Page 1: The Macro View (Logistics Network)

- Objective: Monitor network health and carrier reliability.

- Key Insight: Visualized the critical trade-off between Cost and Reliability. The analysis identified Budget Freight as a primary bottleneck and a major source of stockout risk. Despite handling the 3rd highest shipment volume in the network (38 shipments), they recorded the lowest OTD rate at 50% while simultaneously charging a premium Cost per Mile of $2.86.

- Features: Interactive Map, Red/Green conditional formatting for OTD%, and dynamic filtering by Region.

### Page 2: The Micro View (Inventory Risk)

- Objective: Optimize working capital by identifying "High Risk/High Cost" SKUs.

- Key Insight: A scatter plot analysis revealed outliers with high demand volatility ($\sigma_D$) and high holding costs. This page allows planners to identify which products require the most robust safety stock buffers regardless of their location in the network.

- Features: Matrix with heatmaps to highlight Reorder Points (ROP) that exceed average demand, signaling the need for safety stock review.

### Page 3: The Future View (Predictive Planning)

- Objective: Proactive capacity planning using Machine Learning.

- Key Insight: Integrated a Python-generated Prophet Forecast directly into Power BI. The visualization compares historical actuals vs. a 90-day predicted future with confidence intervals, allowing the business to anticipate demand spikes.

- Features: Error bands (Confidence Interval), MAPE/RMSE Accuracy Cards, and Zoom Sliders for temporal analysis.

## 3. Technical Architecture & Data Modeling

Merging these disparate datasets required advanced data modeling techniques to ensure a seamless user experience.

- Data Sources: The dashboard ingests CSV outputs generated from custom Python scripts (Pandas for cleaning, Prophet for forecasting) and SQL queries.

- DAX Measures: Created dynamic measures for OTD % and Total Spend to ensure accurate aggregation across the logistics network.

## 4. Strategic Impact

This Control Tower transforms data into Actionable Intelligence:

- Network Optimization: By identifying that our 3rd largest carrier (Budget Freight) is only 50% reliable, we can justify shifting volume to more dependable partners to stabilize the supply chain.

- Financial Efficiency: We moved from a "Standard Deviation" risk model to a "Forecast Error (RMSE)" model, identifying opportunities to reduce safety stock by ~45% for stable items.

- Operational Agility: The dashboard enables the team to transition from Reactive (fixing stockouts) to Proactive (adjusting orders 90 days in advance based on the Forecast).