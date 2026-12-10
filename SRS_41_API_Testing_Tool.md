# Software Requirements Specification (SRS)
## Project 41: API Testing Tool (Postman-Lite + Teams)

### 1. Project Description
A collaborative, web-based API testing client designed for developer teams. It allows users to craft HTTP requests, view responses, and save them into shared collections. Unlike desktop applications, this tool is entirely browser-based, enabling real-time collaboration where Team Member A can instantly see the API request Team Member B just created.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (JSON editors, request builders).
- **Backend:** Java Spring Boot (Proxy server, WebSockets, REST APIs).
- **Scope:** Dynamic HTTP client logic, CORS-bypassing proxies, and team workspace management.

### 3. Functionalities (Minimum 25)

#### Request Builder (Frontend)
1. **Method & URL Input:** A massive input bar allowing users to select the HTTP Method (GET, POST, PUT, DELETE, PATCH) and type the target URL.
2. **Query Parameters Grid:** A MaterialUI DataGrid to easily add Key-Value pairs that automatically append to the URL string.
3. **Headers Manager:** A grid to add standard HTTP headers (e.g., `Authorization`, `Content-Type`) with auto-complete suggestions.
4. **Request Body Editor:** An integrated Monaco Editor allowing users to write raw JSON payloads with syntax highlighting and automatic formatting.
5. **Form-Data Uploader:** Support for `multipart/form-data`, including a UI button to attach a local file to the API request.
6. **Environment Variables:** Support for variables like `{{base_url}}` that change dynamically based on the selected environment (Dev, Staging, Prod).

#### Response Handling
7. **Response Viewer:** Split-pane showing the returned Status Code (e.g., 200 OK), Time (ms), and Size (KB) prominently at the top.
8. **Pretty JSON Output:** Render the response body in a Monaco Editor window, beautifully formatted and color-coded.
9. **Raw/Preview Toggles:** Allow users to switch between the raw JSON response and an HTML preview (if the endpoint returned a webpage).
10. **Response Headers View:** Display all headers returned by the target server.

#### Backend Proxy & Execution (Spring Boot)
11. **CORS Proxy Server:** Browsers block requests to different domains. The Spring Boot backend must act as a proxy, receiving the request from React, executing the actual HTTP call to the target using `RestTemplate` or `WebClient`, and returning the result.
12. **Asynchronous Execution:** Ensure long-running API calls do not block the main Spring thread pool.
13. **History Logging:** The backend automatically logs every single executed request into the database so a user can pull up a request they made yesterday.

#### Collaboration & Workspaces
14. **Team Workspaces:** Users can create a "Workspace" and invite other registered developers via email.
15. **Shared Collections:** Save a crafted API request into a nested folder structure (Collection -> Folder -> Request) that is instantly visible to the whole team.
16. **Real-time Syncing:** Use WebSockets so if User A saves a new request to a shared collection, it instantly appears in User B's sidebar without refreshing.
17. **Role-Based Access Control:** Define roles (Admin, Editor, Viewer) within a workspace to prevent juniors from deleting master collections.

#### Advanced Features
18. **Generate Code Snippets:** A button that takes the current API request and generates the equivalent `cURL`, `fetch`, or `Axios` code block for the user to paste into their app.
19. **Authorization Helpers:** Built-in UI to generate Basic Auth or Bearer Tokens automatically injecting them into the Headers grid.
20. **GraphQL Support:** A specific toggle to switch the body editor into GraphQL mode, supporting Queries and Variables separately.

#### System Features & Security
21. **JWT Authentication:** Secure login for the platform itself.
22. **Secret Masking:** Ensure that values marked as "Secret" (like API keys) in the Environment variables are starred out (`****`) in the UI.
23. **Data Encryption at Rest:** The backend must encrypt saved API keys and Bearer tokens in the PostgreSQL database using AES-256.
24. **Export/Import Collections:** Standardized JSON import/export matching the OpenAPI or Postman Collection v2 format.
25. **Proxy Rate Limiting:** Prevent users from using the backend proxy to launch DDoS attacks against third-party servers.
