# 1. Domain Name System (DNS)

⭐ WHAT IS DNS?  

The **Domain Name System (DNS** is the **phonebook of the internet**, translating human-friendly domain names (like `arun.com`) into machine-readable IP addresses (such as `192.0.2.1`).  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9459effc-ecd3-419d-a028-b4461c0748bb" />  

⭐ **HOW IT WORKS?**  

When you type a URL, your browser send a query to a DNS server to find the corresponding IP address.

**HIERARCHY:**
1. **DNS resolver:** Initiates the query sequence. 
2. **Root Servers:** The entry point of the hierarchy. 
3. **TLD Servers (Top-Level Domain):** e.g., `.com`, `.org`
4. **Authoritative Name Servers:** The final destination. These servers belong to the organization and provide the actual IP addresses for the requested web or application servers.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/13c82409-df0b-4c97-a95d-78e33a20aaca" />

⭐ **CACHEING**  

Caching is the temporary storage of frequently requested resource records. A **record** maps a `name` to a `value` (like and IP address). It is implemented at various levels, including the browser, operating system, local network, and ISP resolvers.  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c220b3c0-83fc-4324-abba-a4ef3bdced29" />

⭐ **DNS AS A DISTRIBUTED SYSTEMS**  

DNS is a distributed system that provides several key advantages:
* **Resilience:** It avoids a single point of failure (SPOF).
* **Low Latency:** Users can receive responses from geographically nearby servers.
* **Flexibility:** Traffic can be rerouted during maintenance or server failures, ensuring high availability.

There are 13 logical root name servers (labeled A though M), implemented by many physical instances globally and managed by 12 different organizations.

___

# 2. Load Balancer

⭐ WHAT IS LOAD BALANCER?

**Load Balancer** is a hardware or software that acts as a "traffic cop" sitting in front of servers to distribute incoming network traffic across multiple backend resources. It improves application **availability, scalability, and performance** by ensuring no single server becomes overwhelmed, directing traffic only to healthy, operational servers.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e71e9048-156c-4065-938e-99cc89b85755" />


⭐ **WHY DO WE NEED LOAD BALANCERS?**  

The **load balancer** is the first point of contact inside a data center after the firewall. While low-traffic services my not require one, load balancers provide critical capabilities as traffic increases:
* **Availability:** If a server fails, the system remains online. The load balancer detects faults and reroutes traffic to healthy servers.
* **Scalability:** You can add servers to increase capacity seamlessly. Load balancers make upscaling or downscaling transparent to end users.
* **Performance:** Load balancers can forward requests to servers with the lowest load, improving response times and resource utilization.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ee0a8aa4-7cb5-42b6-8ba7-d3f03d22d34e" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/479d08c1-fd44-404a-88fd-0fab4e9b9dd4" />

Load Balancers ensure reliability by continuously monitoring server health and directing traffic only to servers that can respond efficiently.

⭐ **PLACING LOAD BALANCERS**  

Load Balancers are commonly deployed between clients and backend servers, but they can also operate between internal service layers. In a typical tree-tier architecture, load balancers are placed at the following points:
* Between **end users** and **web servers** (or application gateway).
* Between **web servers** and **application servers**.
* Between **application servers** and **database servers**.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/e6437a7b-76a3-4f59-98ae-7ce209c68461" />

⭐ **LOAD BALANCING ALGORITHMS:**  

**Dynamic Algorithms:**
* **Least Connection:** Checks which servers have the fewest connections open at the time and sends traffic to those servers.
* **Weighted Least Connection:** Gives administrators the ability to assign different weights to each server, assuming that some servers can handles more connections than others.
* **Weighted Response Time:** Averages the response time of each server, and combines that with the number of connections each server has open to determine the traffic.
* **Resource-Based:** Distributes load based on what resource each server has available at the time. Specialized software (called an "agent") running on each server measures that server's available CPU and Memory, and the load balancer queries the agent before distributing traffic to that server.

**Static Algorithms:**
* **Round Robin:** Distributes traffic to a list of servers in rotation using the Domain Name System (DNS).
* **Weighted Round Robin:** Allows an administrator to assign different weights to each server.
* **IP Hash:** Combines incoming traffic's source and destination IP Addresses and use mathematical function to convert it into a hash.






 



