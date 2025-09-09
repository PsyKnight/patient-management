# Patient Management System

A microservices-based healthcare management system built with Spring Boot and gRPC.

## Services

- **API Gateway**: Route and manage incoming HTTP requests
- **Auth Service**: Handle authentication and authorization
- **Patient Service**: Manage patient information and records
- **Analytics Service**: Process and analyze patient data
- **Billing Service**: Handle patient billing and payments

## Tech Stack

- Java
- Spring Boot
- Maven
- gRPC
- SQL Database
- Docker

## Getting Started

1. Build the project:
``` bash
mvn clean install
```
2. Start services using Docker:
```docker
docker-compose up
```

## API Documentation
- Auth Service: /auth/v3/api-docs
- Patient Service: /patients/v3/api-docs

## Testing
- Use the provided HTTP files in api-requests/ for REST endpoints
- Use the gRPC request examples in grpc-requests/ for gRPC services
- Run integration tests:
```bash
cd integration-tests
mvn test
```