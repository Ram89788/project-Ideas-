# Software Requirements Specification (SRS)
## Project 15: Bug Severity Classifier (Rule + ML Hybrid)

### 1. Project Description
A developer productivity tool that acts as a triage assistant for software repositories. When a user submits a bug report, the system uses a hybrid approach (regex rules for stack traces + ML for natural language descriptions) to automatically classify the bug's severity (Low, Medium, High, Critical) and assign it to the appropriate developer, reducing manual triage time.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Bug submission forms, Kanban triage boards).
- **Backend:** Java Spring Boot (Regex parsers, routing logic, REST APIs).
- **Scope:** Text parsing, rule-based logic engines, automated tagging, and developer dashboards.

### 3. Functionalities (Minimum 25)

#### Bug Submission & Triage (Frontend)
1. **Detailed Bug Form:** Inputs for Title, Description, Expected Behavior, Actual Behavior, and Steps to Reproduce.
2. **Stack Trace Paster:** A specific monospaced text area designed for pasting raw error logs or stack traces.
3. **Environment Selectors:** Dropdowns to select OS, Browser, and App Version where the bug occurred.
4. **Triage Board (Kanban):** A board for project managers showing incoming bugs sorted into columns by AI-determined severity.
5. **Severity Override:** A dropdown allowing a human manager to manually override the AI's severity classification.

#### Classification Engine (Spring Boot Backend)
6. **Rule-Based Parsing:** Java regex engine that scans the stack trace for critical keywords (e.g., `NullPointerException`, `OutOfMemoryError`, `SyntaxError`).
7. **Keyword Weighting:** Assign point values to certain phrases in the description (e.g., "Data loss" = +50 points, "typo" = +5 points).
8. **Hybrid Scoring Algorithm:** Combine the regex score with basic NLP sentiment/keyword analysis to output a final severity tier (Critical/High/Medium/Low).
9. **Security Vulnerability Detection:** Specific rules that instantly flag a bug as "Critical" and tag it as "Security" if terms like "SQL Injection" or "XSS" are detected.
10. **Duplicate Detection API:** Before saving a new bug, search the database for similar descriptions and warn the user if it might be a duplicate.

#### Workflow & Assignment
11. **Auto-Assignment Logic:** Route bugs to specific teams based on content (e.g., If the stack trace contains `java.sql`, auto-assign to the Database Team).
12. **Status Tracking:** Standard bug lifecycle states: Open, In Progress, In Review, Resolved, Closed.
13. **Developer Work Queue:** A personalized dashboard for developers showing only bugs assigned to them, ordered by severity.
14. **Comments & Discussion:** A threaded discussion section under each bug for developers to collaborate.

#### Integrations & External Hooks
15. **GitHub/GitLab Integration:** Webhooks that automatically close the bug in this system when a PR mentioning the bug ID is merged in GitHub.
16. **Slack Alerts:** Send an immediate alert to a specific Slack channel if a bug is classified as "Critical" (e.g., production down).
17. **Jira Export:** A button to package the bug details and push it to an enterprise Jira board via API.

#### Analytics & Search
18. **Global Search:** Full-text search across all bug titles, descriptions, and stack traces.
19. **Filtering Options:** Filter bugs by assignee, status, severity, or application version.
20. **Resolution Time Analytics:** Charts showing the average time taken to close Critical bugs versus Low bugs.
21. **Frequent Error Dashboard:** A bar chart showing the most common exceptions (e.g., NullPointers) thrown this month.

#### Security & System Features
22. **Authentication & Roles:** Spring Security ensuring standard users can submit bugs, but only Devs/Admins can change statuses or reassign them.
23. **Attachment Storage:** Secure endpoints to upload and view screenshots of the bug in action.
24. **Audit Trail:** Track exactly when the bug changed states and who changed the severity.
25. **API Keys:** Provide developer endpoints allowing crash-reporting tools (like Sentry) to automatically submit bugs directly into the system.
