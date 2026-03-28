# Eureka Server

## Run locally

1. Build
   mvn clean package
2. Run
   mvn spring-boot:run

## Run with Docker Compose

1. Build and start container
   docker compose up -d --build
2. Check logs
   docker compose logs -f eureka-server
3. Stop container
   docker compose down

## Endpoints

- Eureka dashboard: http://localhost:8761
- Health: http://localhost:8761/actuator/health

## Notes

- Uses `optional:configserver:http://localhost:8888` so it can start even if Config Server is down.
- In normal flow, start Config Server first.