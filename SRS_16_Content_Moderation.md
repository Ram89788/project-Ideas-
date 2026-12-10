# Software Requirements Specification (SRS)
## Project 16: Content Moderation (Text + Keyword + Scoring)

### 1. Project Description
A standalone Microservice and Admin Dashboard designed to protect community platforms (forums, comment sections) from toxic content. It uses a multi-layered approach: a fast regex/keyword blocker, followed by an ML-based sentiment/toxicity scorer. Admins can view flagged content in a React dashboard to approve, reject, or ban users based on severity.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Moderation queue, analytics grids).
- **Backend:** Java Spring Boot (Regex engine, API gateway, external NLP integration).
- **Scope:** Real-time text analysis, multi-stage filtering, and high-throughput API endpoints.

### 3. Functionalities (Minimum 25)

#### Core Moderation API (Spring Boot)
1. **REST API Endpoint (`/moderate`):** A high-performance endpoint accepting JSON payloads (text, userId, timestamp) from external client applications.
2. **Layer 1: Exact Match Filter:** Instantly reject payloads containing words on a highly restricted "Blacklist" stored in Redis for ultra-fast access.
3. **Layer 2: Levenshtein Distance Check:** Detect attempts to bypass filters using substitutions (e.g., catching "b@dword" by measuring string distance against the blacklist).
4. **Layer 3: Toxicity Scoring:** Send text that passes Layers 1 & 2 to an external NLP API (like Perspective API) to get a toxicity score (0.0 to 1.0).
5. **Auto-Action Rules Engine:** Business logic that automatically Approves (score < 0.3), Flags for Review (score 0.3 - 0.7), or Auto-Deletes (score > 0.7) based on the toxicity score.

#### Admin Dashboard (React + MaterialUI)
6. **Live Moderation Queue:** A MaterialUI DataGrid showing all text payloads currently "Flagged for Review."
7. **Action Buttons:** Large UI buttons (Approve, Reject, Ban User) next to each flagged item.
8. **Context Viewer:** When reviewing a flagged comment, display the 3 previous comments in that thread to give the moderator context.
9. **Keyword Highlighter:** The UI automatically highlights the specific words or phrases in red that triggered the flag.
10. **Bulk Actions:** Checkboxes allowing moderators to approve or reject 50 items simultaneously.

#### Blacklist & Rule Management
11. **Dynamic Dictionary Manager:** An interface to manually add, edit, or remove words from the Regex Blacklist without restarting the server.
12. **Severity Tagging:** Categorize blocked words into tiers (e.g., Spam, Hate Speech, Profanity) to track specific types of abuse.
13. **Whitelist Management:** A list of "safe" words that frequently trigger false positives in the ML model, telling the engine to ignore them.
14. **Threshold Sliders:** MaterialUI sliders allowing Admins to adjust the ML scoring thresholds (e.g., lowering the Auto-Delete threshold during a spam attack).

#### User Strike System
15. **User Trust Score:** The backend maintains a trust score for every user ID passed to the API.
16. **Strike Logic:** Automatically applying a "strike" to a user if their post is Auto-Deleted. 3 strikes result in an automated 24-hour API block for that user ID.
17. **User Audit Page:** Search for a specific `userId` to see their entire post history and strike count.

#### Analytics & Performance
18. **Dashboard Statistics:** Display total requests processed, average processing time (ms), and percentage of posts rejected today.
19. **False Positive Tracking:** A chart showing how often human moderators override the AI's "Flagged" decision.
20. **Export Incident Reports:** Generate a CSV report of all hate-speech violations for a given month.

#### Security & Architecture
21. **API Key Authentication:** Spring Security configured to require an API key in the header to access the `/moderate` endpoint.
22. **Asynchronous Logging:** Use Kafka or Spring `@Async` to log moderation decisions to the database without slowing down the initial API response.
23. **Rate Limiting (Bucket4j):** Prevent a single client from overwhelming the moderation engine with thousands of requests per second.
24. **Data Retention Policy:** A cron job that purges raw text logs after 90 days to comply with GDPR data minimization rules.
25. **System Health Check:** A `/health` endpoint returning the status of the ML API connection and database latency.
