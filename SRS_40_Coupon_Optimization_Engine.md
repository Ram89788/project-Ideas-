# Software Requirements Specification (SRS)
## Project 40: Coupon Optimization Engine

### 1. Project Description
An advanced marketing backend system that manages the lifecycle, distribution, and profitability of discount codes. Instead of static "20% OFF" codes, this engine generates dynamic, single-use codes, tracks their ROI, and calculates the exact "Discount Threshold" required to convert a specific user segment without sacrificing unnecessary margin.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Admin dashboard, campaign builders).
- **Backend:** Java Spring Boot (Coupon generation algorithms, rules engine, ROI tracking).
- **Scope:** High-volume token generation, complex validation rules, and financial analytics.

### 3. Functionalities (Minimum 25)

#### Coupon Generation & Management (Spring Boot)
1. **Bulk Code Generator:** A Java service capable of generating 1,000,000 cryptographically secure, unique, 8-character alphanumeric codes in seconds.
2. **Campaign Configuration:** Group codes into Campaigns (e.g., "Summer Sale 2026").
3. **Dynamic Value Engine:** Configure codes to be a Fixed Amount ($10), a Percentage (15%), or Free Shipping.
4. **Conditional Logic Rules:** Tie codes to strict conditions (e.g., "Valid only if Cart > $100 AND User is a First-Time Buyer AND item is in the 'Shoes' category").
5. **Expiration Logic:** Set codes to expire on a specific date, or X hours after they are assigned to a specific user.

#### Checkout Validation API
6. **Real-Time Validation Endpoint:** A high-speed API that the storefront calls when a user types a code. Returns `isValid`, `discountAmount`, and `errorMessage`.
7. **Stacking Prevention:** Business logic ensuring a user cannot apply a 20% code on top of a 15% code unless explicitly allowed by the campaign settings.
8. **Locking Mechanism:** Temporarily "reserve" a single-use code when the user proceeds to payment, releasing it if the payment fails, to prevent a code from being used twice simultaneously.
9. **Graceful Error Messaging:** Return specific, helpful errors to the frontend (e.g., "This code is only valid for orders over $50" instead of "Invalid Code").

#### Optimization & Targeting
10. **Margin Protection:** A safety rule that calculates the item's cost basis in real-time and invalidates the coupon if it would cause the item to be sold at a net loss.
11. **A/B Testing Campaigns:** Generate two sets of codes for the same audience (e.g., "$20 Off" vs "20% Off" on a $100 item) to see which psychological trigger converts better.
12. **Tiered Loyalty Codes:** Automatically generate a 5% code for Bronze users, 10% for Silver, and 20% for Gold users.
13. **Win-Back Optimization:** Identify users who haven't purchased in 6 months; generate a highly aggressive 30% discount code specifically tied to their email.

#### Admin Dashboard (React)
14. **Live Campaign Dashboard:** View active campaigns, total codes generated, codes redeemed, and total discount value given away.
15. **ROI Calculator:** Compare the "Total Revenue Generated" by a campaign against the "Total Discount Provided" to calculate the campaign's net profitability.
16. **Code Search Tool:** A search bar for Customer Support to look up a specific code (e.g., `SUMMER-X82J`) to see if it was used, when, and by whom.
17. **Manual Invalidation:** A red button to instantly kill an active campaign or a specific code if it leaks to a deal-sharing website (like RetailMeNot).
18. **CSV Export/Import:** Export generated codes to a CSV to give to an external marketing agency (e.g., Mailchimp).

#### User-Facing Features (Optional Integration)
19. **Coupon Wallet:** A UI component on the user's "My Account" page showing all active discount codes currently assigned to them.
20. **Auto-Apply Best Code:** A button in the cart that tests all codes in the user's wallet and automatically applies the one that yields the highest mathematical discount.
21. **Countdown Timer:** Display a ticking timer in the cart if the applied code expires in less than 24 hours.

#### System Security & Architecture
22. **Brute Force Protection:** Temporarily ban an IP address if they input an incorrect code 10 times in 1 minute to prevent automated code-guessing bots.
23. **Case Insensitivity:** Backend logic that normalizes `SuMmEr20` to `SUMMER20` during validation to prevent user frustration.
24. **Redis Tracking:** Store the "Redemption Count" for multi-use codes (e.g., "First 100 people get 50% off") in Redis to prevent race conditions.
25. **Audit Trail:** Track exactly which Admin created a campaign and generated codes to prevent internal fraud.
