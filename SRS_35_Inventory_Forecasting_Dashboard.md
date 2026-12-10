# Software Requirements Specification (SRS)
## Project 35: Inventory Forecasting Dashboard

### 1. Project Description
A supply chain management tool for e-commerce or retail businesses. It tracks current inventory levels and analyzes historical sales data to forecast when a product will run out of stock. It automatically generates purchase orders and alerts managers well in advance, taking vendor lead times into account.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Complex data grids, forecasting line charts).
- **Backend:** Java Spring Boot (Time-series forecasting logic, Cron jobs, CRUD operations).
- **Scope:** Heavy database aggregations, statistical forecasting, vendor management, and automated alerts.

### 3. Functionalities (Minimum 25)

#### Inventory Management & Data (Frontend & Backend)
1. **Master Product List:** A MaterialUI DataGrid displaying all SKUs, Current Stock Level, Cost, and Assigned Vendor.
2. **Sales Data Ingestion:** API endpoints to receive daily sales data (units sold per SKU) from external platforms like Shopify or Amazon.
3. **Manual Stock Adjustment:** A UI modal to log manual stock corrections (e.g., "Found 5 damaged units, removing from stock").
4. **Vendor Management:** A database of suppliers, including their minimum order quantities (MOQ) and standard Lead Time (how many days it takes them to deliver).
5. **Low Stock Alerts Banner:** A dashboard widget highlighting SKUs that have dropped below a pre-defined safety threshold.

#### Forecasting Engine (Spring Boot)
6. **Sales Velocity Calculation:** A Java service that calculates the 7-day, 30-day, and 90-day average daily sales velocity for each SKU.
7. **Stockout Date Prediction:** Algorithm that divides Current Stock by the 30-day Sales Velocity to predict the exact calendar date the item will hit 0 stock.
8. **Seasonality Multipliers (Optional Advanced):** Allow admins to set a "Multiplier" for specific months (e.g., Q4 is 2.5x normal volume) which the prediction engine factors into its math.
9. **Reorder Point (ROP) Calculation:** Dynamically calculate the ideal reorder point: `(Sales Velocity * Vendor Lead Time) + Safety Stock`.
10. **Nightly Recalculation Task:** A Spring `@Scheduled` job that updates all predictions at midnight based on the previous day's sales data.

#### Purchase Orders (PO) & Restocking
11. **Auto-Generate PO:** If an item hits its Reorder Point, the system automatically drafts a Purchase Order for the correct Vendor, calculating the required quantity to last another 60 days.
12. **Draft PO Review Screen:** A React view for supply chain managers to review, edit, and approve the AI-generated drafted POs.
13. **Email Vendor Integration:** Upon approval, use Spring Mail to send a formatted PDF of the Purchase Order directly to the vendor's email.
14. **Inbound Shipment Tracking:** Move approved POs to an "In Transit" column, allowing managers to track incoming inventory.
15. **Receive Inventory UI:** A quick barcode-scanning or manual entry UI to receive a PO, instantly adding the units back into the Current Stock ledger.

#### Analytics & Visualizations
16. **Forecasting Line Chart:** A Recharts graph plotting the historical stock level against the predicted future decline, visually intersecting the "0 Stock" line.
17. **Dead Stock Identification:** Flag SKUs that have > 100 units in stock but 0 sales in the last 90 days, highlighting tied-up capital.
18. **Vendor Performance Metrics:** Track the actual delivery time vs. the vendor's promised Lead Time to identify unreliable suppliers.
19. **Cost of Goods (COGS) Calculator:** Calculate the total capital currently sitting in the warehouse.

#### System Security & Architecture
20. **Audit Logging (Spring Envers):** Track every manual adjustment to stock levels and which user made the change to prevent internal theft.
21. **Role-Based Authentication:** Ensure warehouse staff can only access the "Receive Inventory" screen, while Managers can access the "Approve PO" and "Forecasting" screens.
22. **Database Sharding/Indexing:** Apply heavy database indexing on the historical sales table, as forecasting requires summing thousands of rows per SKU.
23. **Export to CSV/Excel:** Allow managers to export the current forecasting predictions for offline analysis.
24. **API Rate Limiting:** Protect the sales ingestion endpoints.
25. **Data Import Wizard:** A tool to initially seed the database by uploading a massive CSV of current warehouse stock.
