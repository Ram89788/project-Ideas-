# Software Requirements Specification (SRS)
## Project 12: Code Similarity Detector with Visual Diff

### 1. Project Description
An essential tool for teaching assistants and engineering managers. This application analyzes batches of source code files (e.g., student assignments) to detect potential plagiarism. It goes beyond simple text matching by analyzing the abstract syntax tree (AST) and logic structure, highlighting exact matches via a side-by-side visual diff viewer.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Data grids, side-by-side Monaco editor diffs).
- **Backend:** Java Spring Boot (AST parsing, similarity algorithms, batch file handling).
- **Scope:** Heavy backend string/logic comparison, file parsing, and detailed visual reporting.

### 3. Functionalities (Minimum 25)

#### Frontend (React + MaterialUI)
1. **Bulk Upload Interface:** A drag-and-drop zone allowing users to upload a `.zip` file containing dozens of code assignments.
2. **Processing Dashboard:** A real-time progress bar (using Server-Sent Events or WebSockets) updating the UI as the backend compares files.
3. **Similarity Results Grid:** A MaterialUI DataGrid sorting all file pairs by their "Similarity Percentage" (Highest to Lowest).
4. **Side-by-Side Diff Viewer:** Integrate the `Monaco Editor` (the core of VS Code) in "Diff Mode" to display the two suspicious files side-by-side.
5. **Syntax Highlighting:** Ensure the diff viewer applies correct syntax coloring based on the detected language (Java, Python, JS).
6. **Highlight Matching Logic:** Visually highlight the exact blocks of code that triggered the similarity alert.
7. **Threshold Slider:** A UI slider allowing admins to filter out pairs below a certain threshold (e.g., hide anything < 40% similar).
8. **Dark Mode IDE Theme:** Ensure the code viewer supports dark mode to reduce eye strain during long grading sessions.

#### Backend (Spring Boot Core Features)
9. **Zip File Extraction Service:** Java utility to securely unzip uploads in memory or a secure temp directory, iterating through the nested files.
10. **Language Detection:** Automatically detect if a file is Java, C++, or Python based on extension and content.
11. **AST Parsing (Advanced):** Instead of checking raw text, use libraries (like JavaParser) to convert code into an Abstract Syntax Tree, stripping out comments and variable names.
12. **Tokenization & Hashing:** Convert the AST into tokens and use algorithms like Winnowing or Rabin-Karp to efficiently compare hashes.
13. **Similarity Scoring Algorithm:** Calculate a percentage score (0-100%) indicating how much of File A's logic exists in File B.
14. **Async Processing:** Use Spring `@Async` to run the heavy N*N comparison matrix in a background thread pool so the API doesn't timeout.

#### Configuration & Reporting
15. **Boilerplate Exclusion:** Allow the professor to upload a "template" or "starter code" file. The backend will ignore any code matching this template during the similarity check.
16. **Moss-like Reporting:** Generate an HTML or PDF report summarizing the worst offenders for official academic integrity boards.
17. **Save Analysis History:** JPA entities to save the results of a scan so a professor can close the browser and view the results later.
18. **Flagging System:** Allow the user to manually click a "Flag as Plagiarized" or "Mark as Safe" button on specific pairs.

#### Security & System Protections
19. **Malware/Zip-Bomb Protection:** Backend logic to abort extraction if the unzipped size exceeds a reasonable limit (preventing zip-bomb DDoS attacks).
20. **Authentication & Roles:** Spring Security ensuring only registered professors or TAs can upload files and view results.
21. **Auto-Cleanup Cron Job:** A Spring scheduled task that aggressively deletes all uploaded `.zip` files and raw source code from the server exactly 2 hours after the scan completes.
22. **Rate Limiting:** Restrict the number of concurrent massive zip uploads per user.

#### Edge Cases & Analytics
23. **Variable Renaming Detection:** Prove that the system successfully flags files where a student simply did a "Find and Replace" on variable names.
24. **Function Reordering Detection:** Prove the system catches plagiarism even if the student moved `function A()` below `function B()`.
25. **Admin Monitoring Dashboard:** Track total lines of code scanned per day, peak usage times, and server CPU/Memory metrics during heavy comparisons.
