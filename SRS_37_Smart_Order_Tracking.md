# Software Requirements Specification (SRS)
## Project 37: Smart Order Tracking with ETA Prediction

### 1. Project Description
A customer-facing post-purchase portal and a backend logistics engine. Instead of relying purely on carrier (UPS/FedEx) APIs, this system uses historical delivery data, weather conditions, and warehouse processing times to generate its own highly accurate "Estimated Time of Arrival" (ETA) predictions, providing customers with a beautiful, transparent tracking experience.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Interactive maps, vertical timelines).
- **Backend:** Java Spring Boot (Carrier API integration, ETA calculation logic, Webhooks).
- **Scope:** Third-party logistics API aggregation, predictive ETA math, and real-time frontend updates.

### 3. Functionalities (Minimum 25)

#### Customer Tracking Portal (Frontend)
1. **The "Where is my order?" UI:** A clean, branded landing page where customers input their Order ID and Email to view status.
2. **Dynamic Progress Bar:** A visual horizontal stepper (Ordered -> Processing -> Shipped -> Out for Delivery -> Delivered).
3. **Interactive Map Tracking:** Integrate Google Maps API or Mapbox to visually show the package's last known scan location traversing the country.
4. **The "Smart ETA" Display:** Prominently display the predicted delivery date (e.g., "Arriving Thursday, Oct 12 between 2 PM - 4 PM").
5. **Itemized Shipment View:** If an order is split into multiple boxes, display multiple distinct tracking timelines on the same page.
6. **"Report an Issue" Button:** Direct integration into customer support if the package is marked "Delivered" but the customer can't find it.
7. **SMS Opt-In Modal:** A quick UI for the customer to enter their phone number to receive text updates.

#### Backend Aggregation & ETA Engine (Spring Boot)
8. **Multi-Carrier API Aggregation:** A Java service that normalizes the wildly different webhook payloads from FedEx, UPS, USPS, and DHL into a single standard `TrackingEvent` object.
9. **Warehouse Processing Prediction:** Add the warehouse's current historical "Pick & Pack" time (e.g., 1.5 days) to the ETA before the carrier even receives the box.
10. **Historical Route Analysis:** The ETA engine looks at past deliveries from Warehouse A to Zip Code B to determine average transit days, overriding the carrier's generic estimate if historical data is better.
11. **Weather Delay Integration:** (Optional Advanced) Check a weather API for major storms in the transit path and automatically add +1 day to the ETA, proactively alerting the customer.
12. **Status Normalization:** Map a carrier's confusing status (e.g., "Tendered to postal agent") to a customer-friendly status ("Handed off to local post office").

#### Alerts & Notifications
13. **Proactive Delay Emails:** If the system detects a package hasn't moved in 48 hours, automatically email the customer apologizing for the delay *before* they complain.
14. **"Out for Delivery" SMS:** Send an SMS alert on the morning of delivery.
15. **Delivery Confirmation Hook:** Trigger a specific "Delivered!" email containing a prompt to leave a product review.

#### Admin & Logistics Dashboard
16. **Global Transit Map:** A massive dashboard view for logistics managers showing all active shipments across the country as dots on a map.
17. **Carrier Performance Metrics:** Charts comparing UPS vs. FedEx on their "On-Time Delivery %" for the current month.
18. **Exception Queue:** A DataGrid highlighting only packages marked with "Delivery Exception" (e.g., wrong address, damaged in transit) so staff can intervene.
19. **Manual ETA Override:** Allow a customer service agent to manually change the displayed ETA if they have inside information from the carrier.

#### System Architecture & Scalability
20. **Webhook Receiver Endpoint:** A highly scalable POST endpoint to instantly accept thousands of status updates per minute from carrier APIs.
21. **Idempotent Updates:** Ensure the database doesn't create duplicate tracking events if a carrier sends the same webhook twice.
22. **Database Caching:** Cache the customer-facing tracking page payload in Redis to handle massive spikes in traffic during holiday seasons.
23. **Security/Privacy:** Ensure the public tracking page URL requires a secure, unguessable hash so malicious actors can't sequentially guess Order IDs to scrape customer addresses.
24. **Data Purging:** Soft-delete tracking data 60 days after delivery to keep the active database lean.
25. **Export API:** Provide an internal API for the Finance team to export shipping data to calculate total freight costs.
