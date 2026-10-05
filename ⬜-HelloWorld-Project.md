## Peeking Inside The Distributed Containers
To see system design in practice, inspect the containers to confirm data was routed correctly.

* **Check the PostgreSQL State:**  
```Bash
docker exec -it hw-postgres psql -U system_admin -d hello_db -c "SELECT * FROM users;"
```

* **Check the Redis Key Footprint:**
```Bash
docker exec -it hw-redis redis-cli keys "*"
```

* **Inspect the Kafka Event Stream:**
```bash
docker exec -it hw-kafka kafka-console-consumer --bootstrap-server localhost:9092 --topic user-registration-events --from-beginning
```
```bash
docker exec -it hw-kafka kafka-console-consumer --bootstrap-server kafka:9092 --topic user-registration-events --from-beginning
```