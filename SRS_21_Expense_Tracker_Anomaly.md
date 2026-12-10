# Software Requirements Specification (SRS)
## Project 21: Smart Expense Tracker with Anomaly Detection

### 1. Project Description
A personal finance application that helps users track their daily spending. Beyond basic logging, it features a backend anomaly detection engine that flags unusual spending behavior (e.g., a sudden $500 charge at a grocery store or a duplicate transaction) to protect users from fraud or budgeting errors.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Transaction grids, anomaly alerts).
- **Backend:** Java Spring Boot (Statistical anomaly algorithms, REST APIs).
- **Scope:** High-volume transaction logging, pattern recognition, and real-time alerts.

### 3. Functionalities (Minimum 25)

#### Frontend (React + MaterialUI)
1. **Transaction Dashboard:** A MaterialUI DataGrid displaying all recent transactions with sortable columns (Date, Amount, Merchant, Category).
2. **Quick Add Modal:** A fast, mobile-optimized form to manually input a new expense on the go.
3. **Anomaly Alert Banner:** A prominent red banner that appears if the backend flags a recent transaction as suspicious, requiring user review.
4. **Interactive Spending Charts:** Pie charts (using Recharts) to visualize the percentage of income spent on different categories.
5. **Trend Line Graph:** A line graph comparing current month spending to the 6-month average.
6. **Receipt Upload:** Allow users to snap a photo of a receipt and attach it to a specific transaction.
7. **CSV Import UI:** A drag-and-drop zone to upload bank statements, with a progress bar for the parsing process.
8. **Dark Mode Toggle:** Global theme switching for nighttime budgeting.

#### Backend Anomaly Engine (Spring Boot)
9. **Statistical Outlier Detection:** A Java service that calculates the mean and standard deviation for a user's spending within a specific category. Transactions exceeding 3 standard deviations trigger an anomaly flag.
10. **Duplicate Transaction Rule:** Logic that flags two identical amounts charged to the same merchant within a 24-hour window.
11. **Location-Based Anomalies (Optional):** If the user's IP address indicates they are in New York, but a manual transaction is logged in London, flag it.
12. **Categorization Engine:** Rule-based tagging (e.g., "Uber" -> "Transport") when importing raw bank CSVs.
13. **Anomaly Status Management:** Endpoints for the user to mark a flagged anomaly as "Legitimate" or "Fraudulent".
14. **Algorithm Retraining:** If a user marks an anomaly as "Legitimate," the statistical engine updates its baseline to prevent future false positives.

#### Financial Management Features
15. **Budget Thresholds:** Users can set maximum spending limits per category (e.g., $400 for groceries).
16. **Budget Nudges:** An API that calculates if the user is on track to break their budget by the end of the month based on their current spending velocity.
17. **Multi-Currency Support:** Log transactions in EUR or GBP and convert them to a base currency (USD) using a daily exchange rate API.
18. **Recurring Expenses:** Automatically generate entries for known monthly bills (Rent, Netflix) on a specific date.

#### Notifications & Reports
19. **Real-time Push Notifications:** Alert the user immediately if a newly imported transaction is flagged as an anomaly.
20. **Weekly Summary Email:** A scheduled Spring Mail task sending a breakdown of the week's spending versus budget.
21. **Export to Excel:** Provide an endpoint to download a clean, formatted Excel sheet of all verified transactions for tax purposes.

#### Security & System Architecture
22. **AES-256 Encryption:** Ensure all transaction amounts and merchant names are encrypted at rest in the database.
23. **Spring Security (JWT):** Protect user data with stateless, token-based authentication.
24. **Pagination Optimization:** Use Spring Data `Pageable` to efficiently serve hundreds of thousands of transactions to the frontend without memory crashes.
25. **Admin Dashboard:** A secured view for developers to monitor the false-positive rate of the anomaly detection engine across the platform.
