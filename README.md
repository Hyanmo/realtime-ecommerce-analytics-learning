# Real-time E-commerce Big Data Analytics Learning Project

A learning project for building a real-time data processing pipeline using Apache Kafka, Apache Spark Structured Streaming, Apache Hive, and Apache Superset.

The project simulates continuous e-commerce order streams, processes data in real time through a streaming pipeline, stores structured data in a Hive data warehouse, and presents key business metrics through a Business Intelligence (BI) dashboard.

The purpose of this project is to learn the architecture and workflow of a modern real-time Data Engineering system.

---

## Project Objectives

This project aims to explore the fundamental components of a real-time big data platform, including:

- Real-time data ingestion with Apache Kafka
- Stream processing using Spark Structured Streaming
- ETL (Extract, Transform, Load) pipeline implementation
- Hive data warehouse modeling (ODS / DWD / DWS / ADS)
- Business Intelligence dashboard development
- Containerized deployment with Docker Compose

---

## System Architecture

```text
Order Generator
      │
      ▼
Apache Kafka
      │
      ▼
Spark Structured Streaming
      │
      ▼
Hive Data Warehouse
      │
      ▼
Apache Superset Dashboard
```

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| Programming Language | Python |
| Message Queue | Apache Kafka |
| Stream Processing | Apache Spark Structured Streaming |
| Data Warehouse | Apache Hive |
| Distributed Storage | HDFS |
| BI Visualization | Apache Superset |
| Containerization | Docker Compose |

---

## Main Features

- Configurable real-time order generator
- Simulation of normal and promotional traffic scenarios
- Real-time data ingestion and processing
- ETL pipeline for data cleansing and transformation
- Hive-based data warehouse with layered architecture
- Business KPI calculation
- Interactive BI dashboard
- One-command deployment using Docker Compose

---

## Data Warehouse Design

The project follows a four-layer data warehouse architecture:

- ODS (Operational Data Store): Raw streaming data
- DWD (Data Warehouse Detail): Cleaned and standardized data
- DWS (Data Warehouse Summary): Aggregated business statistics
- ADS (Application Data Service): Dashboard-oriented datasets

---

## Dashboard

The BI dashboard provides real-time visualization of business metrics, including:

- Order Count
- Gross Merchandise Value (GMV)
- Transactions Per Second (TPS)
- Average Order Value (AOV)
- Product Sales Ranking
- Regional Sales Distribution
- Payment Method Distribution
- Refund Rate

---

## Deployment

Start all services with Docker Compose:

```bash
docker compose up -d
```

---

## Disclaimer

This repository is a personal learning project developed to study real-time data processing, data warehouse design, and modern Data Engineering technologies. It is intended for educational purposes only and is not designed for production environments.
