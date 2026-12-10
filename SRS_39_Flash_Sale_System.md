# Software Requirements Specification (SRS)
## Project 39: Flash Sale System with Concurrency Handling

### 1. Project Description
An ultra-high-performance e-commerce module specifically engineered for "Hype Drops" (e.g., sneakers, concert tickets). It manages massive traffic spikes where 50,000 users attempt to buy 500 items at the exact same second. The system focuses heavily on fairness, queue management, bot prevention, and strict concurrency control to prevent overselling.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, WebSockets (for live queue updates).
- **Backend:** Java Spring Boot (Redis queues, Optimistic/Pessimistic locking, rate limiting).
- **Scope:** Distributed systems engineering, high-concurrency database architecture, and anti-bot measures.

### 3. Functionalities (Minimum 25)

#### Pre-Sale & Waiting Room (Frontend + Backend)
1. **The Countdown Page:** A static, highly cached React page showing a massive countdown timer until the drop.
2. **The "Waiting Room":** 30 minutes before the drop, users are moved into a virtual waiting room.
3. **Bot Challenge (CAPTCHA):** Require users to pass an invisible reCAPTCHA or Turnstile before entering the waiting room.
4. **WebSocket Connection:** Establish a lightweight WebSocket connection to the backend to receive the "Drop Live!" signal instantly without refreshing.
5. **Randomized Queue Placement:** At the exact moment of the drop, all users in the waiting room are assigned a random queue position (to prevent latency advantages). Latecomers are placed at the back.

#### Live Queue Management
6. **Live Position Updates:** The UI continuously updates the user's position (e.g., "You are #4,012 in line").
7. **Queue Polling Engine:** A Spring/Redis service that slowly admits users from the queue into the actual checkout flow based on current server load (e.g., admitting 100 users per second).
8. **Estimated Wait Time:** Mathematically predict the wait time based on checkout velocity.
9. **"Sold Out" Broadcast:** Instantly broadcast a "Sold Out" WebSocket message to the remaining 40,000 users in the queue the millisecond inventory hits 0, terminating the queue.

#### Concurrency & Checkout (Spring Boot)
10. **Redis Inventory Decrement:** Manage the initial stock check entirely in Redis (`DECR` command) for microsecond performance, bypassing the SQL database completely during the initial rush.
11. **Cart Reservation Timer:** Once admitted, the user has exactly 5 minutes to complete checkout. If the timer expires, the stock is released back to the next person in the queue.
12. **Optimistic Locking (JPA):** Use `@Version` in Spring Data JPA as a final failsafe when writing the actual order to PostgreSQL to ensure `stock > 0`.
13. **Idempotency Keys:** Prevent double-charging if a panicked user clicks the "Pay" button 15 times while the server is under load.

#### Anti-Bot & Fairness
14. **1-Per-Customer Limit:** Strict backend validation checking the shipping address, IP address, and credit card hash to prevent a single reseller from buying 50 pairs.
15. **Address Jiggling Detection:** NLP logic to catch bots adding random characters to bypass address limits (e.g., "123 Main St" vs "1 2 3 Main Street").
16. **Pre-Authorization:** Verify the user's credit card *before* assigning them inventory to weed out bots with fake cards.

#### Admin Configuration
17. **Drop Builder:** UI to configure the product, total stock, countdown date, and admission rate (users/sec).
18. **Panic Button:** A massive red button on the admin dashboard to instantly halt the queue and lock checkout if a critical bug is detected mid-drop.
19. **Live Traffic Dashboard:** View concurrent WebSocket connections, checkout success rates, and Redis memory usage in real-time.

#### Post-Sale & Scalability
20. **Asynchronous Order Processing:** Accept the payment and immediately return "Success" to the user, but push the actual order generation, email sending, and CRM updating to a Kafka/RabbitMQ background queue.
21. **Loser Consolation Email:** Send an automated email to everyone left in the queue offering a 10% discount on standard merchandise.
22. **Database Auto-Scaling:** Architecture design supporting read-replicas for the product page and a dedicated master node for checkout writes.
23. **CDN Caching:** Ensure all product images and JS bundles are served via a CDN (Cloudflare/AWS CloudFront) so the backend only handles raw API logic.
24. **Load Testing Endpoints:** Specific endpoints created to run tools like JMeter or Gatling against the staging environment to simulate 50k users.
25. **Audit Reconciliation:** A post-drop script that compares total Stripe payments against total Postgres order records to ensure absolute financial accuracy.
