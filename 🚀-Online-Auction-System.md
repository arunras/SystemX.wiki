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
A relational database (like PostgreSQL) is ideal for standard metadata to ensure **ACID** compliance, while **Redis** handles volatile, high-throughput bit data.
* **Auction:** `auction_id` (PK), `seller_id`, `title`, `description`, `starting_price`, `start_time`, `end_time`, `status` (active, ended).
* **Bid:** (SQL - for audit/history): `bid_id` (PK), `auction_id` (FK), `buyer_id`, `amount`, `timestamp`.
* **Current Highest Bid Cache (Redis Hash):** `action_id` -> `{highest_bid: X, buyer_id: Y, version: Z}`.


# 3. APIs
* `POST /auctions` -> Creates a new auction listing.
* `GET /auctions/{auction_id}` -> Fetches current auction state.
* `POST /auctions/{auctions_id}/bids` -> Submits a new bid attempt.

# 4. Design
```
[Client] ---> [API Gateway] ---> [Auction Service] ---> [PostgreSQL (Metadata)]

    |                                 |
    |                                 v
    |--------> [Bid Service] ------> [Redis Cluster (Bid Processing / Lock)]

    |                                 |
    v                                 v
[WebSocket Gateway] <------------ [Kafka / Pub-Sub]
```

* **Auction Service:** Manages static metadata, item creations, and historical lookups against the relational database.
* **Bid Service:** A decoupled, ultra-lean service optimized purely for handling rapid incoming bid writes.
* **Redis Cluster:** Act as the primary `in-memory` lock engine and high-speed storage counter to ensure we never hit the slower disk database for inline bid evaluations.

# 5. Deep Dive