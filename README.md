# 📊 Demand vs Supply Analysis Dashboard

🚀 A Power BI project that analyzes and compares demand and supply patterns to identify gaps, optimize inventory, and support data-driven decision-making.

## 🔍 Overview

This project focuses on analyzing the relationship between demand and supply using interactive visualizations. The dashboard helps in identifying shortages, excess supply, and trends across time, regions, and product categories.

## 🎯 Objectives

* Analyze demand vs supply performance
* Identify gaps (shortage/excess)
* Monitor trends over time
* Support better inventory and business decisions

## 🛠️ Tools & Technologies

* Power BI Desktop
* Power Query (Data Cleaning)
* DAX (Data Analysis Expressions)
* CSV Dataset

## 📈 Key Features

* 📊 KPI Cards (Total Demand, Supply, Gap, Fulfillment Rate)
* 📉 Trend Analysis (Demand vs Supply over time)
* 🌍 Region-wise Analysis (Map Visuals)
* 🔍 Interactive Filters (Year, Category, Region)
* ⚡ Real-time Gap Analysis

## 🧠 DAX Measures Used

DAX
Total Demand = SUM(Demand)

Total Supply = SUM(Supply)

Demand Gap = [Total Demand] - [Total Supply]

Fulfillment Rate = DIVIDE([Total Supply], [Total Demand], 0)

## 📂 Dataset

The dataset includes the following attributes:

* Date
* Year, Month, Quarter
* Product / Category
* Region
* Demand
* Supply

📌 Used for time-based analysis and demand-supply comparison.

## 💡 Insights Generated

* Identification of demand-supply imbalance
* Region-wise performance analysis
* Product-level demand trends
* Supply efficiency tracking

## 🚀 Future Improvements

* Demand forecasting using ML
* Real-time data integration
* Inventory optimization
* Advanced DAX (YoY, rolling averages)

## 📌 Conclusion

This dashboard transforms raw data into meaningful insights using Power BI. It enables businesses to monitor demand-supply balance, improve efficiency, and make informed decisions.
