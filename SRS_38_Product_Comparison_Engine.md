# Software Requirements Specification (SRS)
## Project 38: Product Comparison Engine with Weighted Scoring

### 1. Project Description
A sophisticated decision-engine module for electronics, SaaS, or automotive e-commerce sites. Users can select up to 4 complex products to compare side-by-side. The standout feature is a "Weighted Scoring" system: users adjust sliders based on what matters most to them (e.g., "Battery Life is 100% important, Weight is 20% important"), and the engine mathematically recalculates and highlights the objective "Winner."

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Sticky headers, complex dynamic tables, sliders).
- **Backend:** Java Spring Boot (Dynamic attribute querying, mathematical scoring logic).
- **Scope:** Dynamic schema design (Entity-Attribute-Value pattern), complex frontend rendering, and real-time mathematical recalculations.

### 3. Functionalities (Minimum 25)

#### Frontend Interface (React + MaterialUI)
1. **The "Add to Compare" Floating Action:** A sticky bar at the bottom of the screen showing thumbnail images of the items currently selected for comparison.
2. **Side-by-Side Comparison Matrix:** A massive MaterialUI table where rows are attributes (RAM, Screen Size) and columns are the selected products.
3. **Sticky Product Headers:** Ensure the product images and "Buy Now" buttons stay fixed at the top of the screen as the user scrolls down the long attribute list.
4. **Highlight Differences Toggle:** A UI toggle that automatically hides any row where all 4 products have the exact same spec, saving the user time.
5. **The Preference Sliders:** A dedicated sidebar with sliders (0-100) for key categories (e.g., Performance, Portability, Price).
6. **Real-time "Winner" Badging:** As sliders are moved, an animated crown or "Best Match" badge jumps to the winning product column.
7. **Radar Chart Visualizer:** A Recharts radar graph overlaying the strengths of the compared products visually.
8. **Share Comparison:** Generate a unique, encoded URL (e.g., `?compare=prod1,prod2&weights=80,20`) so users can text their customized comparison to a friend.

#### Backend Scoring & Data Logic (Spring Boot)
9. **EAV Database Architecture:** Implement an Entity-Attribute-Value schema to allow products in different categories to have entirely different specs without altering the database schema.
10. **Normalization Service:** A Java algorithm that normalizes raw spec numbers (e.g., converting a 4000mAh battery and a 3000mAh battery into a 0-10 score) so they can be mathematically compared.
11. **Weighted Scoring Calculator:** API endpoint that takes the normalized product scores and multiplies them by the user's slider weights to return a final percentage score for each product.
12. **Incompatible Comparison Logic:** Backend validation preventing users from comparing a Laptop to a Refrigerator, returning an elegant error message.
13. **Dynamic Spec Fetching:** Retrieve only the attributes relevant to the specific products being compared to minimize JSON payload size.

#### Admin & Data Management
14. **Spec Sheet Importer:** An admin tool to bulk-upload a CSV of specs for 100 new laptops.
15. **Data Quality Dashboard:** Flag products in the database that are missing critical specs (e.g., a phone missing "Battery Size"), as this breaks the comparison math.
16. **Attribute Weight Configuration:** Admins define whether a higher number is "Better" (e.g., Battery Size) or "Worse" (e.g., Weight/Price) for the normalization algorithm.
17. **Category Master-List:** Admin UI to define which attributes are allowed to be compared within a specific category.

#### Enhancements & Suggestions
18. **"Similar Item" Auto-Suggest:** If a user only selects 1 item, use a recommendation algorithm to automatically suggest 3 direct competitors to fill the matrix.
19. **Review Integration:** Pull the aggregated 5-star rating into the comparison matrix as an official attribute.
20. **Price Pulling:** Ensure the prices displayed in the matrix are pulled live, reflecting any current sales.

#### System Architecture & Analytics
21. **Comparison Analytics:** Track which products are most frequently compared *against* each other to inform marketing strategies (e.g., "People always compare our Product X to Competitor Y").
22. **Caching:** Cache the normalized spec scores in Redis, as specs rarely change, to make the slider math lightning-fast.
23. **Responsive Mobile UI:** Design a specific mobile view (e.g., an accordion style or horizontal swipe) since a 4-column matrix is impossible on a phone screen.
24. **SEO Optimization:** Allow admins to generate static pages for popular comparisons (e.g., `website.com/compare/iphone-vs-galaxy`) to capture Google search traffic.
25. **Export to PDF:** Allow users to download a beautifully formatted PDF of the comparison matrix for B2B procurement scenarios.
