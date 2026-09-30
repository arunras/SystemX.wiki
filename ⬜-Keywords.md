# Zookeeper
* ZNode Types:
  - Persistent
  - Ephemeral
  - Sequential 

# Long Running Task Pattern
- Resource Starvation 
- Thread Exhaustion 

# System
- Resource Management
- Client Communication

# LLM
- Inquisitive
- Token Context Window
- Prompt Context Window

# Messaging Patterns (DeCouple)
* Redis
  - Redis Pub/Sub
    - Push-Based
    - Fire-and-forget
    - Broadcast
    - Channel
  - Redis Streams
    - Pull-Based
    - Durable
    - Append-Only Log
* Kafka
  - Pull-Based
  - Disk-first commit log
  - Sequential I/)
  - Immutable
* Queue

# Network
- Network Latency
- End-To-End (e2e) Request Latency
- Request Queuing Time
- Request Per Second (RPS)

# Principles
- Separation of Concerns

# Redis
- Key-Value (KV) cache
- Redis Steams
- Channel
- The Microsecond In-Memory Engine
- Consumer Group > Worker 1, 2, 3,...
- Performance
- Distributed Hash Table
- Global Lookup Table Mapping
- Redis Clusters
- Sessions Cluster
- Sub-millisecond
- Redis RDB (Redis Database Snapshot)
- AOF (Append-Only File Log)
- Point-in-time snapshot
- Command-Logging
- Extremely Fast


# Algorithms
- Nearest-Neighbor Strategy
- Read-Only Inspection Strategy
- Split-Brain
- Stop-The-World

# Stateful vs Stateless Server
* **Stateful:**
  - ✅ Ultra Low Latency
  - ✅ Deterministic Execution
  - ✅ Race Condition Prevention
  - ❌ Complex Routing (Sticky Connections)
  - ❌ Intricate Fault Tolerance
* **Stateless:**
  - ✅ Elastic Scaling
  - ✅ Resilient Failover
  - ❌ Read-Modify-Write
  - ❌ Distributed Race Conditions
* **Hybrid Model:** Use both for different functionalities

# Scaling
- Read Replicas (Read-Heavy Scaling)
- Sharding (Write & Storage Scaling)

# Database
- Contention
- Ingestion
- Read-Heavy (Fan-Out on Read)
- Write-Heavy (Fan-Out on Write)
- Consistent Hashing

# RealTime Update Pattern
- Persistent Connection Management
- Low-latency message routing
- Message ordering
- Routing Messages
- Time-Sortable ID Generation (Snowflake IDs)
- Concurrent
- Operational Transformation (OT)
- Conflict-free Replicated Data Types (CRDTs)

# Hardware
- CPU Starvation
- Memory (RAM) Exhaustion
- Network Bandwidth Chokpoint
- Disk I/O bottlenecks

# Principles
* Persistent Connection: For low latency.
* Pub/Sub: For scaling across servers.
* State Management: For reliability.

# Non-Functional
- Availability
- Consistency
- Scalability
- Latency
- Durability
- High-Throughput
- Constraints
- Consistency-Over-Availability
- Availability-Over-Consistency

# Core
* Architectural Complexity
* Resource Consumption
* Update Latency
* Real-time
* Complexity

# Kafka
* Retention Policies
* High Throughput
- Fault-Tolerant
* Append-Only
* Durability
* In-Sync-Replica (ISR)
* Sequential 
* Randome Disk Writes
* Record (Message)
  * Key
  * Value
  * Timestamp
  * Headers
* Cluster
  * Broker
    * Leader
    * Follower
* Topic
  * Partition
    * Offset (ID)
    * Ordering Guarentee
* Consumer Group
  * Consumer