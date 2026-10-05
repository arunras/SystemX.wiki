# Docker
* **Start Up**
```Bash
docker compose -f docker/docker-compose.yml up -d
```

* **Shutdown**
```Bash
docker compose -f docker/docker-compose.yml down
```

* **Rebuild & Relaunch**  
```Bash
docker compose -f docker/docker-compose.yml up --build -d
```

✅ **Restart Subsystem**  
* **Kafka-UI**
```Bash
# Pull down the broken UI container container instance
docker compose -f docker/docker-compose.yml down kafka-ui

# Restart the updated UI configuration in background mode
docker compose -f docker/docker-compose.yml up -d kafka-ui
```

* **pgWeb** 
```Bash
docker compose -f docker/docker-compose.yml up -d pgweb
```

## Spring-Boot
* **Start App:**
```Bash
mvn clean spring-boot:run
```

## Clients
* **Create User**
```Bash
curl -X POST http://localhost:8080/api/v1/users \
     -H "Content-Type: application/json" \
     -d '{"name": "System Architect", "email": "test@stream.io"}'
```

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