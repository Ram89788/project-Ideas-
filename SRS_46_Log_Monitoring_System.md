# Software Requirements Specification (SRS)
## Project 46: Log Monitoring System with Anomaly Alerts

### 1. Project Description
An infrastructure monitoring tool designed to ingest, parse, and visualize server and application logs in real-time (similar to a lightweight Datadog or ELK stack). It uses machine learning algorithms to establish a "normal" baseline of log volume and error rates, automatically alerting DevOps engineers if an unexpected anomaly occurs.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Live log streaming terminal, time-series charts).
- **Backend:** Java Spring Boot (Elasticsearch integration, log ingestion API, anomaly algorithms).
- **Scope:** Massive data ingestion, real-time WebSocket streaming, and statistical anomaly detection.

### 3. Functionalities (Minimum 25)

#### High-Volume Log Ingestion (Backend)
1. **Log Ingestion API (`/api/logs`):** A high-throughput endpoint accepting JSON log payloads containing `timestamp`, `level` (INFO, WARN, ERROR), `service_name`, and `message`.
2. **Elasticsearch Integration:** Utilize Spring Data Elasticsearch to securely store and index millions of log lines for ultra-fast full-text search.
3. **Log Parsing & Grok Patterns:** Backend utility to parse unstructured text logs (e.g., NGINX access logs) into structured JSON objects before saving.
4. **Data Buffering:** Implement a memory buffer or lightweight queue to handle sudden massive spikes in log volume without dropping data.
5. **Log Enrichment:** Automatically append the server's IP address and environment (Prod, Staging) to the incoming log payload.

#### Real-Time Log Viewer (React)
6. **Live Tailing Terminal:** A React component mimicking a Linux terminal that uses WebSockets to stream incoming logs to the screen in real-time.
7. **Pause & Scroll:** Automatically pause the live log stream if the user scrolls up to inspect an older log.
8. **Syntax Highlighting:** Color-code logs based on severity (ERROR is red, WARN is yellow, INFO is white).
9. **Faceted Search UI:** MaterialUI Autocomplete dropdowns to quickly filter logs by `service_name`, `level`, or specific keywords.
10. **Time-Range Picker:** A robust UI component allowing users to query historical logs (e.g., "Show me logs between 2:00 AM and 2:15 AM yesterday").

#### Anomaly Detection Engine
11. **Baseline Calculation:** A scheduled Java task that analyzes the last 7 days of logs to establish a normal volume baseline (e.g., "Service A usually throws 10 ERRORs an hour").
12. **Volume Spike Detection:** Immediately flag an anomaly if the error rate suddenly jumps 3 standard deviations above the baseline.
13. **"Never-Seen-Before" Alert:** Flag a log if the specific `message` string has never appeared in the database before.
14. **Dead Service Detection:** Alert the team if a service that normally sends 100 logs a minute suddenly drops to 0 logs, indicating a silent crash.

#### Dashboards & Analytics
15. **Global Health Dashboard:** A high-level view showing total logs ingested today, total errors, and active anomalies.
16. **Log Volume Histogram:** A Recharts bar chart showing log volume over time, allowing the user to click a bar to instantly filter the log viewer to that specific hour.
17. **Top Errors Table:** Aggregate identical error messages and display a table of the "Top 10 Most Frequent Errors" over the last 24 hours.
18. **Custom Metrics Extraction:** UI to define a regex pattern (e.g., extract the `duration_ms` from an API log) and plot that specific numerical value on a line chart.

#### Alerts & Incident Management
19. **Slack/Teams Integration:** Configure Webhooks to send critical anomaly alerts directly to a company Slack channel.
20. **Alert Throttling:** Prevent alert fatigue by ensuring the system only sends one email per 30 minutes for the same ongoing anomaly.
21. **Incident Resolution:** Allow a DevOps engineer to click an anomaly alert and mark it as `Acknowledged` or `Resolved`.

#### System Architecture & Security
22. **Index Rollover (Data Pruning):** Automatically create a new Elasticsearch index every day and permanently delete indexes older than 14 days to manage disk space.
23. **API Key Authentication:** Secure the ingestion API so only authorized servers can push logs to the system.
24. **Role-Based Access Control (RBAC):** Ensure developers can only view logs for their specific microservices, while Admins can view all global logs.
25. **System Overhead Monitor:** A dashboard tracking the CPU and Memory usage of the Java application handling the heavy Elasticsearch queries.
