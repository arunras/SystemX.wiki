# 1. Requirements
* **Functional:**  
  - **Create Auctions:** Sellers can post an item with description, starting price, and explicit end date.
  - **Place Bids:** Buyers can submit a bid, which is accepted only if it strictly exceeds the current highest bid.
  - **View Auctions:** User can view the active auction details and the real-time highest bid.

* **Non-Functional:**  
  - **High Availability for Reads:** Viewing auctions must be fast and reliable, even during massive traffic spikes.
  - **Strong Consistency for Writes (Bids):**  Bids must process sequentially to guarantee that no two users win with the same price, and out-of-order bids are rejected.
  - **Low Latency Real-Time Updates:** Price updates must push to active viewers instantly to drive engagement.
  - **Scale Assumption:** Design to support **10M+ concurrent auctions** with massive sudden surges as auctions near there end times.

# 2. Entities

# 3. APIs

# 4. Design Deep Dive