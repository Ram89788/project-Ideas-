# Software Requirements Specification (SRS)
## Project 11: Resume ATS Scoring + Improvement Suggestions

### 1. Project Description
An advanced career-prep application that simulates how enterprise Applicant Tracking Systems (ATS) parse and score resumes. Users upload their PDF resumes and a target job description. The system extracts the text, calculates a match score based on keyword frequency, and provides actionable suggestions (e.g., "Add these 5 missing skills" or "Fix this formatting error") to improve the resume's visibility to recruiters.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (File uploaders, progress gauges, detailed reports).
- **Backend:** Java Spring Boot (PDF Parsing, NLP scoring algorithms, REST APIs).
- **Scope:** File parsing, text extraction, algorithm-based scoring, and dynamic reporting.

### 3. Functionalities (Minimum 25)

#### Frontend (React + MaterialUI)
1. **Dual Upload Interface:** A clean split-screen UI utilizing MaterialUI drag-and-drop zones to upload the Resume (PDF) and paste the Target Job Description.
2. **Real-Time Parsing Indicator:** A loading spinner/progress bar that updates as the backend extracts text and runs the scoring algorithm.
3. **The "ATS Score" Gauge:** A massive, animated semi-circle gauge (using Recharts or similar) displaying the overall match percentage (0-100%).
4. **Keyword Match Table:** A MaterialUI DataGrid listing the exact skills extracted from the job description and a check/cross showing if they were found in the resume.
5. **Formatting Warnings Panel:** Alerts highlighting common ATS failures (e.g., "Tables detected—ATS systems cannot read tables").
6. **Actionable Suggestions List:** A to-do list format suggesting improvements (e.g., "Change 'Managed' to 'Spearheaded'").
7. **Score History Graph:** A line chart showing the user's ATS score improving over multiple resume iterations.
8. **Responsive Results Page:** Ensure the detailed breakdown is easily readable on mobile devices.

#### Backend (Spring Boot Core Features)
9. **PDF Parsing Service:** Integration with Apache PDFBox to strip raw text and detect formatting elements (like columns or tables) from uploaded PDFs.
10. **NLP Keyword Extractor:** A Java service that uses OpenNLP or Stanford CoreNLP to identify Nouns and Technical Skills from the raw job description text.
11. **TF-IDF Scoring Algorithm:** An algorithm calculating Term Frequency-Inverse Document Frequency to weigh the importance of certain keywords.
12. **Fuzzy Matching Logic:** Ensure the scorer recognizes variations (e.g., matching "ReactJS" in the job description to "React.js" in the resume).
13. **CRUD API for Scan History:** Endpoints to save a user's previous scans, scores, and uploaded files (temporarily).
14. **Authentication:** Spring Security with JWT for users to log in and save their historical ATS scores.

#### Data Insights & Reporting
15. **Impact vs. Effort Matrix:** Categorize suggestions into "High Impact, Low Effort" (e.g., fixing a typo) vs. "High Impact, High Effort" (e.g., learning a new skill).
16. **Industry Benchmarks:** Compare the user's score against the average score of other users applying for similar roles.
17. **Downloadable PDF Report:** Generate a branded PDF report summarizing the ATS findings for the user to keep or share with a career counselor.
18. **Length Analyzer:** Warn users if their resume is too short (< 300 words) or too long (> 1000 words).

#### System Configuration & Limits
19. **File Size/Type Validation:** Backend filters rejecting anything over 5MB or non-PDF/DOCX formats to protect server memory.
20. **Rate Limiting:** Restrict free users to 5 ATS scans per day using a token bucket algorithm to prevent server abuse.
21. **Scheduled Cleanup Task:** Spring `@Scheduled` job that permanently deletes uploaded PDFs from the server every 24 hours to ensure strict data privacy.
22. **Admin Dashboard:** A secured React route for admins to view total scans performed today and system error logs.

#### Advanced Capabilities
23. **Job Description Library:** Provide a dropdown of pre-loaded job descriptions for common roles (e.g., "Junior React Developer") if the user doesn't have a specific job in mind.
24. **Tone Analyzer:** Detect if the resume uses passive voice excessively and suggest active voice alternatives.
25. **Email Summary:** Send the final ATS score and top 3 suggestions via email (Spring Mail) once the scan finishes.
