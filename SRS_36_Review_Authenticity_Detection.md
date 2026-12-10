# Software Requirements Specification (SRS)
## Project 36: Review Authenticity Detection System

### 1. Project Description
A fraud-prevention microservice designed for e-commerce or local business directories (like Yelp). It automatically analyzes incoming user reviews for signs of manipulation, astroturfing, or bot activity. It assigns an "Authenticity Score" to every review and hides highly suspicious reviews pending human moderation.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Moderator queue, review detail cards).
- **Backend:** Java Spring Boot (NLP integration, Metadata analysis, IP tracking).
- **Scope:** Text sentiment/stylometry analysis, network graphing, and moderator workflows.

### 3. Functionalities (Minimum 25)

#### Analysis & Detection (Spring Boot)
1. **Metadata Ingestion:** Receive review payloads containing the text, star rating, user ID, timestamp, IP address, and device fingerprint.
2. **Velocity Tracking:** Automatically flag a product if it receives 50+ 5-star reviews within a 2-hour window (a common sign of purchased reviews).
3. **Verified Purchase Check:** Heavily weight the Authenticity Score if the internal database confirms the user actually bought the item.
4. **Text Duplication Detection:** Compare the incoming review text against a hashed database of all other reviews to catch copy-pasted bot spam.
5. **Stylometry Analysis:** Use an NLP service to analyze the writing style (e.g., excessive exclamation marks, all-caps, extreme sentiment) which correlates with fake reviews.
6. **Sentiment vs. Rating Mismatch:** Flag a review if the NLP sentiment is highly negative ("This broke immediately") but the user left 5 stars (or vice-versa).
7. **IP Clustering:** Flag reviews if 10 different "users" leave reviews for the same product from the exact same IP address or subnet.
8. **Account Age Factor:** Lower the trust score of a review if the account was created exactly 5 minutes before leaving a 5-star review and has no other activity.

#### Action & Routing Engine
9. **Score Thresholds:** Configurable logic determining if a review is `AUTO_PUBLISHED` (Score > 80), `FLAGGED_FOR_REVIEW` (50-80), or `AUTO_HIDDEN` (< 50).
10. **Ghost Banning:** If a user is identified as a persistent bot, their reviews appear "published" to them, but are invisibly hidden from the public.
11. **Store Rating Recalculation:** When a fake review is detected and removed, a background task automatically recalculates the store's public 5-star average.

#### Moderator Dashboard (React)
12. **The Moderation Queue:** A fast-loading DataGrid showing all `FLAGGED` reviews, sorted by urgency or product ID.
13. **Review Detail View:** Clicking a flagged review opens a split-pane showing the text on the left and the specific "Suspicious Factors" (e.g., "Duplicate IP", "High Velocity") on the right.
14. **One-Click Actions:** Large MaterialUI buttons to `Publish`, `Delete`, or `Delete & Ban User`.
15. **User Network Graph:** A visual D3.js graph showing if the reviewer's IP is connected to other suspicious accounts.
16. **Bulk Moderation:** Checkboxes to select and delete 50 bot reviews at once.

#### Analytics & Reporting
17. **Fraud Landscape Dashboard:** A pie chart showing the percentage of reviews determined to be fake vs. authentic platform-wide this month.
18. **Top Offending Products:** A list of items that attract the highest volume of fake reviews.
19. **Algorithm Efficacy Metric:** Track how often human moderators agree with the AI's "Flagged" status to measure false-positive rates.
20. **Export Evidence:** Generate a PDF report of a seller's fake reviews to attach to an account suspension email.

#### System Security & Architecture
21. **API Rate Limiting:** Protect the review ingestion API from being DDOSed by botnets using Bucket4j.
22. **Asynchronous Processing:** Put incoming reviews into a RabbitMQ queue so the heavy NLP analysis doesn't block the user's "Submit Review" HTTP request.
23. **Data Anonymization:** Ensure human moderators cannot see the raw IP addresses or PII of the reviewer, only the AI's conclusions.
24. **Global Blacklist:** Maintain a platform-wide blacklist of known bot IP addresses or MAC addresses.
25. **Feedback Loop API:** An endpoint allowing external systems to report a review as fake, feeding that data back into the AI model for retraining.
