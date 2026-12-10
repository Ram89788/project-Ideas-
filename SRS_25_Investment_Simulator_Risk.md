# Software Requirements Specification (SRS)
## Project 25: Investment Simulator with Risk Scoring

### 1. Project Description
An educational financial platform that allows users to practice investing without using real money. Users are given a virtual starting balance (e.g., $100,000) and can build a simulated portfolio of stocks, ETFs, and cryptocurrencies. The system analyzes their portfolio composition to assign a "Risk Score" and simulates how their portfolio would react to historical market crashes.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Live stock charts, portfolio donut charts).
- **Backend:** Java Spring Boot (External Finance API integration, Risk calculation math, Portfolio CRUD).
- **Scope:** Third-party API integration (Alpha Vantage/Yahoo Finance), real-time pricing updates, and statistical risk modeling.

### 3. Functionalities (Minimum 25)

#### Portfolio Management (Frontend)
1. **Main Dashboard:** A high-level view showing total virtual account value, daily P&L (Profit and Loss), and total P&L.
2. **Asset Search:** A search bar with autocomplete to find stock tickers (e.g., AAPL, TSLA) or crypto symbols.
3. **Virtual Trading UI:** A modal to "Buy" or "Sell" an asset, inputting the number of shares. The system calculates the total cost based on the latest API price.
4. **Portfolio Allocation Chart:** A MaterialUI/Recharts donut chart showing the percentage breakdown of the portfolio (e.g., 40% Tech, 20% Crypto, 40% Cash).
5. **Detailed Asset View:** Clicking an owned asset shows a historical line chart of its price over the last 1Y, 1M, or 1W.
6. **Watchlist:** A side panel allowing users to track assets they don't currently own.

#### Financial Logic & External APIs (Backend)
7. **Market Data Integration:** Spring Boot service connecting to a live financial API (like AlphaVantage, Polygon.io, or Finnhub) to fetch current prices.
8. **Trade Execution Engine:** Backend logic ensuring a user cannot buy an asset if their virtual cash balance is insufficient.
9. **Transaction Ledger:** A JPA entity logging every virtual buy/sell order for historical auditing.
10. **Pricing Cache:** To avoid hitting external API rate limits, temporarily cache asset prices in Redis for 5-10 minutes.
11. **Dividend Simulation:** A scheduled task that credits virtual cash to the user's account if a stock they own issues a simulated dividend.

#### Risk & Scenario Modeling
12. **Beta Calculation:** Calculate the weighted average "Beta" (volatility relative to the market) of the user's stock portfolio to generate a base Risk Score (1-100).
13. **Diversification Penalty:** The algorithm mathematically increases the Risk Score if the user puts more than 50% of their money into a single sector (e.g., Tech).
14. **Historical Stress Test:** An API endpoint that calculates how much money the user's current portfolio would have lost during the 2008 Financial Crisis or the 2020 COVID crash.
15. **Risk Warnings:** UI alerts warning the user if their portfolio is deemed "Extremely Aggressive."

#### Gamification & Social
16. **Leaderboard:** A global ranking showing users with the highest percentage return over the last 30 days.
17. **Monthly Competitions:** Automated tournaments where users start with a fresh $10k and compete to see who ends the month with the most profit.
18. **Shareable Portfolio Card:** Generate an image summarizing the user's portfolio allocation and risk score to share on social media.

#### User & Admin Settings
19. **User Registration:** Standard Spring Security authentication.
20. **Reset Account Button:** Allow users who went bankrupt to hit a "Reset" button, clearing their portfolio and resetting their cash to the starting amount.
21. **Dark/Light Theme:** Built-in Tailwind theme toggling, mimicking professional trading software (which heavily favors dark mode).
22. **Account Snapshots:** A nightly cron job that saves the total account value so the frontend can draw a historical net-worth graph over time.
23. **API Key Rotation:** Admin backend setup to seamlessly rotate external market data API keys if a limit is reached.
24. **Exception Handling:** Graceful error messages in the UI if the external stock market API goes down.
25. **Admin Monitoring:** Track how many API calls the backend is making to third-party services to control server costs.
