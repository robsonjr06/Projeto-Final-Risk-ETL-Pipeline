# 📊 Risk ETL Pipeline with Airflow

This project simulates a real-world data engineering pipeline focused on risk monitoring and governance.

## 🎯 Objective
Build an ETL pipeline to process Key Risk Indicators (KRIs):
- Failed login attempts
- System errors
- Security alerts

## 🧱 Architecture
Extract → Transform → Load → PostgreSQL  
Orchestrated with Apache Airflow

## 🚀 Features
- Modular ETL pipeline (Airflow DAG)
- Risk score calculation
- Risk classification (LOW / MEDIUM / HIGH)
- PostgreSQL integration
- XCom usage for task communication

## 🗄️ Database
- PostgreSQL (Dockerized)
- Structured schema for analytics

## ⚙️ How to Run

docker-compose up -d  
airflow standalone

## 📌 Example Query

SELECT risk_level, COUNT(*)  
FROM risk_events  
GROUP BY risk_level;
