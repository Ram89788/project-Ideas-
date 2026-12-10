# Software Requirements Specification (SRS)
## Project 42: Git Analytics Dashboard (Commit Intelligence)

### 1. Project Description
An engineering management tool that connects directly to a company's Git repositories (GitHub/GitLab). It parses commit histories, pull requests, and code reviews to generate a dashboard highlighting team productivity, code churn, and potential bottlenecks. It focuses on objective metrics rather than just "lines of code written."

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Heatmaps, complex charts).
- **Backend:** Java Spring Boot (Git API integration, Webhooks, statistical analysis).
- **Scope:** Third-party API ingestion, complex data aggregation, and developer performance metrics.

### 3. Functionalities (Minimum 25)

#### Data Ingestion & Integration (Spring Boot)
1. **OAuth2 Integration:** Securely connect the application to the user's GitHub or GitLab account to fetch private repository data.
2. **Historical Clone/Fetch:** A backend service that performs a deep fetch of the entire commit history for a newly linked repository.
3. **Live Webhook Receiver:** Set up a secure endpoint to receive live webhooks from GitHub every time a developer pushes code or opens a Pull Request (PR).
4. **Data Normalization:** Map GitHub's specific JSON payload to a standardized internal `Commit` and `PullRequest` database schema.

#### Core Analytics & Metrics
5. **Code Churn Metric:** Calculate the percentage of code written that is rewritten or deleted within 3 weeks (high churn indicates poor planning or changing requirements).
6. **PR Cycle Time:** Track the exact time (in hours) between a PR being opened, first reviewed, and finally merged.
7. **Impact Score Algorithm:** A custom Java algorithm that weights a commit based on its complexity (e.g., editing 10 lines across 5 files is more impactful than appending 1000 lines to a single JSON file).
8. **Review Burden Distribution:** Analyze who is doing the most code reviews versus who is writing the most code to identify overworked senior developers.

#### The Analytics Dashboard (React)
9. **Global Project Health View:** A top-level dashboard showing active repos, total active contributors, and average merge times for the current week.
10. **Contribution Heatmap:** A GitHub-style punchcard (using Recharts) showing the days and hours the team is most active.
11. **Developer Profile Page:** A specific page for each engineer showing their historical impact, preferred languages, and PR approval rate.
12. **Leaderboards (Optional/Toggleable):** Rank developers by "Most PRs Reviewed" or "Fastest Bug Fixer."
13. **Trend Line Overlays:** Compare the team's current velocity (commits per week) against the 3-month historical average.

#### Bottleneck Identification
14. **Stale PR Alerts:** A specific UI widget highlighting Pull Requests that have been open for more than 5 days without a review.
15. **"Ping" Reminders:** A button allowing a manager to instantly send a Slack message or email reminding a developer to review a specific stale PR.
16. **Large PR Warning:** Flag PRs that exceed 500 lines of code changes, as statistically, large PRs introduce more bugs.

#### Customization & Reporting
17. **Date Range Pickers:** Filter the entire dashboard by "Last 7 Days", "Last Month", or "Custom Range".
18. **Exclude Directories:** UI to configure rules that ignore auto-generated files (e.g., `package-lock.json` or `/build` folders) so they don't skew the metrics.
19. **Export to PDF/CSV:** Generate an end-of-month engineering report for CTOs to present to stakeholders.
20. **Dark Mode Theme:** Standard requirement for developer-focused tooling.

#### System Features & Architecture
21. **Asynchronous Processing:** Use Spring `@Async` to process the massive initial historical Git fetch without timing out the user's HTTP request.
22. **Database Sharding/Indexing:** Optimize PostgreSQL to handle potentially millions of individual commit records quickly.
23. **Role-Based Access Control:** Ensure only users with the `MANAGER` role can view individual developer metrics; standard devs can only see team aggregates.
24. **Data Deletion:** A strict "Disconnect Repo" button that permanently wipes all fetched Git data for that repository from the local database.
25. **Admin Health Check:** Monitor the rate limits imposed by the GitHub API to ensure the backend doesn't get temporarily banned for fetching too much data.
