# Software Requirements Specification (SRS)
## Project 48: Config Management System (Environment-Based)

### 1. Project Description
A centralized configuration server and dashboard that stores, manages, and distributes environment variables (API keys, database URLs, feature toggles) for dozens of distributed microservices. It eliminates the need for hardcoded `.env` files, allowing DevOps teams to update a configuration in the React dashboard and instantly push it to live applications without redeploying.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Key-value grids, environment tabs).
- **Backend:** Java Spring Boot (Spring Cloud Config integration, AES-256 encryption, Webhooks).
- **Scope:** Secure secret storage, dynamic configuration delivery, and version control.

### 3. Functionalities (Minimum 25)

#### Configuration Dashboard (Frontend)
1. **Project & Environment Navigation:** A sidebar to select the Microservice (e.g., `PaymentService`) and a top tab bar to select the Environment (Development, Staging, Production).
2. **Key-Value Grid:** A MaterialUI DataGrid for adding, editing, and deleting configuration properties (e.g., `DATABASE_URL = jdbc:postgresql://...`).
3. **Secret Toggles:** A checkbox when creating a key to mark it as a "Secret" (e.g., Stripe API Key), which masks the value in the UI with asterisks (`******`).
4. **Copy to Clipboard:** A quick button to copy the exact key name for pasting into code.
5. **JSON/YAML Import:** A drag-and-drop zone to upload an existing `.env`, `application.yml`, or `JSON` file to instantly populate the grid.
6. **Search & Filter:** A global search bar to quickly find which microservice is using a specific database URL.

#### Secure Backend Storage (Spring Boot)
7. **Spring Cloud Config Integration:** Ensure the backend adheres to the Spring Cloud Config API standards, allowing Java applications to seamlessly pull their configs on startup.
8. **AES-256 Secret Encryption:** The backend must encrypt any value marked as a "Secret" before saving it to PostgreSQL, utilizing a master decryption key stored strictly in memory/AWS KMS.
9. **Configuration Versioning:** Every time a user clicks "Save Changes," the backend creates a new snapshot version (e.g., `v1.2`) of that environment's configuration, preventing data loss.
10. **One-Click Rollback:** An API endpoint to restore a microservice's configuration to a previous version if a typo causes an outage.

#### Dynamic Delivery & Webhooks
11. **REST API Delivery:** High-speed endpoints (`/config/{application}/{profile}`) serving the configuration as plain JSON for non-Java microservices (Node.js, Python).
12. **Webhook Broadcaster:** When a config is updated, the backend fires a POST webhook to the target microservice, instructing it to refresh its variables in real-time (bypassing the need for a restart).
13. **Long Polling (Optional):** Support clients connecting via long-polling to instantly receive config updates if webhooks aren't feasible.

#### Validation & Auditing
14. **Syntax Validation:** Prevent users from saving invalid JSON or malformed URLs in the value field.
15. **Missing Key Detection:** A tool that compares the `Production` configuration against the `Development` configuration and highlights keys that exist in Dev but are missing in Prod.
16. **Detailed Audit Logs:** Track the exact user ID, timestamp, and diff (what the value *was* vs. what it *is now*) for every single change.
17. **Change Approvals (Merge Requests):** A workflow where junior devs can propose a config change, but a senior dev must review a visual diff and click "Approve" before it goes live.

#### Security & Access Control
18. **RBAC Environments:** Strict Spring Security roles. A developer may have `WRITE` access to Staging, but only `READ` (or NO access) to Production.
19. **IP Whitelisting:** Restrict the API endpoints that serve the configuration payloads so only internal server IP addresses can fetch them.
20. **Audit Secret Views:** Log exactly when and by whom a "Secret" value was unmasked in the UI.
21. **API Token Management:** Generate unique, revokable access tokens for each microservice so they can securely authenticate with the Config Server.

#### System Architecture & Export
22. **Database Caching:** Use Redis to cache the generated JSON payloads for each microservice to handle massive parallel requests during a total system reboot.
23. **Export to Docker/K8s:** A button to export the configuration as a Kubernetes `ConfigMap` or `Secret` YAML file.
24. **Global Variables:** Create a "Global" environment whose keys are automatically inherited by all microservices (e.g., `COMPANY_NAME`).
25. **Admin Monitoring Dashboard:** Monitor how many microservices have successfully pulled their latest configuration version vs. those running outdated configs.
