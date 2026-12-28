<h1> Impact of Weather on Food Delivery Performance – Talabat Analytics </h1>

<h2> Project Overview </h2>

This project analyzes the impact of weather conditions on food delivery performance using Talabat order data and historical weather information.

The objective is to understand how weather conditions influence delivery time, order patterns, restaurant performance, and operational efficiency across different cities.

The analysis combines SQL, Python, PostgreSQL, and Power BI to transform raw data into actionable business insights.

<h2> Business Objectives </h2>

<ul> 
<li> Analyze delivery performance across different cities. </li>
<li>Understand the relationship between weather conditions and delivery time. </li>
<li> Identify cities with higher delivery times and operational variations. </li>
<li>Evaluate restaurant-level performance. </li>
<li>Identify patterns in order volume and delivery efficiency. </li> </ul>

<h2>Tools &amp; Technologies</h2>
    <table border="1" cellpadding="8" cellspacing="0">
        <thead>
            <tr>
                <th>Tool</th>
                <th>Purpose</th>
            </tr>
        </thead>
        <tbody>
            <tr><td>Python (Pandas)</td><td>Data cleaning and transformation</td></tr>
            <tr><td>SQL</td><td>Data analysis and querying</td></tr>
            <tr><td>PostgreSQL</td><td>Data storage and management</td></tr>
            <tr><td>Power BI</td><td>Interactive dashboards and visualization</td></tr>
            <tr><td>DAX</td><td>Calculated measures and KPIs</td></tr>
            <tr><td>Open-Meteo API</td><td>Historical weather data</td></tr>
        </tbody>
    </table>
    <h2>Dataset Overview</h2>
    <p>
        The project covers the period from September 2021 to January 2022.
    </p>
    <table border="1" cellpadding="8" cellspacing="0">
        <thead>
            <tr>
                <th>Dataset</th>
                <th>Records</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr><td>Fact Orders</td><td>119,885</td><td>Order-level delivery and transaction data</td></tr>
            <tr><td>Vendor Dimension</td><td>6,151</td><td>Restaurant/vendor information</td></tr>
            <tr><td>Date Dimension</td><td>124</td><td>Calendar attributes</td></tr>
            <tr><td>Weather Hourly</td><td>62,496</td><td>Hourly weather observations</td></tr>
        </tbody>
    </table>
    <h2>Project Workflow</h2>
    <ol>
        <li><strong>Data Collection:</strong> Obtained food delivery order data and historical weather data from Open-Meteo.</li>
        <li><strong>Data Cleaning:</strong> Used Python and Pandas to clean, transform, and prepare the datasets.</li>
        <li><strong>Data Storage:</strong> Loaded the processed datasets into PostgreSQL.</li>
        <li><strong>Data Analysis:</strong> Used SQL to analyze delivery performance, city-level trends, and operational metrics.</li>
        <li><strong>Data Visualization:</strong> Developed interactive Power BI dashboards using DAX measures.</li>
    </ol>
    <h2>Dashboard Pages</h2>
   <h3>1. Overview</h3>
<ul>
    <li>High-level summary of food delivery performance.</li>
    <li>KPIs for orders and delivery operations.</li>
    <li>Overall delivery trends and performance comparisons.</li>
    <li>Summary of operational performance across cities and restaurants.</li>
</ul>
<img width="1327" height="745" alt="image" src="https://github.com/user-attachments/assets/33c54a9c-3b56-4a14-9e8f-1effda816855" />


<h3>2. Restaurant Analysis</h3>
<ul>
    <li>Restaurant-level order performance.</li>
    <li>Delivery time analysis.</li>
    <li>Comparison of vendor performance.</li>
</ul>
<img width="1327" height="741" alt="image" src="https://github.com/user-attachments/assets/c21fe646-8ccb-4abd-abab-0ab92154f2b7" />


<h3>3. City Analysis</h3>
<ul>
    <li>Order distribution across cities.</li>
    <li>City-level delivery performance.</li>
    <li>Comparison of average and median delivery times.</li>
</ul>
<img width="1325" height="741" alt="image" src="https://github.com/user-attachments/assets/3685049d-3aec-4fd0-a5e9-2d7e6abb3aef" />

<h3>4. Weather Analysis</h3>
<ul>
    <li>Weather conditions and delivery performance.</li>
    <li>Analysis of delivery patterns across weather conditions.</li>
    <li>Exploration of the relationship between weather and delivery operations.</li>
</ul>
<img width="1323" height="742" alt="image" src="https://github.com/user-attachments/assets/92deeb64-b441-41ab-8178-c7e3aca859e5" />
    <h2>Key Findings</h2>
    <ul>
        <li>Delivery performance varies considerably across cities.</li>
        <li>Median delivery times differ across locations, highlighting operational differences.</li>
        <li>Restaurant and city-level analysis helps identify variations in delivery efficiency.</li>
        <li>Weather data provides additional context for investigating potential external factors affecting delivery performance.</li>
    </ul>
    <h2>Skills Demonstrated</h2>
    <ul>
        <li>Data Cleaning and Transformation</li>
        <li>Exploratory Data Analysis (EDA)</li>
        <li>SQL Querying and Analysis</li>
        <li>PostgreSQL Database Management</li>
        <li>Python and Pandas</li>
        <li>Power BI Dashboard Development</li>
        <li>DAX Measures</li>
        <li>Business and Operational Analysis</li>
        <li>Data Visualization</li>
    </ul>
    <h2>Project Objective</h2>
    <p>
        To demonstrate an end-to-end data analytics workflow by combining
        multiple data sources, analyzing operational performance, and presenting
        business insights through interactive dashboards.
    </p>
