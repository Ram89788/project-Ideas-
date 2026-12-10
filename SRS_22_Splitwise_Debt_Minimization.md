# Software Requirements Specification (SRS)
## Project 22: Splitwise++ with Debt Minimization Algorithm

### 1. Project Description
A group finance application designed for roommates or travelers. It allows users to add shared expenses and tracks who owes whom. Its defining feature is a "Debt Minimization Algorithm" that automatically simplifies the complex web of group debts into the absolute minimum number of peer-to-peer transactions required to settle everyone's balances.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Group cards, debt flowcharts).
- **Backend:** Java Spring Boot (Graph algorithms, Group management, REST APIs).
- **Scope:** Complex bill splitting logic, graph-based debt simplification, and group collaboration.

### 3. Functionalities (Minimum 25)

#### Frontend (React + MaterialUI)
1. **Group Dashboard:** A grid of MaterialUI Cards representing different groups (e.g., "Miami Trip", "Apt 4B") displaying the user's total net balance in that group.
2. **Add Expense Modal:** A comprehensive form to input the total cost, description, payer, and how the bill should be split.
3. **Split Logic Toggles:** UI buttons to switch between splitting "Equally", "By Exact Amount", "By Percentage", or "By Shares".
4. **The "Settle Up" View:** A dedicated page showing the user exactly who they need to pay and how much, based on the simplified algorithm.
5. **Debt Flowchart (Visualizer):** Use a library like `react-flow` to visually map out who owes whom in the group before and after simplification.
6. **Activity Feed:** A scrolling timeline showing every expense added, edited, or deleted in the group.
7. **Expense Receipt Upload:** Allow users to attach a photo of a restaurant receipt to the expense entry.
8. **Responsive Mobile View:** Ensure the "Add Expense" button is always easily accessible via a Floating Action Button (FAB) on mobile devices.

#### Backend Debt Algorithm (Spring Boot)
9. **Debt Simplification Engine:** A Java service that treats users as nodes and debts as directed edges in a graph. It calculates the net balance for every user and matches net debtors to net creditors, minimizing total transactions.
10. **Running Balance Calculation:** Efficiently aggregate thousands of tiny expenses into a single net integer for each user.
11. **Multi-Payer Logic:** Handle edge-case expenses where two people chipped in to pay a single $100 bill.
12. **Settlement API:** An endpoint to record a payment (e.g., User A paid User B $20), instantly updating the graph and recalculating remaining debts.
13. **Currency Conversion Module:** Allow expenses to be added in different currencies, converting them to the group's default currency before running the simplification algorithm.

#### Group & User Management
14. **User Registration:** Standard JWT authentication.
15. **Invite Links:** Generate a unique, expiring URL that allows new users to instantly join a specific group.
16. **Dummy Users:** Allow the group creator to add a temporary "guest" user who doesn't have an account, managing their expenses on their behalf.
17. **Leave Group Logic:** Prevent a user from leaving a group if their net balance is not exactly $0.00.

#### Notifications & Collaboration
18. **Push Notifications:** Alert group members immediately when a large expense (>$50) is added.
19. **Settlement Approval:** If User A clicks "I paid B," send a notification to User B to confirm the payment was received before wiping the debt.
20. **Monthly Reminders:** A scheduled task sending gentle reminder emails to users who have owed money for more than 30 days.
21. **Comment Thread:** Allow users to leave comments under a specific expense (e.g., "Did this include the tip?").

#### Data Export & System Security
22. **Export Group Ledger:** Provide a downloadable PDF or CSV containing every transaction ever made in the group.
23. **Soft Deletes:** Implement JPA `@SQLDelete` to soft-delete expenses, ensuring an audit trail remains if someone maliciously deletes a bill.
24. **Concurrency Locking:** Prevent race conditions if two users try to edit the same expense at the exact same millisecond.
25. **Admin Monitoring:** A dashboard for developers to track platform growth, active groups, and monitor API error rates.
