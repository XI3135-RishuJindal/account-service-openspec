# Design: Account Service (SVC-01)

## Technical Approach

- **Architecture**: Layered microservice (Presentation, Business, Data Access, Integration, Infrastructure)
- **Frameworks**: Java, Spring Boot (with Spring Security, Spring Data JPA)
- **Persistence**: PostgreSQL via JPA/Hibernate
- **API**: REST (OpenAPI 3.0), gRPC for internal calls
- **Eventing**: Kafka for account lifecycle events
- **Caching**: Redis for hot account data
- **Secrets/Config**: Vault integration for dynamic secrets/configuration
- **Security**: OAuth2 (JWT), mTLS, RBAC enforced via SecurityInterceptor

## Data Flow

- **Inbound**: API Gateway routes REST/gRPC calls to AccountController
- **Processing**: AccountController → AccountService → AccountRepository/RedisCache/KafkaPublisher
- **Outbound**: Events published to Kafka; data cached in Redis; responses returned to clients

## APIs

- REST endpoints as per OpenAPI spec (see spec.md)
- gRPC endpoints for high-throughput internal operations

## File/Component Changes

- `AccountController.java`: REST/gRPC endpoint handlers
- `AccountService.java`: Business logic, orchestration
- `AccountRepository.java`: JPA repository for Account entity
- `KafkaPublisher.java`: Publishes events to Kafka
- `RedisCache.java`: Caching adapter
- `SecurityInterceptor.java`: OAuth2/mTLS enforcement
- `ConfigManager.java`: Vault integration
- `Logger.java`: Logging utility

## Deployment

- Containerized via Docker, deployed on Kubernetes (EKS)
- Configured for horizontal scaling (2–5 replicas)
- Uses managed PostgreSQL (RDS), Redis (Elasticache), Kafka (MSK), Vault

## Observability

- Logging via SLF4J/ELK
- Metrics via Prometheus
- Distributed tracing via Jaeger

## Error Handling

- Standardized error responses (ErrorResponse model)
- Retry logic for transient DB/Kafka errors
- Circuit breaker for downstream dependencies

## TODOs

- Confirm event schema for Kafka topics
- Finalize rate limiting and throttling configuration
- Document all error response payloads

---