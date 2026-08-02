# Real-time E-commerce Big Data Analytics

> Development Guide (开发手册)

---

# Project Information （项目信息）

| Item | Description |
|------|-------------|
| Project Name | Real-time E-commerce Big Data Analytics |
| Version | v0.1.0 |
| Status | 🚧 In Development |
| Language | Python |
| Deployment | Docker Compose |

---

# Project Goal （项目目标）

Build a real-time data engineering platform for an e-commerce system.

（构建一个实时电商数据平台。）

The project covers the complete real-time data pipeline:

- Data Generation
- Data Ingestion
- Stream Processing
- Data Warehouse
- Business Intelligence

（完整学习实时数据平台各个组件。）

---

# System Architecture （系统架构）

```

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

# Technology Stack （技术栈）

| Component | Technology |
|------------|------------|
| Language | Python |
| Message Queue | Apache Kafka |
| Stream Processing | Spark Structured Streaming |
| Storage | HDFS |
| Data Warehouse | Apache Hive |
| Visualization | Apache Superset |
| Deployment | Docker Compose |

---

# Data Warehouse Architecture （数据仓库架构）

The project uses a four-layer warehouse architecture.

（采用企业常见四层数仓。）

```

ODS
↓

DWD
↓

DWS
↓

ADS

```

| Layer | Description | 中文 |
|---------|------------|------|
| ODS | Raw Data | 原始数据 |
| DWD | Clean Data | 明细层 |
| DWS | Summary Data | 汇总层 |
| ADS | BI Dataset | 应用层 |

---

# Development Roadmap （开发路线）

## Phase 1 - Project Initialization

### Objective

Initialize the project structure.

（初始化项目。）

### Tasks

- [x] Create Git repository
- [x] Create project folders
- [x] Initialize README
- [x] Create docker-compose.yml

### Status

```

✅ Completed

```

### Notes

```

明确项目结构，项目各个组件之间关系。
docker-compose.yml 中定义了项目的各个组件，包括 Kafka、Spark、HDFS、Hive、Superset 等。

Clarify structure and the relationship between components.
In docker-compose.yml, each component is defined as a service with its own container name.

```

---

## Phase 2 - Docker Environment

### Objective

Deploy all services using Docker Compose.

（部署开发环境。）

### Deployment Workflow （部署流程）

All services are deployed using Docker Compose.
（所有服务使用 Docker Compose 部署。）

Configuration is separated into three parts:

（配置分为三部分：）

* `.env`: Store environment variables, such as image versions, ports, and IDs.
  （保存环境变量，如镜像版本、端口和 ID。）

* `docker-compose.yml`: Define services, containers, networks, and volumes.
  （定义服务、容器、网络和数据挂载。）

* `config/`: Store custom software configuration files.
  （保存需要手动维护的软件配置。）

* `data/`: Store persistent service data.
  （保存服务运行数据。）

Deployment steps:

（部署步骤：）

1. Configure `.env` and service settings.
   （配置环境变量和服务参数。）

2. Initialize required storage or metadata.
   （初始化需要的存储或元数据。）

3. Start services:

```bash
docker compose up -d
```

4. Check service status:

```bash
docker compose ps
```

This workflow will be used for Kafka, Spark, Hive, and other services.

（该流程适用于 Kafka、Spark、Hive 等所有服务。）


### Tasks

- [x] Kafka(KRaft)
- [ ] Spark
- [ ] Hive
- [ ] HDFS
- [ ] Superset

### Status

```

🔄 In Progress

```

### Notes

```

Apache Kafka docs official：[https://kafka.apache.org/](https://kafka.apache.org/)
Kafka会提供一个启动程序，所以我们只需要控制特定变量即可，如 Kafka 镜像版本、端口、ID 等。

Kafka provide a program to start Kafka cluster. So we just need to control the environment variables.


```

---

## Phase 3 - Kafka

### Objective

Learn Kafka basics.

（学习 Kafka。）

### Topics

- Producer
- Consumer
- Topic
- Partition
- Offset

### Tasks

- [x] Create Topic
- [ ] Send Messages
- [ ] Receive Messages

### Status

```

🔄 In Progress

```

### Notes

```
# Order Generator -> Producer -> Topic -> Partition -> Consumer -> Offset



```

---

## Phase 4 - Order Generator

### Objective

Generate simulated e-commerce orders.

（模拟订单。）

### Order Schema

```

order_id
user_id
product_id
category
province
city
price
quantity
payment_type
order_time

```

### Tasks

- [ ] Random Orders
- [ ] Promotion Traffic
- [ ] Refund Orders

### Status

```

⏳ Not Started

```

---

## Phase 5 - Spark Structured Streaming

### Objective

Process Kafka streams.

（实时处理数据。）

### Tasks

- [ ] Read Kafka
- [ ] Parse JSON
- [ ] Clean Data
- [ ] Convert Timestamp

### Status

```

⏳ Not Started

```

---

## Phase 6 - Hive & HDFS

### Objective

Store streaming data.

（存储数据。）

### Tasks

- [ ] Create Database
- [ ] Create Tables
- [ ] Write Data

### Status

```

⏳ Not Started

```

---

## Phase 7 - ODS Layer

### Objective

Store raw data.

（原始数据层。）

### Table

```

ods_orders

```

### Tasks

- [ ] Daily Partition
- [ ] Save Raw Records

### Status

```

⏳ Not Started

```

---

## Phase 8 - DWD Layer

### Objective

Clean business data.

（明细层。）

### Tasks

- [ ] Remove Null
- [ ] Remove Duplicate
- [ ] Standardize Fields

### Table

```

dwd_orders

```

### Status

```

⏳ Not Started

```

---

## Phase 9 - DWS Layer

### Objective

Aggregate business statistics.

（汇总层。）

### KPIs

- GMV
- Order Count
- TPS
- Product Sales

### Table

```

dws_sales_summary

```

### Status

```

⏳ Not Started

```

---

## Phase 10 - ADS Layer

### Objective

Prepare BI datasets.

（应用层。）

### Table

```

ads_dashboard

```

### KPIs

- GMV
- TPS
- AOV
- Refund Rate

### Status

```

⏳ Not Started

```

---

## Phase 11 - Dashboard

### Objective

Visualize business metrics.

（可视化。）

### Charts

- GMV
- Order Count
- TPS
- Sales Trend
- Product Ranking
- Province Ranking

### Status

```

⏳ Not Started

```

---

## Phase 12 - Optimization

### Objective

Optimize the system.

（性能优化。）

### Topics

- Checkpoint
- Watermark
- Partition
- Performance
- Monitoring

### Status

```

⏳ Not Started

```

---

# Project Directory （项目目录）

```

project/

├── docker/
├── kafka/
├── spark/
├── generator/
├── hive/
├── dashboard/
├── scripts/
├── docs/
├── data/
├── logs/
├── tests/
├── config/
├── docker-compose.yml
└── README.md

```

---

# Learning Notes （学习笔记）

## Kafka

### Concept

```
Kafka is a distributed streaming platform. It is used to process and store events. It like a postman for data. And it appends events like logs. One kind of event is called a `topic`. And `partition` is a way to divide a topic into multiple parts. Each partition is a sequence of events. So customers will get messages very quickly. `offset` is used to track the position of the message in the partition. It makes us can read messages from any position in the partition.

```

### Commands

```bash
# Kafka bash
docker exec -it kafka bash

# Kafka check topics
/opt/kafka/bin/kafka-topics.sh --list --bootstrap-server kafka:9092

# Kafka create topic
/opt/kafka/bin/kafka-topics.sh \
--create \
--topic orders \
--partitions 3 \
--replication-factor 1 \
--bootstrap-server kafka:9092

# Kafka describe topic
/opt/kafka/bin/kafka-topics.sh \
--describe \
--topic orders \
--bootstrap-server kafka:9092

# Kafka metadata log
ls /tmp/kafka-logs

# Kafka Producer(/opt/kafka/bin/kafka-console-producer.sh)
/opt/kafka/bin/kafka-console-producer.sh \
--topic orders \
--bootstrap-server kafka:9092

# Kafka Consumer(/opt/kafka/bin/kafka-console-consumer.sh)
/opt/kafka/bin/kafka-console-consumer.sh \
--topic orders \
--bootstrap-server kafka:9092 \
--from-beginning \
--group console-consumer-95794

# Check consumer group and committed offsets
/opt/kafka/bin/kafka-consumer-groups.sh \
--bootstrap-server kafka:9092 \
--describe \
--group console-consumer-95794

```

### Summary

```

...

```

---

## Spark

### Concept

```

...

```

### Commands

```

...

```

### Summary

```

...

```

---

## Hive

### Concept

```

...

```

### Commands

```

...

```

### Summary

```

...

```

---

# Development Log （开发日志）

| Date | Phase | Status | Notes |
|------|-------|--------|------|
| 2026-07-31 | Phase 1 | ✅ | Project initialized |
| 2026-08-02 | Phase 2 | 🔄 In Progress | Deployed Kafka(Singal mode) |
| 2026-08-02 | Phase 3 | 🔄 In Progress | Tested Kafka producer and consumer with built-in tools |



---

# Common Commands （常用命令）

## Docker

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

---

## Kafka

```bash
kafka-topics.sh --list
```

---

## Spark

```bash
spark-submit app.py
```

---

## Hive

```sql
SHOW DATABASES;
SHOW TABLES;
```

---

# Progress Tracker （进度）

| Phase | Status |
|---------|--------|
| Phase 1 | ✅ Completed |
| Phase 2 | ⏳ |
| Phase 3 | ⏳ |
| Phase 4 | ⏳ |
| Phase 5 | ⏳ |
| Phase 6 | ⏳ |
| Phase 7 | ⏳ |
| Phase 8 | ⏳ |
| Phase 9 | ⏳ |
| Phase 10 | ⏳ |
| Phase 11 | ⏳ |
| Phase 12 | ⏳ |

---

# TODO

- [ ] Complete Docker environment
- [ ] Complete Kafka pipeline
- [ ] Complete Spark Streaming
- [ ] Complete Hive warehouse
- [ ] Complete Dashboard
- [ ] Optimize performance

---

# License

This project is for learning purposes only.

（本项目仅用于学习。）
