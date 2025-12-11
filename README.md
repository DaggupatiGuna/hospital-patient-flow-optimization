Hospital Patient Flow Optimization Using AWS (S3, Glue, Athena, SageMaker)
End-to-End Healthcare Data Engineering + Simulation Project

This project builds a complete cloud-native analytics platform to optimize hospital Emergency Department (ED) wait times using AWS Data Engineering and Operations Simulation.

Project Highlights

Full Data Lake → ETL → Warehouse → Analytics pipeline on AWS

Built using S3, Glue, Athena, and SageMaker

Created a Fact ED Wait Times table for hospital operations

Identified peak congestion hours, department bottlenecks, and weekend vs weekday patterns

Designed an Efficiency Simulation Engine

Generated cost savings and time savings models

Visualized insights directly in SageMaker

🏗️ Architecture

🧊 Data Lake Structure
s3://hospital-analytics-project/
│── raw/
│── processed/
│── curated/

🔄 ETL (AWS Glue Job)

Converted CSV → Parquet

Cleaned missing values

Standardized column types

Loaded curated dataset for Athena

Glue script located in:

glue/glue_job_script.py

🗄️ Athena Warehouse
Key tables:

fact_ed_wait_times

sim_dept_efficiency

vw_cost_savings

Example Query (Peak Hours)
SELECT arrivalhour, COUNT(*) AS visits
FROM fact_ed_wait_times
GROUP BY arrivalhour
ORDER BY arrivalhour;

📊 SageMaker Analysis
1. Peak Hours

2. Department Wait Times

3. Efficiency Simulation (10–30%)

4. Cost Savings Per Day

🧮 Simulation Modeling
Efficiency → Time Saved

20% efficiency → ~30 min saved

30% efficiency → ~40–45 min saved

Time Saved → Cost Saved
minutes_saved * visit_count * 2.5 = cost_saved_per_day_usd

🎯 Business Impact

Reduced patient wait times

Identified staffing shortages

Optimized peak-hour operations

Quantified cost savings from efficiency improvements

Created data-driven hospital decision framework

🧰 Tech Stack
Layer	Service
Storage	AWS S3
ETL	AWS Glue
Warehouse	Amazon Athena
Analysis	SageMaker SQL + Visuals
Format	Parquet
📂 Repository Structure
sql/            → Athena SQL scripts
glue/           → ETL scripts
sagemaker-analysis/ → Visual outputs
notebooks/      → Querybooks (.sqlnb)
architecture/   → AWS diagrams
data-samples/   → Small sample CSVs

🤝 Author

Guna Daggupati
LinkedIn: https://linkedin.com/in/gunaddaggupati
