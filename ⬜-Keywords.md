# Hardware
- CPU Stavation
- Memory (RAM) Exhaustion
- Network Bandwidth Chokpoint
- Disk I/O bottlenecks

# Principles
* Persistent Connection: For low latency.
* Pub/Sub: For scaling across servers.
* State Management: For reliability.

# Non-Functional
* Durability
* Low-Latency
* High-Throughput

# Core
* Architectural Complexity
* Resource Consumption
* Update Latency
* Real-time
* Complexity

# Redis
* Redis Steams
* The Microsecond In-Memory Engine
* Consumer Group > Worker 1, 2, 3,...
* Performance

# Kafka
* Retention Policies
* High Throughput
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