# Tracker for GitHub Issues

## Objective

In open-source development, GitHub's issue-tracking systems are crucial in managing bugs, feature requests, and tasks. However, time restraints often interfere with issue resolving, and accurately predicting the time required to fix an issue can pose a challenge. This is due to various factors such as issue complexity, contributor engagement, and repository activity. 
Estimating issue resolution times accurately can aid massively in project planning and allocating resources. The goal of this project is to collect, process, and analyze issue-related data from GitHub at a large scale in order to identify developer trends. A predictive model was the developed using this data to help predict resolution times of issues in hopes of enabling more informed project planning and resource allocation for developers and contributors.

## System Architecture

![System Architecture](images/system_architecture.png)

## Data Ingestion

### Historical Data
Ingest compressed .gz files directly from [GH Archive](https://www.gharchive.org/) through Azure Data Factory
- 1 Hour of github events data takes up approximately 70 Mib
- Time range: 2024-03-01-0 ~ 2025-02-28-23 (1 year)

Pipeline:
1. Timestamps generated using `generate_timestamps.py`.
2. Upload it to blob storage.
3. Look up `timestamps.json`.
4. Loop through `timestamps.json` to ingest data hourly.



### Real-Time (Streaming) Data
Ingest real-time events from (GitHub Firehose)[https://github-firehose.libraries.io/].

In our streaming pipeline, real-time GitHub events are ingested from GitHub Firehose using a Dockerized Container App, which captures only issue-related events for efficiency. These filtered events are then published to Azure Event Hub, which triggers an Azure Function App. This Function App processes each event, loads the pre-trained model weights from the Gold layer, and performs real-time predictions using the incoming issue data. The prediction outputs are then written back to the Gold layer and made available for visualization in Power BI.

## Data Processing

### Bronze To Silver

![Bronze To Silver](/images/bronze2silver.png)

### Silver To Gold

![Silver To Gold](/images/silver2gold.png)

## PowerBI Dashboard

### Data Analysis

![GitHub Issue Data](/images/dashboard1.png)

### Machine Learning Analysis

![Machine Learning Dashboard](/images/dashboard2.png)
