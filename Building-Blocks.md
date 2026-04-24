# 1. Domain Name System (DNS)
The **Domain Name System (DNS** is the **phonebook of the internet**, translating human-friendly domain names (like `arun.com`) into machine-readable IP addresses (such as `192.0.2.1`).  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9459effc-ecd3-419d-a028-b4461c0748bb" />  


**How it works?**  
When you type a URL, your browser send a query to a DNS server to find the corresponding IP address.

**Hierarchy:**
1. **DNS resolver:** Initiates the query sequence. 
2. **Root Servers:** The entry point of the hierarchy. 
3. **TLD Servers (Top-Level Domain):** e.g., `.com`, `.org`
4. **Authoritative Name Servers:** The final destination. These servers belong to the organization and provide the actual IP addresses for the requested web or application servers.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/13c82409-df0b-4c97-a95d-78e33a20aaca" />

**CACHEING**  
Caching is the temporary storage of frequently requested resource records. A **record** maps a `name` to a `value` (like and IP address). It is implemented at various levels, including the browser, operating system, local network, and ISP resolvers.  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c220b3c0-83fc-4324-abba-a4ef3bdced29" />

**DNS as a distributed system**  
DNS is a distributed system that provides several key advantages:
* **Resilience:** It avoids a single point of failure (SPOF).
* **Low Latency:** Users can receive responses from geographically nearby servers.
* **Flexibility:** Traffic can be rerouted during maintenance or server failures, ensuring high availability.

There are 13 logical root name servers (labeled A though M), implemented by many physical instances globally and managed by 12 different organizations.
 



