# Software Requirements Specification (SRS)
## Project 24: Budget Planner with Spending Behavior Insights

### 1. Project Description
A forward-looking financial planner that goes beyond logging past expenses. Users build proactive budgets using the Zero-Based Budgeting method. The system analyzes historical spending behavior to automatically suggest realistic budget limits and warns users if their planned budget conflicts with their actual behavioral habits.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Budget sliders, progress bars, behavior charts).
- **Backend:** Java Spring Boot (Budget allocation logic, statistical modeling, REST APIs).
- **Scope:** Zero-based budgeting UI, behavioral pattern recognition, robust data visualization.

### 3. Functionalities (Minimum 25)

#### Budget Creation & Allocation (Frontend)
1. **Income Input:** Users start by inputting their total expected monthly income.
2. **Zero-Based Allocation UI:** An interactive interface where users allocate every single dollar to categories until the "Left to Budget" number hits exactly $0.00.
3. **Category Groups:** Organize budgets into groups (e.g., "Fixed Costs", "Discretionary", "Savings").
4. **Drag-and-Drop Reallocation:** Quickly move allocated funds from one category to another (e.g., moving $50 from "Dining" to "Groceries").
5. **Real-time Progress Bars:** As the month progresses and expenses are logged, progress bars fill up, turning red if a category is over-budget.
6. **Rollover Toggles:** Users can mark specific categories (like "Vacation Fund") to roll over unspent money to the next month.

#### Behavior Insights Engine (Spring Boot)
7. **Historical Averaging:** A Java service that calculates the 3-month and 6-month average spending for each category.
8. **"Unrealistic Budget" Warning:** If a user allocates $100 to "Dining," but their 6-month average is $400, the system flags the budget as highly likely to fail.
9. **Weekend vs. Weekday Analytics:** Analyze spending timestamps to provide insights (e.g., "You spend 70% of your discretionary budget on Saturdays").
10. **Velocity Alerts:** A predictive alert sent mid-month: "At your current spending speed, your Groceries budget will run out in 5 days."
11. **Paycheck Scheduling:** Logic to handle users who are paid bi-weekly rather than monthly, splitting the budget requirements accordingly.

#### Expense Logging & Tracking
12. **Quick Expense Form:** Fast UI to manually log an expense and deduct it from a specific budget category.
13. **Split Transactions:** Divide a single receipt (e.g., Walmart) into multiple budget categories.
14. **Refund Handling:** Properly credit refunded money back into the specific budget category it was drawn from.
15. **Savings Goal Tracker:** Treat savings goals as "expenses" in the zero-based budget, ensuring users pay themselves first.

#### Analytics & Reporting
16. **Sankey Diagram:** A visual flow chart showing exactly how Income splits into Fixed Costs, Discretionary, and Savings.
17. **Month-over-Month Comparison:** Line charts comparing the total spent this month against the previous month.
18. **Behavioral Archetype:** Assign the user a fun, psychological spending profile based on their data (e.g., "The Weekend Warrior", "The Steady Saver").

#### User Accounts & Security
19. **JWT Authentication:** Secure user sessions via Spring Security.
20. **Couples Mode (Shared Budget):** Allow two distinct user accounts to link together and contribute/view the same household budget.
21. **Audit Log:** Track which user (in a shared budget) moved money between categories.
22. **Data Export:** Export the monthly budget plan and actual spending as a CSV.
23. **Currency Preferences:** Support international symbols and comma/decimal formatting based on locale.

#### System Features
24. **Month-End Closeout Task:** A backend process that finalizes the current month, calculates rollovers, and generates the blank slate for the new month at midnight.
25. **Admin Metric Dashboard:** View aggregated platform data like average savings rate across all users (anonymized) to build marketing materials.
