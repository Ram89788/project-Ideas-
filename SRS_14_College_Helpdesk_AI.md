# Software Requirements Specification (SRS)
## Project 14: College Helpdesk AI (Intent + Fallback System)

### 1. Project Description
A specialized AI support ticketing system for university students. When a student submits a query (e.g., "I can't register for classes" or "Where is the financial aid office?"), the AI attempts to classify the intent and resolve it instantly by querying the university's knowledge base. If it fails (fallback), it automatically routes the ticket to the correct human department (IT, Financial Aid, Registrar).

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Ticketing forms, Admin dashboards).
- **Backend:** Java Spring Boot (Intent classification logic, Email routing, Ticket CRUD).
- **Scope:** Automated resolution, department-based routing, SLA tracking, and knowledge base integration.

### 3. Functionalities (Minimum 25)

#### Student Portal (React + MaterialUI)
1. **Submit Ticket Form:** A clean interface to input a subject, detailed description, and attach screenshots.
2. **Instant Resolution Pop-up:** Before submitting, an AI modal suggests 3 relevant knowledge base articles based on the subject typed.
3. **Ticket Tracking Dashboard:** A MaterialUI DataGrid showing all the student's open and closed tickets with current status (e.g., "Awaiting IT Reply").
4. **Ticket Interaction Thread:** A view to read admin replies and add new comments to an ongoing ticket.
5. **Satisfaction Rating:** A quick 1-5 star rating prompt that appears when a ticket is marked "Resolved."

#### Backend AI & Routing Logic (Spring Boot)
6. **Intent Classification Engine:** A Java service that uses keyword mapping or lightweight ML models to determine the ticket's category (e.g., "WiFi" -> IT Department; "Tuition" -> Bursar's Office).
7. **Automated Tagging:** Automatically tag tickets with urgency levels based on keywords (e.g., "Server down" = High Priority).
8. **Smart Routing:** Auto-assign the ticket to the specific department queue based on the classified intent.
9. **Fallback Mechanism:** If the intent confidence is low (< 60%), route the ticket to a "General Triage" human queue rather than guessing incorrectly.
10. **Knowledge Base API:** Endpoints to search and retrieve articles to feed into the instant resolution pop-up.

#### Admin & Staff Dashboard
11. **Departmental Queues:** IT staff only see IT tickets; Financial Aid staff only see Financial Aid tickets.
12. **Canned Responses:** A dropdown of pre-written templates (e.g., "Password Reset Instructions") that staff can instantly insert into their reply.
13. **Ticket Reassignment:** Ability for staff to manually transfer a ticket to another department if the AI routed it incorrectly.
14. **Internal Notes:** Staff can leave hidden comments on a ticket that the student cannot see (e.g., "Waiting on vendor response").
15. **Merge Tickets:** Ability to combine duplicate tickets from the same student about the same issue.

#### Notifications & SLA Management
16. **Email Integration:** Send automated emails to students when their ticket status changes (using Spring Mail).
17. **Email-to-Ticket:** (Advanced) A service that reads a specific inbox (e.g., help@college.edu) and automatically converts incoming emails into tickets in the system.
18. **SLA Timers:** A visual timer on the admin dashboard showing how much time is left to reply before breaching the Service Level Agreement (e.g., 24 hours).
19. **Breach Alerts:** Send an urgent notification to department managers if a ticket sits unanswered for > 48 hours.

#### Analytics & System Configuration
20. **Resolution Rate Analytics:** Charts showing the percentage of tickets solved automatically by the AI versus requiring human intervention.
21. **Busiest Hours Chart:** Heatmaps showing what time of day receives the most tickets to help schedule staff shifts.
22. **Knowledge Base Gap Detection:** Highlight common search intents that yielded zero articles, indicating a new article needs to be written.
23. **Role-Based Authentication:** Spring Security ensuring students cannot access the admin API endpoints.
24. **File Attachment Storage:** Securely store and serve uploaded screenshots using a local directory or AWS S3 integration.
25. **Export to CSV:** Allow managers to export ticket data for end-of-semester reporting.
