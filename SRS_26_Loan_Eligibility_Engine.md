# Software Requirements Specification (SRS)
## Project 26: Loan Eligibility Engine with Rule System

### 1. Project Description
A financial technology (FinTech) application that automates the loan approval process. Users submit financial data (income, debt, credit score), and a backend rule-based engine evaluates the application against dozens of dynamic criteria to determine eligibility, calculate maximum loan amounts, and assign an interest rate tier instantly.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Multi-step forms, eligibility gauges).
- **Backend:** Java Spring Boot (Drools Rule Engine, REST APIs, PDF generation).
- **Scope:** Complex business logic externalized into rules, strict data validation, and automated decision-making.

### 3. Functionalities (Minimum 25)

#### Application Process (Frontend)
1. **Multi-Step Application Form:** Use MaterialUI Steppers to collect Personal Info, Employment Details, Financials, and Loan Request specifics.
2. **Real-Time Data Validation:** Prevent submission if Debt-to-Income (DTI) inputs are mathematically impossible (e.g., debt > income but DTI manually entered as 5%).
3. **Document Upload:** A secure drag-and-drop zone to upload W-2s, payslips, or tax returns (PDF/JPEG).
4. **Instant Decision Dashboard:** Once submitted, a dynamic UI displays "Approved," "Pending Manual Review," or "Declined."
5. **Loan Offer Slider:** If approved, an interactive slider allowing the user to adjust the loan term (e.g., 12 vs 36 months) to see how it affects the monthly payment.
6. **Reasoning Tooltip:** If declined, display clear, legally compliant reasons (e.g., "Credit score below 600 minimum threshold").

#### The Rule Engine (Spring Boot + Drools)
7. **Drools Integration:** Utilize JBoss Drools to separate the business logic from the Java code, writing rules in `.drl` files.
8. **DTI Rule:** Rule that automatically rejects applicants with a Debt-to-Income ratio > 45%.
9. **Credit Score Tiering:** Rule that assigns interest rates based on score ranges (e.g., >750 = 4%, 650-750 = 7%, <650 = 12%).
10. **Employment Tenure Rule:** Rule flagging applicants who have been at their current job for less than 6 months for "Manual Review."
11. **Maximum Loan Calculation:** Algorithm that calculates the maximum allowable loan based on monthly free cash flow.
12. **Knockout Rules:** High-priority rules that immediately abort further processing if a severe red flag is detected (e.g., active bankruptcy).

#### Admin & Underwriter Dashboard
13. **Underwriter Queue:** A MaterialUI DataGrid showing all applications flagged as "Pending Manual Review."
14. **Rule Manager GUI:** A specialized admin screen to edit rule parameters (e.g., changing the DTI limit to 50%) without redeploying the Spring Boot application.
15. **Decision Override:** Allow human underwriters to manually approve a declined loan, requiring a mandatory justification note.
16. **Document Viewer:** Embedded PDF viewer in the admin dashboard to verify uploaded payslips side-by-side with the application data.

#### Financial Calculations & Contracts
17. **Amortization Schedule Generator:** An API that generates a month-by-month breakdown of principal vs. interest payments for the life of the loan.
18. **Truth in Lending Disclosure:** Automatically generate a legally compliant summary PDF detailing the APR, total finance charges, and total amount paid.
19. **Digital Signature Integration:** Mock integration for e-signing the final loan agreement using a provider like DocuSign.

#### Security & Compliance
20. **PII Encryption:** Strong AES-256 encryption for Social Security Numbers and bank account details at rest.
21. **Role-Based Access (RBAC):** Spring Security to ensure customer service reps cannot see full SSNs, only the last 4 digits.
22. **Adverse Action Email:** Automatically generate and send the legally required "Adverse Action Notice" email if a loan is denied.
23. **Audit Trail:** A strict, append-only log of exactly which rule triggered an approval/denial, crucial for regulatory compliance.
24. **API Rate Limiting:** Prevent malicious bots from submitting thousands of fake applications.
25. **Data Purge:** Endpoint to permanently delete a user's financial documents 30 days after a loan is declined.
