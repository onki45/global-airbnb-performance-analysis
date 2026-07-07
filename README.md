Global Airbnb Performance Analysis
An end-to-end Data Analytics project showcasing ETL data transformation, data modeling, and an interactive Power BI dashboard tracking 279K+ global Airbnb listings

Global Airbnb Performance Analysis
📌 Overview
This project presents a comprehensive, data-driven analysis of global Airbnb performance tracking market growth, regional market share, dynamic pricing, and host trust metrics. Built entirely from raw data to an interactive Power BI dashboard, the project translates over 279K listings into actionable business insights that track performance trends across the product lifecycle stages (Introduction, Growth, Maturity, Decline, Reinvention, and Covid-19).

📊 Dataset Specifications
Source Format: Microsoft Excel / CSV format.

Volume: 279,712 unique listings across 10 global major cities.

Ecosystem Scale: Tracks 182,024 hosts, 144 distinct property types, and over 5,373K historical reviews.

Timeline Covered: Historical coverage from 2008 to 2021.

🛠️ Tools & Technologies Used
Data Cleansing & ETL: Power Query (M Formula Language)

Data Modeling & Core Analytics: Power BI Desktop, DAX

Data Visualization: Power BI Dashboarding (including Pareto charts, Ribbon charts, and matrix heatmaps)

📈 Analytical Steps & Workflow
1. Data Processing & ETL (Power Query)
Imported and merged multi-city raw tables into a single high-performance working schema.

Fixed text formatting inconsistencies, eliminated duplicate records, and handled null/missing metadata.

Transformed inconsistent date strings into standardized datetime objects to track timeline milestones (e.g., the 2019 COVID-19 drop-off).

2. Analytical Modeling & DAX Formulas
Configured logical relationships to slice analytics by geographic dimensions, room types, and time elements.

Built key DAX measures to calculate cumulative percentages for city-based market share distributions.

3. Dashboard UI/UX Design
Designed a clean, consistent multi-page layout focusing on 3 critical core perspectives: New Listings Lifecycle, Market Share & Ratings Analysis, and Review Frequencies & Host Trust Vectors.

🖥️ Dashboard Insights & Visuals
Page 1: Growth & Lifecycle Performance
Tracks listings across product development stages. Highlights a surge matching the 2015 Peak followed by local regulatory tightening in 2016-2017, leading to a strong recovery until the sudden impact of the 2019 COVID-19 pandemic.

Page 2: Market Share & Operational Ratings
Pareto Distribution: Visually isolates revenue and listing metrics by city to track market concentration.

Average Matrix Heatmaps: Breaks down core customer quality indicators (Accuracy, Cleanliness, Communication, Rating, Value) to quickly highlight low and high-performing regions.

Page 3: Trust & Review Seasonality
Evaluates host verification metrics by matching verified badges against profile photo usage.

Features a chronological ribbon chart to capture shifts in monthly review volumes across cities.

🏆 Key Results & Data Insights
The Core Market Drivers: A Pareto analysis reveals that Paris, New York City, and Sydney dominate the ecosystem—accounting for almost half of all global listings and 48% of total reviews.

The Paris Pricing Paradox: Paris stands out as the city with the highest total listing and review counts. This is heavily driven by market factors where local Hotel Room rates average $800, making private variants highly competitive alternatives ($673 for entire places, $462 for private rooms).

Host Verification Benchmarks: High-performing ecosystems are heavily tied to user trust. Data shows that 66.9% of hosts are fully verified with a profile picture, while unverified users account for less than 0.4% of active accounts.

Rating Leaderboard: Mexico City scores the highest overall customer satisfaction rating with an average score of 94.8, while Hong Kong averages the lowest at 89.7.
