This 12-week roadmap is designed to take you from a developer mindset to an architect mindset. It balances foundation theory with practical case studies and mock interview practice.

## Phase 1: The Building Block (Week 1-4)
Focus on the individual components and basic constraints of distributed systems.

* **Week 1: Scaling & Load Balancing**
  * Learn **Vertical vs. Horizontal Scaling** and when to use each.
  * Study **Load Balancers** (Layer 4 vs. Layer 7) and distribution algorithms like **Round Robin** and **Least Connections**.

* **Week 2: Networking & Communication**
  * Master the **Client-Server Model** and **DNS**.
  * Compare protocols: **HTTP/HTTPS, TCP/UDP, gRPC, and WeSockets***.

* **Week 3: The Rules of the Game (Theory)**
  * Deep dive into the **CAP Theorem** (Consistency, Availability, Partition Tolerances).
  * Understand **PACELC**, latency vs. throughput, and availability "nines".

* **Week 4: Caching & CDNs**
  * Study caching strategies (Write-through, Write-back, Write-around) and eviction policies (LRU, LFU).
  * Learn how **CDNs** reduce latency for global users.

## Phase 2: Data & Storage (Weeks 5-8)
Master how data is stored, partitioned, and kept consistent across machines.

* **Week 5: SQL vs. NoSQL**
  * Compare relational database (PostgreSQL, MySQL) with NoSQL type (Key-Value, Document, Columnar, Graph)
  * Study **ACID vs. BASE** properties.

* **Week 6: Scaling Databases**
  * Learn **Replication** (Master-Slave, Multi-Master) for high availability.
  * Study **Sharding/Partitioning** techniques and the importance of shard keys

* **Week 7: Indexes & Advanced Storage**
  * Understand **B-Trees** and **LSM-Trees** work under the hood.
  * Learn about specialized storage like **Blob/Object Storage (S3)** for media files.

* **Week 8: Distributed Messaging**
  * Study **Message Queues** (Kafka, RabbitMQ) to decouple services.
  * Learn about **Event-Driven Architecture** and **Pub/Sub** patterns.

## Phase 3: Putting it Together (Weeks 9-12)
Apply your knowledge to real-world architectures and refine your interview framework.

* **Week 9: Common Architectures**
  * Compare **Monolithic vs. Microservices**.
  * Study the role of **API Gateways** and Service Discovery.

* **Week 10: Case Studies I (Social & Search)**
  * Reverse-engineer systems like **Instagram (image scaling/feeds)** or **Twitter/X** (celebrity problem/fan-out).

* **Week 11: Case Studies II (Streaming * Global)**
  * Study **Youtube/Netflix** (video transcoding/CDNs) and **Uber** (geospatial indexing/real-time tracking).

* **Week 12: The Design Framework & Mocks**
  * Practice a structured approach: 
      * Clarify requirements
      * Estimate scale
      * High-level design
      * Deep dive
      * Trade-offs
  * Perform mock interview on platforms like Interviewing.io or Mockingly.ai
