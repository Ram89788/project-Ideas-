# Software Requirements Specification (SRS)
## Project 23: Subscription Manager with Churn Prediction

### 1. Project Description
A financial tool designed to help consumers track their recurring subscriptions (Netflix, Gym, Software). The standout feature is a predictive algorithm that analyzes usage frequency and cost to highlight "Zombie Subscriptions" (services the user pays for but rarely uses), actively prompting them to cancel and save money.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Cards, spending charts).
- **Backend:** Java Spring Boot (Recurring task schedulers, analytical models, API integration).
- **Scope:** Subscription lifecycle tracking, data visualization, predictive nudges.

### 3. Functionalities (Minimum 25)

#### Frontend (React + MaterialUI)
1. **Active Subscriptions Grid:** A MaterialUI DataGrid listing all active subscriptions, showing cost, billing cycle (monthly/yearly), and next payment date.
2. **Add Subscription Form:** A modal allowing users to manually input a subscription, providing auto-complete suggestions for popular services (Spotify, Amazon Prime).
3. **Monthly Cost Widget:** A prominent display showing the total fixed cost of all subscriptions per month and per year.
4. **"Zombie" Alert Banner:** A red warning highlighting subscriptions the AI has flagged for potential cancellation.
5. **Usage Tracker Input:** A quick UI for users to log when they actually use a service (e.g., "I went to the gym today").
6. **Category Breakdown Chart:** A pie chart showing subscription spending by category (Entertainment, Utility, Software).
7. **Calendar View:** A visual calendar highlighting exactly which days money will be deducted from the user's account.
8. **Dark Mode Support:** Essential for modern financial dashboards.

#### Backend Logic (Spring Boot)
9. **Next Billing Date Calculator:** A Java service that automatically rolls the "Next Payment Date" forward based on the billing cycle (e.g., adding 1 month or 1 year) once the current date passes.
10. **Churn Prediction Algorithm:** A model that calculates the "Cost Per Use." If a user pays $50/month for a gym but logs 0 visits, the algorithm flags it as a high-churn candidate.
11. **Plaid API Integration (Optional Advanced):** Endpoints designed to connect to the Plaid API to automatically scan a user's bank statement and auto-populate their recurring subscriptions.
12. **Notification Scheduler:** Spring `@Scheduled` tasks that run daily to identify which subscriptions are renewing within 3 days.

#### Alerts & Automation
13. **Upcoming Renewal Alert:** Send an email or push notification 3 days before a yearly subscription (e.g., Amazon Prime) renews to give the user time to cancel.
14. **Free Trial Expiry Warning:** A specific alert type for "Free Trials" that reminds the user 24 hours before the card is actually charged.
15. **Price Hike Detection:** If a user manually updates the cost of a subscription (e.g., Netflix raises prices), calculate and show the yearly impact of that hike.
16. **Cancellation Guides:** Provide direct links to the cancellation pages for the top 50 most popular subscription services.

#### User Account & History
17. **Authentication:** Secure Spring Security JWT login.
18. **Subscription History:** Keep a log of *cancelled* subscriptions so the user can see how much money they've saved over time by quitting services.
19. **Goal Tracking:** Allow users to set a "Maximum Subscription Budget" and warn them if adding a new service pushes them over the limit.
20. **Multi-Currency Support:** Track international software subscriptions in their native currency and convert them to the user's base currency for total calculations.

#### System Features & Admin
21. **Data Encryption:** Encrypt specific billing details or linked account data in the database.
22. **Export Analytics:** Provide an endpoint to download the subscription list as a CSV file.
23. **Global Service Catalog:** Maintain a central database table of popular services, their default logos, and standard pricing to power the frontend auto-complete.
24. **API Rate Limiting:** Protect the backend APIs from brute-force attacks.
25. **Admin Reporting:** View anonymized global statistics (e.g., "What is the most frequently cancelled subscription platform-wide?").
