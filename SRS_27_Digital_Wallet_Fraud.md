# Software Requirements Specification (SRS)
## Project 27: Digital Wallet with Fraud Detection Patterns

### 1. Project Description
A secure, high-performance digital wallet application that allows users to deposit funds, send P2P payments, and withdraw money. It features a robust, real-time backend fraud detection system that identifies suspicious transaction patterns (like sudden high-velocity transfers or impossible geographic jumps) and automatically freezes accounts.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (QR scanners, transaction feeds).
- **Backend:** Java Spring Boot (ACID database transactions, Fraud detection algorithms).
- **Scope:** Secure financial ledgers, real-time pattern recognition, and QR code integration.

### 3. Functionalities (Minimum 25)

#### Core Wallet Features (Frontend & Backend)
1. **Wallet Balance Dashboard:** A prominent, real-time display of the user's current available balance and pending funds.
2. **Add Funds API:** Mock integration with a payment gateway (Stripe) to deposit money into the digital wallet from a credit card.
3. **Withdraw Funds API:** Request a transfer from the digital wallet back to a linked bank account.
4. **P2P Transfer Form:** Send money to another user instantly using their `@username` or phone number.
5. **QR Code Generator:** Generate a unique, scannable QR code representing the user's receiving address.
6. **QR Code Scanner:** Utilize the device's camera (via HTML5 APIs) to scan a friend's code and auto-fill the payment form.
7. **Transaction History:** A paginated list of all incoming, outgoing, and system transactions with filter capabilities.

#### Fraud Detection Engine (Spring Boot)
8. **Velocity Checking:** A backend algorithm that flags an account if it attempts more than 10 transactions in 60 seconds.
9. **Impossible Travel Algorithm:** Calculate the distance between the IP address of the current login and the previous login; flag if the speed required exceeds commercial air travel.
10. **New Device/IP Flag:** Require email verification if a withdrawal is attempted from a completely new IP address or device fingerprint.
11. **Sudden Volume Spike:** Flag an account if it suddenly transfers 1000% more money than its 30-day historical average.
12. **Micro-Transaction Dusting:** Detect and block rapid transfers of $0.01, often used by attackers to test stolen credit cards.
13. **Auto-Freeze Protocol:** If a critical fraud pattern is detected, the Spring service automatically changes the user's `account_status` to `FROZEN`, blocking all outbound API requests.

#### User Security & Verification
14. **Two-Factor Authentication (2FA):** Enforce TOTP (Google Authenticator) for any withdrawal exceeding $100.
15. **Biometric Pre-Check:** On mobile browsers, require WebAuthn (FaceID/TouchID) before opening the "Send Money" screen.
16. **KYC Document Upload:** A secure portal to upload a Passport/ID for accounts wanting to lift the $500 monthly transfer limit.
17. **Active Sessions Manager:** A dashboard showing all devices currently logged into the wallet, with a button to force-logout a device remotely.

#### Admin & Fraud Resolution
18. **Fraud Analyst Dashboard:** A specialized React view for bank admins to review accounts frozen by the AI.
19. **Fraud Network Graph:** A visual graph (e.g., using D3.js) showing money flowing between suspicious accounts to identify money-laundering rings.
20. **Manual Unfreeze:** An admin endpoint to restore a user's account after confirming their identity over the phone.
21. **Transaction Reversal API:** A highly restricted endpoint for admins to reverse a fraudulent transfer, settling the ledger back to its original state.

#### System Architecture & Reliability
22. **ACID Compliance (JPA):** Ensure database transactions are strictly annotated with `@Transactional` so a deduction from User A *always* rolls back if the addition to User B fails.
23. **Idempotency Keys:** Require frontend clients to send a unique `UUID` with every payment request to prevent accidental double-charges if the user clicks "Send" twice.
24. **Webhook Notifications:** Send a webhook to an external URL (if the user is a merchant) whenever they receive a payment.
25. **Daily Reconciliation Job:** A nightly batch process that sums all user balances and ensures it perfectly matches the total funds held in the master bank account.
