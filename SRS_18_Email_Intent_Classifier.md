# Software Requirements Specification (SRS)
## Project 18: Email Intent Classifier + Auto-Reply Generator

### 1. Project Description
A productivity tool for customer support teams and busy executives. The system connects to an email inbox, reads incoming messages, classifies their core intent (e.g., "Refund Request", "Meeting Scheduling", "Technical Issue"), and automatically drafts a contextual, polite reply. Human agents can review, edit, and send the draft with one click.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Email client interface, draft review modal).
- **Backend:** Java Spring Boot (IMAP/SMTP integration, NLP intent classification, templating).
- **Scope:** Email protocol integration, intent parsing, dynamic text generation, and approval workflows.

### 3. Functionalities (Minimum 25)

#### Email Ingestion & Processing (Spring Boot)
1. **IMAP Integration:** A scheduled Spring service that connects to an inbox (via IMAP) and fetches unread emails every 2 minutes.
2. **Text Cleaning:** Strip out HTML tags, massive email signatures, and previous reply chains to isolate the core message of the new email.
3. **Intent Classification Engine:** Use keyword heuristics or an NLP model to classify the email into predefined categories (e.g., Refund, Support, Sales, Spam).
4. **Entity Extraction:** Parse the email body to extract crucial data like Order Numbers, Dates, or Phone numbers using Regex/NLP.
5. **Priority Scoring:** Flag emails as "Urgent" if they contain words like "Angry", "Cancel", or "Lawsuit".

#### Auto-Reply Generation
6. **Template Engine:** Use Thymeleaf or FreeMarker within Spring Boot to maintain base templates for different intents.
7. **Dynamic Insertion:** Automatically inject the extracted entities (e.g., the Order Number) and the sender's name into the draft template.
8. **Confidence Thresholds:** If the intent classification confidence is > 95%, auto-send the reply. If < 95%, save it as a "Draft Pending Review".
9. **Out-of-Office Integration:** Automatically append custom out-of-office dates if the system detects the assigned agent is on leave.

#### Frontend Review Dashboard (React + MaterialUI)
10. **Triage Inbox View:** A MaterialUI DataGrid showing incoming emails grouped by Intent, sorted by Priority.
11. **Split-Screen Reviewer:** A UI showing the original customer email on the left and the AI-generated draft on the right.
12. **Draft Editor:** A rich-text editor allowing the human agent to modify the AI's draft before sending.
13. **One-Click Send:** A button that triggers the backend to send the email via SMTP and archive the thread.
14. **"Regenerate Draft" Button:** If the draft is poor, the agent can select a different intent from a dropdown and click regenerate.
15. **Status Badges:** Visual tags indicating if an email was "Auto-Replied", "Human Replied", or "Pending".

#### Configuration & Customization
16. **Intent Manager:** A React admin page to create new Intent categories (e.g., adding a "Holiday Promotion" intent).
17. **Template Builder:** A UI to write and edit the base response templates, inserting placeholders like `{{customer_name}}`.
18. **Whitelist/Blacklist:** Automatically route emails from specific VIP domains to a human, bypassing the auto-replier completely.
19. **Signature Manager:** Allow individual agents to set their personal signatures to be appended to the AI drafts.

#### Analytics & Security
20. **Time-Saved Metrics:** A dashboard showing how many hours were saved this week (calculating 3 minutes saved per auto-draft).
21. **Intent Heatmap:** A visual chart showing which types of emails are most common on different days of the week.
22. **OAuth2 Email Login:** Securely connect to Gmail or Outlook using OAuth2 rather than storing raw email passwords in the database.
23. **Data Encryption:** Encrypt the bodies of downloaded emails while they sit in the local database awaiting review.
24. **Audit Log:** Track exactly which human agent approved and sent a specific drafted email.
25. **Auto-Purge:** Automatically delete resolved emails from the local application database after 30 days to maintain compliance with data policies.
