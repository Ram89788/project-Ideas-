# Software Requirements Specification (SRS)
## Project 30: Peer Lending System with Trust Scoring

### 1. Project Description
A micro-financing platform that connects individual borrowers seeking small, short-term loans with individual investors willing to fund them for a return. The core of the system is a proprietary "Trust Scoring" algorithm that analyzes the borrower's social data, repayment history, and platform activity to assess creditworthiness without relying solely on traditional FICO scores.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Marketplace grids, complex borrower profiles).
- **Backend:** Java Spring Boot (Trust algorithm, ledger management, repayment scheduling).
- **Scope:** Two-sided marketplace, complex financial ledgers, algorithmic risk assessment.

### 3. Functionalities (Minimum 25)

#### User Roles & Authentication
1. **Dual Registration:** Strict separation between "Borrower" accounts and "Lender" accounts during onboarding.
2. **Identity Verification (KYC):** Require borrowers to upload government IDs and link bank accounts before requesting funds.
3. **Plaid Integration (Optional Scope):** Connect to bank APIs to verify borrower income and check for bankruptcies.
4. **OAuth Login:** Support Google and LinkedIn logins (LinkedIn data can be used to boost the Trust Score).

#### Trust Scoring Algorithm (Backend)
5. **Base Trust Score Calculator:** A Java service that generates a score (0-1000) based on verified income, employment status, and requested loan ratio.
6. **Behavioral Boosts:** Add points if the user connects a verified LinkedIn profile, maintains a stable email address, or has a history of logging in consistently.
7. **Repayment History Weighting:** The most significant factor; successfully paying back a platform loan drastically increases the score, while a late payment tanks it.
8. **Dynamic Interest Rates:** The backend automatically assigns the loan's APR (e.g., 5% to 25%) inversely proportional to the Trust Score.

#### Borrowing Flow (Frontend + Backend)
9. **Loan Request Form:** Borrowers define the loan amount ($100 - $5000), purpose (e.g., "Medical Bill"), and desired duration (e.g., 6 months).
10. **Repayment Preview:** A dynamic UI component showing the estimated monthly payment based on the assigned interest rate before the borrower hits submit.
11. **Draft Mode:** Allow borrowers to save incomplete loan requests.
12. **Marketplace Listing:** Once approved by the system, the loan is posted to the global Lender Marketplace.

#### Lending Marketplace
13. **Lender Dashboard:** A searchable, filterable grid of all active loan requests.
14. **Advanced Filtering:** Lenders can filter loans by Trust Score tier (A, B, C), Loan Purpose, or Yield (Interest Rate).
15. **Fractional Funding:** Allow multiple lenders to fund a single loan (e.g., 10 people contribute $50 to fund a $500 loan).
16. **Funding Progress Bar:** A visual indicator on the loan card showing how close it is to being fully funded (e.g., 80% Funded).
17. **Auto-Invest Tool:** A feature where lenders set criteria (e.g., "Automatically invest $20 into any 'A-Tier' loan") and the system handles it instantly.

#### Repayment & Ledger Management
18. **Amortization Scheduler:** Once a loan is 100% funded, the backend generates a rigid schedule of repayment dates and exact amounts.
19. **Borrower Payment Portal:** A secure checkout screen for the borrower to make their monthly payment.
20. **Fractional Disbursement Logic:** When a borrower pays $100, a Spring service calculates the exact fractional amount (Principal + Interest - Platform Fee) owed to each of the 10 lenders and credits their virtual wallets.
21. **Late Penalty System:** Automatically apply a flat fee to the borrower's balance if a payment is 3 days late, and notify lenders of the delay.

#### Communication & Legal
22. **Promissory Note Generation:** Use PDFBox to generate a legally binding PDF contract containing the names of the borrower and all lenders, digitally timestamped.
23. **Borrower Q&A:** A comment thread on the loan listing where lenders can ask the borrower clarifying questions anonymously.

#### System Security & Admin
24. **ACID Ledger Compliance:** Strict `@Transactional` database management ensuring that a lender's wallet is deducted *only* if the loan's funded amount increases successfully.
25. **Admin Default Dashboard:** A view for admins to manage loans that have gone into default (>90 days late) and package them for external debt collection agencies.
