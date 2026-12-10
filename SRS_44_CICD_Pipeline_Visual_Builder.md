# Software Requirements Specification (SRS)
## Project 44: CI/CD Pipeline Visual Builder (Drag & Drop)

### 1. Project Description
A DevOps tool that simplifies the creation of Continuous Integration and Continuous Deployment (CI/CD) pipelines. Instead of writing complex, syntax-heavy YAML files (like GitHub Actions or Jenkins files), developers use a drag-and-drop React interface to visually connect build steps, tests, and deployment nodes. The backend translates this visual graph into standard YAML and executes or exports it.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, React-Flow (Node-based drag-and-drop UI).
- **Backend:** Java Spring Boot (Graph parsing, YAML generation, external API triggers).
- **Scope:** Interactive graph UI, schema translation, syntax generation, and webhook management.

### 3. Functionalities (Minimum 25)

#### Visual Pipeline Editor (Frontend / React-Flow)
1. **The Canvas:** An infinite, zoomable grid canvas powered by React-Flow.
2. **Node Palette:** A drag-and-drop sidebar containing pre-configured pipeline steps (e.g., "Checkout Code", "Run NPM Install", "Run JUnit Tests", "Build Docker Image", "Deploy to AWS").
3. **Connecting Nodes:** Users click and drag lines (edges) between nodes to define the execution order (e.g., tests must run *before* deployment).
4. **Parallel Execution Branching:** Allow one node to split into two paths (e.g., running Frontend Tests and Backend Tests simultaneously).
5. **Node Configuration Drawer:** Clicking a node opens a MaterialUI Drawer to configure its specific variables (e.g., selecting `Node.js v18` for the NPM step).

#### YAML Generation & Parsing (Backend)
6. **JSON to YAML Compiler:** A Spring Boot service that receives the JSON representation of the visual graph and compiles it into a perfectly formatted `github-actions.yml` or `gitlab-ci.yml` file.
7. **Reverse Parser (Advanced):** Ability to upload an existing `.yml` file and have the backend parse it into JSON, drawing the visual graph on the frontend.
8. **Syntax Validation:** The backend validates the graph before compiling to ensure no circular dependencies exist (e.g., Step A waits for Step B, but Step B waits for Step A).
9. **Environment Variable Injection:** Securely manage and inject secrets (like AWS Keys) into the generated YAML without hardcoding them.

#### Pipeline Execution & Monitoring
10. **Direct GitHub Push:** Authenticate via OAuth to push the generated YAML file directly to the `.github/workflows/` directory of a linked repository.
11. **Webhook Listener:** An endpoint that listens for GitHub webhooks to track when the generated pipeline is actually running.
12. **Live Execution Tracker:** A read-only view of the visual canvas where nodes turn Yellow (In Progress), Green (Success), or Red (Failed) in real-time based on the webhook data.
13. **Log Viewer Modal:** Clicking a "Red" failed node pulls the raw terminal logs from GitHub/GitLab and displays them in a dark-mode Monaco editor for debugging.

#### Customization & Templates
14. **Custom Script Nodes:** A generic node type where a user can write a raw Bash or PowerShell script to execute if a pre-built node doesn't exist.
15. **Pipeline Templates:** Save an entire graph as a template (e.g., "Standard Spring Boot Deployment") that other users in the workspace can duplicate.
16. **Conditional Nodes:** Add logic gates to the graph (e.g., "Only run the Deployment node IF the branch name is `main`").
17. **Manual Approval Gate:** Insert a node that pauses the entire pipeline until a human clicks an "Approve" button in the dashboard.

#### Security & Architecture
18. **Workspace Management:** Spring Security setup allowing teams to share access to specific pipeline graphs.
19. **Secret Vault:** Store pipeline secrets in an encrypted database table using AES-256; the frontend never receives the raw secret string after it's saved.
20. **Audit History:** Track every change made to the visual pipeline, allowing users to restore a previous working version.
21. **Export Graph:** Allow users to download the raw JSON structure of the graph as a backup.
22. **Dark/Light Mode:** Full Tailwind support for developer-preferred themes.

#### Admin & System Health
23. **Node Definition Management:** An admin UI to create new types of draggable nodes, defining their underlying YAML snippets in the database.
24. **API Rate Limiting:** Ensure the backend doesn't exceed GitHub API limits when pulling logs.
25. **System Dashboard:** Monitor how many pipelines were generated today and the most commonly used nodes platform-wide.
