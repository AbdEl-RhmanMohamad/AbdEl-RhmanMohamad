## Hi there 👋 I'm AbdEl-Rhman Ashraf Mohamad — Data Engineer | ETL/ELT, CDC & Data Warehousing | Banking BI

<!--
**AbdEl-RhmanMohamad/AbdEl-RhmanMohamad** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
# 

# 🔭About Me:
I am a Data Engineer building end-to-end data pipelines and data warehouses for banking and enterprise clients: ETL/ELT design, incremental loads, Change Data Capture (CDC), SCD Type 2, data quality and reject handling, medallion architecture (Bronze/Silver/Gold), and streaming ingestion where the business need calls for it. My core stack is SQL, Talend (Qlik Talend Core Certified), and Tableau Server administration (high-availability clusters); I have also used Kafka, Airflow, Docker, and Alteryx as supporting tools to solve specific delivery problems alongside my main work — the engineering patterns transfer across tools, from GUI ETL to code-based pipelines. I also bring strong BI delivery experience in Tableau and Power BI, turning raw data into dashboards that drive decisions.

## 👨‍💻 Professional Experience
### Data Engineer
Dataplus Information Systems | Mar 2026 – Present, Egypt

- ETL/ELT and data integration with Talend for banking and enterprise BI clients.
- Tableau Server administration: high-availability clusters, deployment, and on-site admin training.
- Building AI/MCP tooling for Talend Studio to generate and validate ETL jobs from natural language.

### Data Production Analyst
Worldpanel by Numerator | Apr 2025 – Mar 2026, Egypt

- Data production and quality for consumer panel data: validation, deduplication, and delivery pipelines.

### Data Analyst
Croco IT (Part-time from Apr 2025, alongside Worldpanel) | Dec 2024 – Sep 2025, Egypt

- Data analysis and BI reporting: SQL, Power BI, and Tableau dashboards for business clients.

### Power BI Developer (Professional Training)
Information Technology Institute (ITI) | May 2024 – Sep 2024, Egypt

- Designed and built databases and data warehouse models.
- Created interactive dashboards using MS Power BI and Tableau.
- Designed ETL and data pipelines using SSIS.


## :mag_right: Projects

### **Data Engineering (Talend)**

#### Talend Medallion Data Warehouse [here](https://github.com/AbdEl-RhmanMohamad/talend-medallion-data-warehouse)
This Talend project demonstrates building a complete Bronze → Silver → Gold medallion data warehouse for e-commerce data in SQL Server. Key points include:

1. **Bronze Ingestion**: Ingested transaction CSV files with schema compliance checks and reject handling, and enriched customer data using a REST API call.
2. **Silver Transformation**: Cleaned and deduplicated data, applied data-quality rules with a quality log, and forward-filled daily currency rates.
3. **SCD Type 2**: Implemented slowly changing dimension Type 2 on the customer dimension to track historical changes.
4. **Gold Analytics**: Built daily and monthly sales summaries and top-10 customers reports with currency conversion to EGP.
5. **Incremental Load**: Added an idempotent incremental load so re-running does not duplicate data.

#### Talend Features Preview [here](https://github.com/AbdEl-RhmanMohamad/talend-features-preview)
- **Joining Data Sources**: Joined multiple file sources in tMap with lookup rejects and schema compliance checks.
- **Positional File Processing**: Parsed fixed-width positional files into structured records.
- **File Lifecycle Control**: Automated file transfer and archiving with FTP and SSH.

#### Talend Kafka Streaming CDC [here](https://github.com/AbdEl-RhmanMohamad/talend-kafka-streaming-cdc)
- **Change Data Capture**: Captured customer changes from PostgreSQL using Talend CDC in a continuous loop.
- **Kafka Producer**: Serialized changes to XML and produced them to an Apache Kafka topic.
- **Streaming Consumer**: Consumed the topic with a Spark Streaming job, extracted XML fields, and loaded a PostgreSQL target table.

### **Power BI**

#### AdventureWorks-OLTP Sales Overview [here](https://github.com/AbdEl-RhmanMohamad/Adventure-Works-OLTP-Sales-Overview)

This Power BI project demonstrates the comprehensive process of extracting, modeling, and analyzing sales data from the Adventure Works database. Key points include:

1. **Data Source**: Utilized the Adventure Works OLTP database with Direct Query.
2. **Data Extraction**: Retrieved data from essential tables, views and function.
3. **Date Table Creation**: Implemented an M language script to generate a comprehensive date dimension table for enhanced time-based analysis.
4. **Data Transformation**: Cleaned and prepared the dataset by renaming tables and columns and removing unused data.
5. **Data Modeling**: Structured data into a star schema for efficient querying and analysis.
6. **Measures**: Created a set of critical measures for analysis, including the use of USERELATIONSHIP function to manage Inactive Relationships in a Role-Playing Dimension.
7. **Visualization**: Developed insightful dashboards to highlight trends, sales performance, and key business metrics.

#### Bingo Sales [here](https://github.com/AbdEl-RhmanMohamad/Bingo-Sales-Data-Analysis-Project)
- **Data Analysis & Visualization**: Utilized Excel to analyze retail invoice data, creating pivot tables and performing calculations to draw insights.
- **Database & ETL Development**: Designed a star schema model using SQL Server and developed an ETL pipeline with SSIS to populate a data warehouse.
- **Business Intelligence Reporting**: Crafted a descriptive analysis dashboard in Power BI, focusing on aesthetic design and insightful data presentation.

#### KPMG AU Data Analytics Job Simulation on Forage [here](https://github.com/AbdEl-RhmanMohamad/KPMG-AU-Data-Analytics)
- Completed a simulation focused on advising a client on customer targeting with the Data, Analytics & Modelling team
- Assessed data quality and completeness in preparation for analysis
- Analysed data to target high-value customers based on demographics and attributes
- Developed dashboards to communicate findings with visuals

#### Data Analysis Project - AdventureWorks [here](https://github.com/AbdEl-RhmanMohamad/Data-Analysis-Project-AdvantureWorks)
- Analyzed sales performance using the Adventure Works dataset.
- Used SQL to build a data warehouse and perform queries for data cleaning and exploration.
- Used Power BI to analyze data and create a dashboard.

#### Cyclistic Bike-Share Case Study [here](https://github.com/AbdEl-RhmanMohamad/Cyclistic-Bike-Share-Case-Study)
- Analyzed customer behavior for a bike-share company as part of the Google Data Analytics Course.
- Applied descriptive statistics to answer business questions and provide recommendations.
- Conducted data extraction, cleansing, and analysis using Python and Power BI to create a dashboard.

### **Tableau**

#### Super Store Tableau Project [here](https://github.com/AbdEl-RhmanMohamad/Sales-Analysis-Using-Tableau)
- This project involves creating various visualizations and reports using Tableau to analyze sales and profit data.
- The tasks include generating detailed reports, forecasts, and interactive dashboards.


## :scroll: Courses and Certificates
- **Qlik Talend Core Data Integration Certified Developer** [here](https://www.credly.com/badges/299acd56-28a5-49fc-8e05-e3368693200f/) | Oct 2026 – Oct 2028
- **Microsoft Certified: Fabric Analytics Engineer Associate** [here](https://learn.microsoft.com/en-us/users/abdelrhmanmohamad-3473/credentials/195f50b9c1ac1af3) | Jun 2024 – Jun 2025
- **Google Data Analytics Professional Certificate** [here](https://www.credly.com/badges/b1683a4c-3098-4d29-9ef7-3c851e84d1a6/public_url) | Jul 2022 – Aug 2023
- **Google Advanced Data Analytics Professional Certificate** | May 2023 – Aug 2023
- **Data Analysis Professional Nanodegree Program - FWD Scholarship** [here](https://www.udacity.com/certificate/KRHDCVCE) | Feb 2021 – Mar 2021

## :man_student: Education
- **High Education Initiative Scholarships, The USAID and AmidEast** | Sep 2015 – Nov 2020, Egypt
- **Bachelor of Science: Chemistry, Assiut University** | Sep 2015 – Feb 2020, Assiut, Egypt
- **Student Exchange Program, University of Nebraska -Lincoln** | Jun 2018 – Aug 2018, Nebraska, USA


## :hammer_and_wrench: Skills
- Talend, ETL/ELT, CDC, Data Integration, SQL, Microsoft SQL Server, PostgreSQL, Kafka, Database, Data Warehouse, Tableau Server, SSIS, SSRS, SSAS, Microsoft Fabric, Power BI, Tableau, Excel, Data Analysis, Data Visualization, Communication Skills, Problem-Solving


## 📫Contact Me
- **Email**: [abdelrhman.a.mohamad@gmail.com](mailto:abdelrhman.a.mohamad@gmail.com)
- **LinkedIn**: [AbdEl-Rhman Ashraf Mohamad](https://www.linkedin.com/in/abdelrhmanmohamad/)
