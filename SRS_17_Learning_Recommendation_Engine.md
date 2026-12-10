# Software Requirements Specification (SRS)
## Project 17: Learning Recommendation Engine (Behavior-Based)

### 1. Project Description
An intelligent backend engine and frontend dashboard designed for e-learning platforms. Unlike static course catalogs, this system analyzes a user's behavior (videos watched, quizzes failed, search terms used) to dynamically recommend the most relevant courses, articles, or tutoring sessions, creating a hyper-personalized learning feed.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Horizontal scrolling carousels, dynamic feeds).
- **Backend:** Java Spring Boot (Recommendation algorithm, event tracking API).
- **Scope:** Click-stream data ingestion, collaborative filtering logic, personalized UI rendering.

### 3. Functionalities (Minimum 25)

#### Behavioral Data Ingestion (Spring Boot)
1. **Event Tracking API:** A high-throughput endpoint to ingest user events (e.g., `VIDEO_STARTED`, `VIDEO_COMPLETED`, `QUIZ_FAILED`, `COURSE_SEARCHED`).
2. **Time-on-Page Logging:** Track how long a user spends reading specific articles to determine genuine interest vs. accidental clicks.
3. **Drop-off Tracking:** Identify the exact timestamp a user stops watching a video to avoid recommending similar long-form content.
4. **Skill Tagging System:** Every piece of content in the database must be tagged with specific skills (e.g., "Java", "Spring", "Security").
5. **User Skill Profile Builder:** The backend continuously updates a hidden profile for each user, assigning weight to skills based on their interaction with tagged content.

#### Recommendation Algorithms
6. **Content-Based Filtering:** Suggest courses that share the highest number of exact skill tags with the course the user just finished.
7. **Collaborative Filtering:** Suggest courses based on what similar users (users who took the same prerequisite courses) went on to study next.
8. **Weakness-Targeted Recommendations:** If a user fails a quiz on "Recursion", immediately push a short video explaining "Recursion" to the top of their feed.
9. **Diversity Injection:** Prevent the "echo chamber" effect by randomly injecting 1 or 2 highly-rated courses from a completely different category into the user's feed.
10. **Cold Start Handler:** A fallback algorithm for brand-new users (who have no behavioral data) that suggests globally trending or highly-rated foundational courses.

#### Frontend Interface (React + MaterialUI)
11. **Personalized Home Feed:** A dashboard displaying multiple recommendation bands (e.g., "Because you watched X", "Trending in your cohort", "To improve your weak areas").
12. **MaterialUI Carousels:** Smooth, horizontally scrolling lists for each recommendation band.
13. **Content Cards:** Display thumbnail, title, rating, and an AI-generated "Why this was recommended to you" tooltip on hover.
14. **"Not Interested" Button:** Allow users to dismiss a recommendation, instantly sending a `REJECTED` event to the backend to refine future suggestions.
15. **Save for Later:** A bookmarking system allowing users to save recommended items to a personal queue.

#### Admin & Analytics Dashboard
16. **Recommendation CTR Dashboard:** A React view for admins showing the Click-Through Rate (CTR) of the algorithm's suggestions.
17. **A/B Testing Toggles:** UI controls for admins to route 50% of users to Algorithm A (Content-based) and 50% to Algorithm B (Collaborative) to see which performs better.
18. **Content Orphan Detection:** Identify courses that the algorithm has *never* recommended to anyone in the last 30 days.
19. **Algorithm Weight Tuning:** Sliders in the admin panel to manually adjust the weight of certain events (e.g., making a `COURSE_COMPLETED` event worth 10x more than a `COURSE_CLICKED` event).

#### Performance & System Features
20. **Asynchronous Calculation:** The heavy lifting of recalculating a user's recommendation queue happens in a background Spring `@Async` thread, not during the HTTP request.
21. **Redis Caching:** Cache the generated recommendation lists in Redis for 12 hours to ensure the homepage loads instantly for returning users.
22. **Database Indexing:** Ensure JPA queries grouping user behaviors are heavily indexed to prevent database locking during peak hours.
23. **Data Expiration:** Behavior older than 6 months is given less weight or purged to ensure recommendations reflect the user's *current* interests.
24. **JWT Security:** Ensure user A cannot query the recommendation API to see user B's personalized feed.
25. **Export User Data:** Provide a GDPR-compliant endpoint for a user to download a JSON file of all the behavioral data the engine has collected on them.
