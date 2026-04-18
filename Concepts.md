## CAP Theerem

Architects typically use **CAP Theorem** to decide which trade-off to make, as a system can only guarantee **two** of them the **three**:  
1. **Consistency:** Every **read** receives the most recent **write**.
2. **Availability:** Every request received a (non-error) response.
3. **Partition Tolerance:** The system continue to operate despite dropped messages or network failures.