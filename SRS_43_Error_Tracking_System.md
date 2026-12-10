# Software Requirements Specification (SRS)
## Project 43: Error Tracking System with Alert Prioritization

### 1. Project Description
A centralized logging and crash-reporting tool (similar to Sentry). Client applications send JSON error payloads to this system whenever they crash. The backend aggregates identical errors, calculates their impact (how many users are affected), and intelligently prioritizes alerts to the engineering team to prevent alert fatigue.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Stack trace viewers, issue queues).
- **Backend:** Java Spring Boot (High-throughput ingestion API, error grouping algorithms).
- **Scope:** Massive write-heavy databases, text parsing, real-time alerting, and deduplication.

### 3. Functionalities (Minimum 25)

#### High-Throughput Ingestion (Backend)
1. **The Ingestion API (`/api/log`):** An ultra-fast, unauthenticated (but API-Key protected) POST endpoint designed to accept crash payloads from external apps.
2. **Payload Parsing:** Extract the Error Message, Stack Trace, OS, Browser Version, IP, and custom tags from the incoming JSON.
3. **Asynchronous Queuing:** Immediately place incoming logs into a RabbitMQ or Kafka queue so the HTTP connection can be closed instantly, freeing up server resources.
4. **Deduplication Engine:** A Java algorithm that strips out dynamic variables (like Memory Addresses) from the stack trace, hashes the core logic, and groups thousands of identical crashes into a single "Issue".
5. **Rate Limiting / Spike Drop:** If a catastrophic bug causes 100,000 logs a second, the system must temporarily drop logs for that specific Issue ID to protect the database, merely incrementing a counter instead.

#### Alert Prioritization System
6. **Impact Calculation:** Assign a severity score based on the *velocity* of the error (e.g., 500 crashes in 5 minutes is Critical) and the *user impact* (e.g., affecting 100 unique IP addresses).
7. **Smart Alerting:** Only send a Slack/Email notification if a *new* Issue is created, or if an old Issue suddenly spikes 1000% above its baseline.
8. **Snooze Functionality:** Allow a developer to "Snooze" an alert for 24 hours, preventing any further notifications for that specific stack trace.

#### The Developer Dashboard (React)
9. **Issue Stream:** The main view displaying grouped Issues, sorted by "Most Frequent" or "Most Recent", showing a sparkline chart of their occurrence over the last 24 hours.
10. **Issue Details Page:** A deep-dive view into a specific bug.
11. **Stack Trace Formatter:** A highly styled code viewer that highlights the exact line of code where the error occurred, parsing the messy raw stack trace.
12. **Breadcrumbs Viewer:** If the client app sent them, display the last 10 UI actions the user took (e.g., "Clicked Login -> Typed Password -> Clicked Submit -> CRASH") to help reproduce the bug.
13. **Environment Tags:** A breakdown showing that 90% of these crashes happen on "iOS 16", helping developers pinpoint OS-specific bugs.
14. **Issue State Toggles:** Buttons to mark an Issue as `Unresolved`, `Resolved`, or `Ignored`.

#### Collaboration & Workflow
15. **Regression Detection:** If an Issue marked as `Resolved` receives a new log payload, automatically reopen it and tag it as a `Regression`, firing a high-priority alert.
16. **Assign to Developer:** Allow team leads to assign a specific Issue to a specific developer's queue.
17. **Jira/Linear Integration:** A button that automatically creates a bug ticket in external project management tools via API.
18. **Comment Thread:** A discussion area at the bottom of the Issue Details page.

#### Project & Access Management
19. **Multiple Projects:** Support multiple distinct projects (e.g., "iOS App", "Android App", "Backend API") within the same company account.
20. **Unique API Keys:** Generate a distinct DSN (Data Source Name) or API key for each project.
21. **Role-Based Security:** Spring Security separating global Admins from project-specific Developers.

#### Analytics & System Maintenance
22. **Crash-Free Users Metric:** Calculate the percentage of total daily active users who *did not* experience a crash.
23. **Release Tracking:** Allow developers to tag logs with a `version_id`. The dashboard can then show if `v2.0` has more bugs than `v1.9`.
24. **Data Retention Cron:** Automatically delete raw error payloads older than 14 days to save database storage, keeping only the aggregated metadata.
25. **Admin Server Metrics:** A view for DevOps to monitor the size of the RabbitMQ queue and the average processing time of the Deduplication Engine.
