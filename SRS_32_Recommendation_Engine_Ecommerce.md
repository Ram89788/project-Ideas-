# Software Requirements Specification (SRS)
## Project 32: Recommendation Engine using User Behavior

### 1. Project Description
A backend-heavy API service and frontend widget system designed to be plugged into an e-commerce platform. It tracks how users browse products and utilizes collaborative filtering and market-basket analysis to generate highly accurate "Frequently Bought Together" and "Customers Who Viewed This Also Viewed" recommendations.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Horizontal product sliders, tracking pixels).
- **Backend:** Java Spring Boot (Event ingestion API, caching, mathematical matrix factorization).
- **Scope:** Clickstream tracking, asynchronous data processing, machine learning concepts (Apriori algorithm/Collaborative Filtering).

### 3. Functionalities (Minimum 25)

#### Clickstream & Event Tracking (Backend)
1. **Event Ingestion API:** A high-throughput endpoint designed to capture micro-interactions: `VIEW_ITEM`, `ADD_TO_CART`, `REMOVE_FROM_CART`, `PURCHASE`.
2. **Session Stitching:** Group anonymous browsing events under a temporary Session ID, and merge them into the User's permanent ID once they log in.
3. **Dwell Time Tracking:** The frontend sends a "ping" every 10 seconds a user stays on a product page, allowing the backend to calculate genuine interest vs. accidental clicks.
4. **Kafka/RabbitMQ Queuing:** (Optional Architecture) Queue incoming clickstream events to prevent the main database from crashing during a Black Friday sale.

#### Recommendation Algorithms
5. **Market Basket Analysis (Apriori):** An algorithm that scans historical `PURCHASE` events to find rules (e.g., "80% of users who buy a Camera also buy a SD Card"). Powers the "Frequently Bought Together" widget.
6. **Item-Based Collaborative Filtering:** Calculate the cosine similarity between products based on user views to power the "Customers who viewed this also viewed" widget.
7. **Recently Viewed Tracker:** A simple, high-speed Redis-backed queue storing the last 10 items the specific user looked at.
8. **Trending/Hot Products Fallback:** If a product is brand new and has no data, default to showing the top 5 globally trending products in that specific category.
9. **Personalized Homepage Feed:** Aggregate the user's historical purchases to recommend products from their favorite brands when they hit the homepage.

#### Frontend Widgets (React)
10. **"Frequently Bought Together" Bundle:** A UI component that shows the main product + 2 recommended accessories, with a single "Add all 3 to Cart" button.
11. **Horizontal Recommendation Slider:** A MaterialUI Carousel at the bottom of the product page showing related items.
12. **"Because You Bought X" Section:** A dedicated section on the user's dashboard generating recommendations based on past orders.
13. **Price/Discount Badges:** Highlight if a recommended product is currently on sale to increase conversion probability.
14. **A/B Testing UI Toggles:** Ability for the frontend to render "Algorithm A" to 50% of users and "Algorithm B" to the other 50%.

#### Analytics & Admin Controls
15. **Recommendation Conversion Dashboard:** A React dashboard for store owners showing exactly how much Revenue ($) was generated directly from users clicking a recommendation widget.
16. **Click-Through Rate (CTR) Tracking:** Track the ratio of `WIDGET_IMPRESSIONS` vs `WIDGET_CLICKS`.
17. **Manual Overrides (Pinning):** Allow an admin to manually "pin" a high-margin product to the top of the recommendation list for a specific category, overriding the AI.
18. **Blacklisting Items:** Prevent the algorithm from ever recommending specific items (e.g., out-of-stock items or restricted 18+ items).

#### Performance & System Architecture
19. **Nightly Matrix Recalculation:** The heavy math required for Collaborative Filtering is scheduled via Spring `@Scheduled` to run at 3:00 AM, updating similarity scores in the database.
20. **Redis Result Caching:** The actual `GET /recommendations/{productId}` endpoint fetches pre-calculated arrays from Redis, ensuring < 50ms response times.
21. **Database Indexing:** Ensure extreme optimization on the `events` table grouping queries.
22. **Data Pruning:** A cron job that deletes `VIEW_ITEM` events older than 90 days to keep the database size manageable and ensure recommendations reflect current trends.

#### Security & Privacy
23. **Cookie Consent Integration:** Do not track `VIEW_ITEM` events if the user has declined tracking cookies (GDPR compliance).
24. **Data Anonymization:** Ensure the export tools for data scientists scrub email addresses and names from the clickstream data.
25. **CORS Configuration:** Ensure the ingestion API only accepts tracking payloads originating from the official React storefront domain.
