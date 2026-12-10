# Software Requirements Specification (SRS)
## Project 28: Transaction Categorization using ML-lite

### 1. Project Description
A backend-heavy financial utility that imports messy, raw bank transaction strings (e.g., "POS DEBIT 1234 MCDONALDS #5512 NY") and uses a combination of exact-match rules, fuzzy string matching, and a lightweight Naive Bayes classifier to cleanly assign them to human-readable categories (e.g., "Dining Out").

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Transaction review grids, training UI).
- **Backend:** Java Spring Boot (Text sanitization, ML-lite classification, CSV processing).
- **Scope:** Natural Language Processing (NLP) techniques, rapid data classification, and active learning UI.

### 3. Functionalities (Minimum 25)

#### Data Ingestion & Sanitization
1. **Bank CSV Importer:** A robust upload tool that maps different bank CSV formats (Chase, BoA, Wells Fargo) to a standard internal transaction schema.
2. **String Sanitization Service:** A Java regex pipeline that strips out dates, transaction IDs, store numbers, and filler words (e.g., "POS", "DEBIT", "LLC") from the raw merchant string.
3. **Plurality & Stemming:** Use NLP techniques to reduce words to their root (e.g., "Pharmacies" -> "Pharmacy") before categorization.
4. **Duplicate Detection:** Identify and ignore duplicate CSV uploads by hashing the transaction date, amount, and original string.

#### Categorization Engine (Spring Boot)
5. **Exact Match Rule Engine:** The fastest layer; checks if the sanitized string exactly matches a known global merchant database (e.g., "netflix" -> "Entertainment").
6. **User-Specific Custom Rules:** Users can define rules that override the global engine (e.g., "If merchant contains 'Apple', categorize as 'Business Expense', not 'Electronics'").
7. **Fuzzy String Matching:** Use the Levenshtein distance algorithm to catch misspellings (e.g., classifying "Walmrt" as "Walmart").
8. **Naive Bayes Classifier (ML-Lite):** If no rules match, pass the string to a lightweight, locally trained probabilistic model that guesses the category based on word frequencies.
9. **Confidence Scoring:** The categorization engine returns the category along with a confidence percentage (0-100%).

#### Frontend Review & Active Learning
10. **"Needs Review" Dashboard:** A specific MaterialUI DataGrid showing only transactions where the engine's confidence score was below 75%.
11. **One-Click Re-Categorization:** Dropdowns on the grid allowing the user to quickly correct the AI's guess.
12. **Active Learning Feedback Loop:** Every time a user manually corrects a category, an API call is made to retrain/update the weights of the Naive Bayes model for that specific user.
13. **Bulk Edit UI:** Select 50 transactions with checkboxes and apply a category to all of them simultaneously.
14. **Categorization Accuracy Chart:** A line chart showing the AI's accuracy improving over time as the user provides more corrections.

#### Analytics & Insights
15. **Spending by Category:** Interactive donut charts visualizing where the money went this month.
16. **Month-over-Month Category Trends:** Compare spending in "Groceries" in May versus April using bar charts.
17. **Top Merchants:** A table showing the top 5 merchants the user spends the most money at, regardless of category.
18. **Unusual Spending Alert:** Flag categories that are 200% higher than their 6-month historical average.

#### Category Management
19. **Default Category Tree:** A hierarchical list of standard categories (e.g., Auto -> Gas, Auto -> Maintenance).
20. **Custom Categories:** Users can create custom categories (e.g., "Dog's Birthday Party") and assign an icon and color code to them.
21. **Category Merging:** Allow a user to merge "Fast Food" into "Dining Out," instantly updating thousands of past transactions.

#### System Features & Security
22. **Data Privacy:** Ensure the machine learning model trains on global data *anonymously*, removing any PII before using a string to update the global dictionary.
23. **Export Categorized Data:** Download the newly cleaned and categorized data as a CSV for accounting software (like QuickBooks).
24. **Batch Processing (Async):** Handle massive CSV files (10,000+ rows) using Spring Batch or `@Async`, notifying the user via UI toast when processing is complete.
25. **Admin Global Rule Manager:** An interface for developers to add new massive companies (e.g., a new streaming service) to the global exact-match database.
