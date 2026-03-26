# Proposal: Account Service (SVC-01)

## Purpose and Business Value
The Account Service is a core business microservice within the Cloud Banking Platform. It manages the full lifecycle of user accounts, including creation, update, deletion, and retrieval of account data, as well as maintaining account balances and stateful business rules. The service exposes secure APIs for both internal and external consumers, enabling unified account dashboards, seamless integration with transaction and notification services, and supporting regulatory and business requirements for digital banking.

## In-Scope Behavior
- CRUD operations for user accounts (create, retrieve, update, delete)
- Management of account balances and state
- Exposure of account data via REST and gRPC APIs
- Publishing account lifecycle events to Kafka for downstream processing
- Caching of hot account data in Redis for performance
- Secure authentication and authorization (OAuth2, mTLS)
- Integration with PostgreSQL for persistence and Vault for secrets/configuration

## Out-of-Scope Behavior
- Direct handling of transaction processing (delegated to Transaction Service)
- Card management (handled by Card Service)
- Notification dispatch (handled by Notification Service)
- Analytics and reporting (handled by Analytics Service)
- User authentication flows (delegated to Identity Service)

## Responsibilities (Summary)
- Manage user account data and business rules
- Provide APIs for account operations
- Ensure data consistency and security
- Publish account events for integration
- Maintain high availability and performance

## Impacted/Depending Systems and Data Stores
- **PostgreSQL**: Primary data store for account persistence
- **Kafka**: Event streaming for account lifecycle events
- **Redis**: Caching layer for account data
- **Vault**: Secret and configuration management
- **Transaction Service (gRPC)**: For transaction validation and integration

## Acceptance Criteria
- All endpoints in the API spec are implemented and secured (see below)
- Account data is persisted in PostgreSQL and cached in Redis
- Account lifecycle events are published to Kafka topics
- OAuth2/mTLS security is enforced on all APIs
- Service passes health, metrics, and info endpoint checks
- Integration with Vault for secrets/config is functional
- Related feature: F-01 (Unified Account Dashboard) is fully supported

### API Endpoints (from ApiSpec)
- `GET /api/v1/accounts` (list accounts, paginated)
- `GET /api/v1/accounts/{accountId}` (retrieve account)
- `POST /api/v1/accounts` (create account)
- `PUT /api/v1/accounts/{accountId}` (update account)
- `DELETE /api/v1/accounts/{accountId}` (delete account)
- `GET /api/v1/accounts/{accountId}/transactions` (list transactions for account)
- `POST /api/v1/auth/login` (authenticate)
- `POST /api/v1/auth/refresh` (refresh token)
- `GET /health` (health check)

### Key Behaviors (from ArchitectureC3/C4)
- AccountController delegates to AccountService, which uses AccountRepository for persistence
- SecurityInterceptor enforces OAuth2/mTLS on all entry points
- KafkaPublisher publishes events on account changes
- RedisCache is used for hot data
- Vault is used for secrets/configuration

### Related Feature IDs
- F-01 (Unified Account Dashboard)

---