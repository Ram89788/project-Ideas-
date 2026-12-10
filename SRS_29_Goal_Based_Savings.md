# Software Requirements Specification (SRS)
## Project 29: Goal-Based Savings Tracker with Projections

### 1. Project Description
A financial motivational tool that helps users save money for specific life events (e.g., a Wedding, a House Down Payment, a Vacation). Users define goals, target dates, and current balances. The system projects whether they will hit their target based on current contribution rates and visualizes the impact of increasing their monthly savings.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Progress rings, interactive projection sliders).
- **Backend:** Java Spring Boot (Financial projection algorithms, User data CRUD).
- **Scope:** Gamification of savings, predictive financial math, and engaging data visualization.

### 3. Functionalities (Minimum 25)

#### Goal Creation & Management (Frontend)
1. **Goal Setup Wizard:** A multi-step form to define the Goal Name, Target Amount ($), Target Date, and Starting Balance.
2. **Category Icons:** Let users select an icon and theme color for their goal (e.g., a car icon for an auto loan, an airplane for travel).
3. **Goal Dashboard:** A grid of MaterialUI Cards showing all active goals with circular progress rings indicating completion percentage.
4. **Deposit Modal:** A quick-entry form to log a manual deposit toward a specific goal.
5. **Withdrawal Form:** Log an emergency withdrawal, which immediately updates the progress rings and projections backward.

#### Projection Engine (Spring Boot)
6. **"On Track" Algorithm:** A Java service that calculates the required monthly contribution to hit the target date and compares it to the user's actual 3-month average contribution.
7. **Projection Status:** Assign a status flag (`AHEAD_OF_SCHEDULE`, `ON_TRACK`, `AT_RISK`, `BEHIND`) based on the algorithm's output.
8. **Interest Calculator (Optional):** If the money is stored in a High Yield Savings Account, calculate and project compound interest over time to show how much "free money" they will earn.
9. **Impact Simulator API:** An endpoint that receives a hypothetical new monthly contribution amount and returns the new projected completion date.

#### Interactive Visualizations
10. **The Projection Graph:** A line chart showing two lines: The "Ideal Path" to the goal and the "Current Trajectory."
11. **"What-If" Slider:** An interactive slider below the graph (e.g., "What if I save an extra $50/month?") that dynamically updates the projection graph in real-time.
12. **Milestone Confetti:** Trigger an animated confetti drop on the frontend when a user crosses 25%, 50%, 75%, and 100% of their goal.
13. **Time Remaining Counter:** Display exactly how many months, weeks, and days are left until the target date.

#### Automated Features & Reminders
14. **Auto-Deposit Rules:** (Simulation) Allow users to setup a rule like "Deposit $100 every 1st of the month," which automatically logs the transaction.
15. **Payday Nudges:** Send a push notification or email on the 1st and 15th of the month reminding the user to contribute to their goals.
16. **At-Risk Warning:** Send an alert if a goal status changes to `AT_RISK`, suggesting ways to cut expenses to fund it.

#### Portfolio & Organization
17. **Goal Prioritization:** Allow users to drag-and-drop their goals in the dashboard to rank them by personal priority.
18. **"Spare Change" Calculator:** Connect a bank CSV to calculate "Round Ups" (e.g., a $4.50 coffee rounds up to $5.00) and show how much faster they would hit their goal if they invested the $0.50 spare change.
19. **Completed Goals Archive:** A "Hall of Fame" page showing all successfully funded goals and the dates they were completed.

#### Security & System Administration
20. **JWT Authentication:** Secure user logins using Spring Security.
21. **Database Locking:** Prevent data corruption if a user rapidly double-clicks the "Deposit" button via JPA optimistic locking.
22. **Data Export:** Generate a PDF "Savings Report Card" summarizing the user's discipline over the year.
23. **Currency Localization:** Support USD, EUR, INR formatting globally.
24. **Responsive UI:** Ensure the What-If sliders and charts work flawlessly on touch screens.
25. **Admin Metrics:** Monitor the total aggregated target amounts vs. total saved amounts platform-wide to gauge user engagement.
