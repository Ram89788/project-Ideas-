# Software Requirements Specification (SRS)
## Project 31: Multi-Vendor Marketplace with Trust Ranking

### 1. Project Description
An e-commerce platform similar to Etsy or Amazon where multiple independent sellers can list products. To protect buyers, the system features a dynamic "Trust Ranking" algorithm that evaluates a seller's fulfillment speed, review authenticity, and return rate, adjusting their visibility in search results accordingly.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Storefront grids, vendor dashboards).
- **Backend:** Java Spring Boot (Order routing, Trust Algorithm, payment splitting).
- **Scope:** Multi-tenant architecture, complex payment flows, and seller analytics.

### 3. Functionalities (Minimum 25)

#### Multi-Tenant Storefront (Frontend)
1. **Global Search & Filter:** A powerful search bar allowing buyers to filter products by category, price, and *specifically* by "Highly Trusted Sellers".
2. **Product Detail Page:** Display product images (MaterialUI Carousel), variations (size/color), and a prominent "Sold By: VendorName" badge.
3. **Vendor Public Storefront:** A dedicated page for each seller showing their banner, bio, all active listings, and their aggregate Trust Score (e.g., 4.8/5 Stars).
4. **Unified Shopping Cart:** Buyers can add products from *different* vendors into a single cart and check out in one transaction.

#### Vendor Dashboard (Frontend)
5. **Product Listing Manager:** A form for vendors to upload products, set stock limits, and define shipping costs.
6. **Order Fulfillment Queue:** A Kanban-style board for vendors to manage incoming orders (Pending -> Shipped -> Delivered).
7. **Store Analytics:** Charts showing the vendor's daily page views, conversion rate, and revenue for the month.
8. **Trust Score Breakdown:** A widget explicitly showing the vendor *why* their trust score is what it is (e.g., "-0.2 points for late shipping last week").

#### Backend Architecture & Payments (Spring Boot)
9. **Multi-Tenant Database Design:** Ensure every product, order, and review is strictly tied to a `vendor_id` using Spring Data JPA.
10. **Payment Splitting Integration:** Integrate with Stripe Connect to take a single $100 payment from a buyer and automatically route $10 to the Platform Fee, $40 to Vendor A, and $50 to Vendor B.
11. **Order Routing System:** When a multi-vendor order is placed, the backend generates distinct `Sub-Orders` so each vendor only sees the items they need to ship.
12. **Inventory Concurrency Control:** Optimistic locking (`@Version` in JPA) to prevent two buyers from purchasing the last item in stock at the same exact millisecond.

#### Trust Ranking Algorithm
13. **Fulfillment Speed Tracker:** A Spring scheduled task that calculates the average time between an order being "Placed" and marked "Shipped" by a vendor.
14. **Dispute Rate Factor:** Negatively impact a vendor's Trust Score if more than 2% of their orders result in a buyer opening a "Not as described" dispute.
15. **Search Visibility Boosting:** The search API actively multiplies the relevance score of a product by the vendor's Trust Score, burying bad sellers on page 10.
16. **New Seller Sandbox:** Brand new vendors are temporarily given a neutral trust score and a "New Seller" badge until they successfully fulfill 10 orders.

#### Reviews & Moderation
17. **Verified Purchase Reviews:** Ensure buyers can only leave a review if the backend confirms they actually purchased and received the item.
18. **Review Sentiment Analysis:** Run reviews through a lightweight NLP classifier; flag 5-star reviews that contain angry text as potential fake/bot reviews.
19. **Vendor Response System:** Allow vendors to publicly reply to a review once.

#### Platform Administration
20. **Admin Approval Queue:** Optional setting requiring new vendors to submit business documents for manual admin approval before they can list products.
21. **Platform Revenue Dashboard:** Admins can view total Gross Merchandise Value (GMV) and total platform fees collected.
22. **Vendor Suspension Toggle:** An instant kill-switch for admins to freeze a fraudulent vendor, hiding all their products instantly.

#### Notifications & System Features
23. **Order Status Webhooks:** Send emails to buyers when a specific vendor ships their portion of the order.
24. **Image Compression:** A Java utility to compress and resize large product images during upload to save S3 storage space and improve load times.
25. **Rate Limiting:** Protect the public product API from malicious scraping bots.
