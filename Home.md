# What is system design?
**System Design** is the process of defining the **architecture, components, modules, interfaces, and data** for system to satisfy specific requirements. It focuses on how software components interact at scale, balancing trade-offs between performance, scalability, reliability, and security. It moves beyond coding to create a blueprint for robust systems.

# Key Aspects of System Design
* **High-Level Design (HLD):** Defines the overall architecture, major components, and data flow.
* **Low-Level Design (LLD):** Details the specific implementation of components, including database design, APIs, and algorithms.
* **Components & Interaction:** Identification of databases, servers, caching, and load balancers to fulfill requirements.
* **Key Design Considerations:** 
  * **Scalability:**  Handling increased traffic.
  * **Reliability / Fault Tolerance:** Ensuring the system survives failures.
  * **Performance:** Minimizing latency.

# System Design Process
1. **Understand Requirements:** Define functional requirements (feature) and non-functional requirements (scale, performance).
2. **Back-of-the-envelop Estimation:** Estimate the scale of the problem (e.g., traffic, storage).
3. **High-Level Design:** Draw the major components.
4. **Database / API Design:** Define data structures and interfaces.
5. **Define and Optimize:** Address bottlenecks and failures.  

Common examples include designing distributed systems like **social media feeds, file storage services, URL shorteners**