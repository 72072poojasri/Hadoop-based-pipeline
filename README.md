# Hadoop-Based Data Processing Pipeline

## Overview

This project implements a distributed data processing pipeline using Hadoop HDFS, Apache Spark, Apache Airflow, and Docker Compose. The platform is designed to process large-scale Call Detail Record (CDR) datasets and execute multiple analytical workloads through automated workflows.

The solution provides a containerized environment that combines distributed storage, scalable data processing, workflow orchestration, and automated dataset generation.

---

## Technology Stack

* Hadoop HDFS
* Apache Spark
* Apache Airflow
* PostgreSQL
* Docker Compose
* Python

---

## System Architecture

The pipeline consists of the following components:

* **Hadoop HDFS** for distributed storage of input and processed data.
* **Apache Spark** for large-scale data processing and analytics.
* **Apache Airflow** for scheduling and workflow orchestration.
* **PostgreSQL** as the metadata database for Airflow.
* **Docker Compose** for container deployment and service management.
* **Data Generator** for creating synthetic CDR datasets used for testing and analysis.

---

## Services

The application environment includes the following services:

| Service           | Purpose                  |
| ----------------- | ------------------------ |
| namenode          | Hadoop HDFS NameNode     |
| datanode          | Hadoop HDFS DataNode     |
| spark-master      | Spark Cluster Master     |
| spark-worker      | Spark Worker Node        |
| airflow           | Airflow Web Server       |
| airflow-scheduler | Airflow Scheduler        |
| airflow-db        | PostgreSQL Database      |
| data-generator    | Synthetic Data Generator |

---

## Project Structure

```text
Hadoop-based-pipeline/
│
├── docker-compose.yml
├── Dockerfile.airflow
├── README.md
├── run_pipeline.sh
│
├── dags/
│   ├── top_callers_dag.py
│   ├── tower_heatmap_dag.py
│   ├── anomalous_calls_dag.py
│   └── revenue_recon_dag.py
│
├── jobs/
│   ├── top_callers.py
│   ├── tower_heatmap.py
│   ├── anomalous_calls.py
│   └── revenue_recon.py
│
├── data/
│   └── generate_records.sh
│
└── output/
```

---

## Dataset Information

The pipeline generates a large-scale synthetic CDR dataset for analytical processing.

Dataset characteristics include:

* Approximately 2 million call records.
* Multiple call types including Voice, SMS, and Data.
* Randomized callers, receivers, towers, and timestamps.
* High-volume caller records for skew-analysis scenarios.
* Data suitable for anomaly detection and revenue validation workloads.

---

## Setup and Deployment

Start all services:

```bash
docker-compose up --build -d
```

Verify service status:

```bash
docker-compose ps
```

Stop all services:

```bash
docker-compose down
```

---

## Pipeline Execution

The project supports execution of multiple analytics jobs.

Run a specific workflow using:

```bash
bash run_pipeline.sh top_callers
```

```bash
bash run_pipeline.sh tower_heatmap
```

```bash
bash run_pipeline.sh anomalous_calls
```

```bash
bash run_pipeline.sh revenue_recon
```

---

## Supported Analytics

| Job Name        | Description                                         |
| --------------- | --------------------------------------------------- |
| top_callers     | Identifies top customers based on spending patterns |
| tower_heatmap   | Analyzes tower utilization statistics               |
| anomalous_calls | Detects unusual calling behavior and anomalies      |
| revenue_recon   | Performs revenue reconciliation and validation      |

---

## Output Management

Execution results are stored under the output directory.

```text
output/<job_name>/<run_id>/
```

Each execution generates:

* Processed analytical results
* Manifest metadata file
* Execution-specific output directory

---

## Manifest File Structure

Each completed job produces a manifest file containing execution metadata.

Example:

```json
{
  "job_name": "string",
  "run_id": "string",
  "execution_timestamp_utc": "ISO 8601",
  "input_path": "string",
  "output_path": "string",
  "input_record_count": 0,
  "output_record_count": 0,
  "status": "SUCCESS"
}
```

---

## Verification

Execute a workflow:

```bash
bash run_pipeline.sh top_callers
```

List generated outputs:

```bash
docker exec -it spark-master sh -c "ls /output/<job_name>/<run_id>"
```

Display manifest details:

```bash
docker exec -it spark-master sh -c "cat /output/<job_name>/<run_id>/_MANIFEST.json"
```

---

## Airflow Integration

The platform includes Airflow DAGs for orchestrating analytical jobs.

Available workflows:

* Top Callers Analysis
* Tower Utilization Heatmap
* Anomalous Call Detection
* Revenue Reconciliation

Airflow provides centralized monitoring, execution tracking, and workflow management.

---

## Security and Configuration

* No sensitive credentials are stored in the repository.
* Configuration values can be managed through environment variables.
* Services are isolated through Docker containers.
* The environment can be deployed consistently across different systems.

---

## Summary

This project demonstrates the integration of Hadoop, Spark, Airflow, and Docker into a unified data engineering platform. The solution supports large-scale dataset generation, distributed processing, workflow automation, and analytical reporting within a containerized environment.
