# Software Requirements Specification (SRS)
## Project 45: Query Performance Analyzer (SQL Insights)

### 1. Project Description
A database administration and developer tool designed to monitor, log, and analyze SQL queries executed against a production database. It identifies "slow queries," analyzes their execution plans, and suggests optimizations (like adding missing indexes) to improve overall application performance.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Code highlighters, analytical graphs).
- **Backend:** Java Spring Boot (SQL parsing, JDBC interceptors, execution plan fetching).
- **Scope:** Heavy SQL parsing, statistical latency tracking, and actionable optimization logic.

### 3. Functionalities (Minimum 25)

#### Query Interception & Logging (Backend)
1. **JDBC Proxy / Interceptor:** A Spring configuration that wraps the standard database connection to intercept, time, and log every SQL query executed by the target application.
2. **Query Normalization:** A Java service that strips hardcoded values from queries (e.g., changing `SELECT * FROM users WHERE id = 5` to `SELECT * FROM users WHERE id = ?`) to group identical queries together.
3. **Execution Time Tracking:** Calculate the exact millisecond latency of every intercepted query.
4. **Asynchronous Logging:** Use a background thread or Kafka to save the query logs to the analyzer's database without slowing down the primary application.
5. **Slow Query Threshold:** A configurable setting (e.g., > 500ms) that flags a query as a "Slow Query" requiring attention.

#### The Analytics Dashboard (Frontend)
6. **Global Health Overview:** A dashboard showing Total Queries/sec, Average Latency, and the number of Slow Queries detected today.
7. **The "Top Offenders" Table:** A MaterialUI DataGrid listing normalized queries sorted by "Total Time Consumed" (Average Latency * Execution Count).
8. **Query Detail View:** A dedicated page showing the raw, formatted SQL syntax (using Monaco Editor) and its historical performance.
9. **Latency Scatter Plot:** A Recharts graph plotting the execution time of a specific query over the last 24 hours to spot intermittent spikes.
10. **Percentile Tracking:** Display the P50, P90, and P99 latency for each query, providing a more accurate picture than a simple average.

#### Optimization & Insights
11. **Explain Plan Fetcher:** A button in the UI that triggers the backend to run an `EXPLAIN ANALYZE` command against the target database for that specific query and parse the result.
12. **Visual Explain Plan:** Translate the messy text output of an `EXPLAIN` command into a visual tree diagram (using React-Flow or D3.js) showing table scans vs. index scans.
13. **Missing Index Detection:** A heuristic algorithm that scans queries featuring `WHERE` or `JOIN` clauses on columns that lack indexes, explicitly suggesting a `CREATE INDEX` command.
14. **N+1 Problem Detector:** Logic that detects if the same query is executed 100+ times in a single second with different IDs, highlighting a classic ORM N+1 issue.

#### Alerts & Thresholds
15. **Anomaly Spikes:** Alert the engineering team via Slack/Email if the global average latency suddenly increases by 200%.
16. **New Slow Query Alert:** Send a notification the very first time a previously fast query crosses the "Slow Query Threshold" after a new code deployment.
17. **Custom Alert Rules:** Admins can set rules like "Alert me if ANY query on the `payments` table takes longer than 2 seconds."

#### Data Management & Security
18. **Data Masking (PII):** Ensure the normalization process strips all potentially sensitive user data (emails, passwords) from the logged SQL string before saving it to the database.
19. **Data Retention Cron:** Automatically aggregate logs older than 7 days into daily averages, deleting the raw individual executions to save massive amounts of disk space.
20. **Read-Only Connections:** Ensure the Explain Plan Fetcher uses a strictly read-only database user to prevent accidental data modification.
21. **JWT Authentication:** Secure the dashboard so only authorized DBAs or Senior Developers can access it.

#### Advanced Capabilities
22. **Comparison View:** Compare the performance profile of the database "Yesterday vs. Today" to measure the impact of a recent deployment.
23. **Export to CSV:** Download the Top 100 Slowest Queries report.
24. **Database Load Visualization:** A stacked area chart showing which specific tables are receiving the most Read vs. Write operations.
25. **Admin Monitoring:** A page to monitor the overhead introduced by the analyzer itself, ensuring the interceptor isn't adding more than 2-3ms of latency to the main app.
