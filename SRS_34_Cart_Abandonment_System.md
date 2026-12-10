# Software Requirements Specification (SRS)
## Project 34: Cart Abandonment Prediction + Recovery System

### 1. Project Description
An e-commerce retention tool designed to recover lost revenue. It monitors user behavior in real-time to predict if they are about to abandon their shopping cart. If abandonment is predicted, it triggers immediate UI interventions (like exit-intent popups). If they leave, it orchestrates a multi-stage, personalized email recovery campaign.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Exit-intent listeners, interactive popups, admin campaign builders).
- **Backend:** Java Spring Boot (Session tracking, predictive heuristics, Email/SMTP scheduling).
- **Scope:** Client-side behavior tracking, automated email workflows, and conversion analytics.

### 3. Functionalities (Minimum 25)

#### Real-Time Prediction & Intervention (Frontend)
1. **Exit-Intent Detection:** A React `useEffect` hook that tracks mouse velocity. If the user's cursor rapidly moves toward the browser's "Close Tab" or "URL bar" area while items are in the cart, trigger an event.
2. **Idle Time Detection:** Detect if a user has been sitting on the checkout page without typing or clicking for more than 3 minutes.
3. **Dynamic Intervention Popup:** A MaterialUI Dialog that appears upon exit-intent, offering a one-time 10% discount code to complete the purchase *now*.
4. **"Save Cart to Email" Button:** A UI feature allowing users who aren't ready to buy to easily email themselves a link to their active cart.
5. **Cart Value Thresholds:** Only trigger the aggressive discount popup if the cart's total value exceeds $50 to protect profit margins on cheap orders.

#### Session & Data Tracking (Backend)
6. **Anonymous Cart Persistence:** Store cart data for non-logged-in users using a backend session tied to a browser cookie, saving it to the database so it's not lost if the tab closes.
7. **Abandonment API Hook:** An endpoint the frontend calls periodically to update the "Last Active" timestamp for a cart.
8. **Cart Status Scheduler:** A Spring `@Scheduled` task that sweeps the database every 15 minutes. Any cart with items, where `Last Active` is > 60 minutes ago, is officially marked as `ABANDONED`.
9. **User Matching:** If an anonymous user abandons a cart, the backend searches historical orders to see if that browser fingerprint or IP has a known email address associated with it.

#### Recovery Campaign Workflow
10. **Multi-Stage Email Sequence:** Create a configurable workflow (e.g., Email 1 sent 2 hours after abandonment, Email 2 sent 24 hours later, Email 3 with a discount sent 48 hours later).
11. **Dynamic Email Templates:** Use Thymeleaf to generate emails that actually display images and prices of the specific items left in that user's cart.
12. **One-Click Cart Restoration:** The link in the email contains a JWT or secure token that, when clicked, instantly logs the user in (or sets the session) and redirects them to the checkout page with their items pre-loaded.
13. **Coupon Code Generator:** The backend dynamically generates a unique, single-use discount code for Email 3 that expires in 24 hours.
14. **Campaign Halt Logic:** If the user purchases the items (or empties the cart manually) after Email 1, the system automatically cancels Emails 2 and 3.

#### Admin Dashboard & Analytics (React)
15. **Recovery Funnel Chart:** A visualization showing: Total Carts -> Abandoned Carts -> Emails Opened -> Carts Recovered.
16. **Revenue Recovered Metric:** A massive dashboard number showing the total $ value of orders finalized *after* an abandonment email was clicked.
17. **A/B Testing Setup:** UI to create two different Subject Lines for Email 1, splitting the audience 50/50 to see which gets a higher open rate.
18. **Campaign Visual Builder:** A drag-and-drop interface to design the timing and content of the multi-stage email workflow.
19. **Most Abandoned Products:** A DataGrid showing which specific products are added to carts but abandoned most frequently.

#### Security, Compliance, & Architecture
20. **GDPR/CAN-SPAM Compliance:** Ensure emails are only sent to users who have previously opted into marketing, and include a clear "Unsubscribe" link.
21. **Unsubscribe Handling:** An API endpoint to immediately remove a user from the active recovery workflow if they click unsubscribe.
22. **Rate Limiting / Anti-Spam:** Ensure the system will *never* send an abandonment email to the same email address more than once every 14 days, even if they abandon multiple carts.
23. **Redis Caching:** Use Redis to handle the high-frequency "Last Active" timestamp updates rather than writing to PostgreSQL every 10 seconds.
24. **Email Bounce Handling:** Integrate with AWS SES or SendGrid webhooks to mark an email as invalid if the recovery email bounces.
25. **Admin Access Control:** Restrict access to the campaign builder to users with the `MARKETING_ADMIN` role.
