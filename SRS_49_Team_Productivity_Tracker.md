# Software Requirements Specification (SRS)
## Project 49: Team Productivity Tracker (Jira-Lite + Insights)

### 1. Project Description
A streamlined, highly visual project management tool designed for agile software teams. It provides a drag-and-drop Kanban board for issue tracking, but distinguishes itself by featuring a backend "Insights Engine." This engine analyzes task completion times, bottlenecks, and team workloads to predict sprint success and prevent developer burnout.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, `react-beautiful-dnd` (Kanban boards, rich text editors).
- **Backend:** Java Spring Boot (JPA relationships, analytics aggregation, WebSocket real-time updates).
- **Scope:** Interactive UI, complex relational data (Projects -> Epics -> Tasks -> Subtasks), and productivity analytics.

### 3. Functionalities (Minimum 25)

#### Task & Agile Management (Frontend)
1. **Interactive Kanban Board:** Drag-and-drop interface for moving tasks across customizable columns (To Do, In Progress, Code Review, Done).
2. **Issue Creation Modal:** A rich-text form (supporting Markdown) to define the issue title, description, assignee, priority (Low to Blocker), and story points.
3. **Subtasks & Dependencies:** Ability to break a parent task into smaller subtasks or mark a task as "Blocked By" another task.
4. **Custom Tags & Labels:** MaterialUI colored chips to categorize tasks (e.g., "Frontend", "Bug", "Technical Debt").
5. **Sprint Planning View:** A specialized backlog view to drag tasks from the global backlog into an active "Sprint" box.
6. **Global Search:** A fast, fuzzy-search bar at the top of the app to find any task by ID (e.g., `PROJ-102`) or keyword.

#### Real-Time Collaboration
7. **WebSocket Board Syncing:** If Developer A moves a card to "Done", it instantly moves on Developer B's screen without refreshing.
8. **Comment Threads:** A discussion section inside every task where team members can tag each other using `@username`.
9. **Activity Stream:** A detailed history log inside the task (e.g., "Sarah changed Priority to High at 2:00 PM").
10. **Rich Attachments:** Drag-and-drop zone to attach screenshots, PDFs, or log files directly to a task.

#### Productivity Insights Engine (Spring Boot)
11. **Sprint Burndown Chart:** Automatically calculate and generate a line chart tracking the remaining story points over the 14-day sprint.
12. **Velocity Tracking:** Calculate the team's average completed story points over the last 3 sprints to help predict future capacity.
13. **Bottleneck Detection:** An algorithm that flags columns where tasks sit the longest (e.g., highlighting that tasks spend 80% of their lifecycle stuck in "Code Review").
14. **Burnout Predictor:** Analyze individual workloads; flag a developer if they are assigned 3x more story points than their historical average capacity.
15. **Time-in-Status Tracking:** The backend logs the exact timestamp every time a task changes columns to power the analytics engine.

#### Notifications & Integrations
16. **In-App Notifications:** A bell icon dropdown showing alerts when a user is mentioned or a task assigned to them is updated.
17. **Email Summaries:** Send a "Daily Standup Summary" email at 8:00 AM outlining what the team completed yesterday and what is pending today.
18. **GitHub/GitLab Hook:** Accept webhooks from Git; if a developer includes `Fixes PROJ-102` in a commit message, automatically move the task to "Done" on the board.

#### Organization & System Features
19. **Project & Epic Hierarchy:** Organize tasks into high-level Epics (e.g., "User Authentication Revamp") which span across multiple sprints.
20. **Role-Based Access Control:** Spring Security separating Workspace Admins (can create projects) from standard Members.
21. **Dark/Light Mode:** A global state toggle for user preference.
22. **Pagination & Lazy Loading:** Ensure the backlog view doesn't crash the browser if a project has 10,000 completed tasks.
23. **Export to CSV:** Provide a button to export sprint data for external analysis.
24. **Data Soft Deletion:** Use `@SQLDelete` to ensure accidentally deleted tasks go to a "Recycle Bin" rather than being permanently destroyed.
25. **Admin Dashboard:** Monitor total active users, database size, and the API response times of the Kanban board updates.
