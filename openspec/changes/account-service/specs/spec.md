# Account Service: Technical Specification

## Purpose
The Account Service SHALL provide secure, reliable, and performant management of user account data, exposing APIs for CRUD operations, supporting event-driven integration, and enforcing business rules and security requirements.

---

### Requirement 1: API Endpoints and Contracts

#### Scenario: List Accounts
- **Given** a valid OAuth2 bearer token with `account.read` scope,
- **When** a client calls `GET /api/v1/accounts` with optional pagination,
- **Then** the service SHALL return a paginated list of accounts for the authenticated user.

#### Scenario: Retrieve Account
- **Given** a valid OAuth2 token and an existing account ID,
- **When** a client calls `GET /api/v1/accounts/{accountId}`,
- **Then** the service SHALL return the account details or 404 if not found.

#### Scenario: Create Account
- **Given** a valid OAuth2 token and a valid account creation payload,
- **When** a client calls `POST /api/v1/accounts`,
- **Then** the service SHALL create the account, persist it, publish an event, and return the new account.

#### Scenario: Update Account
- **Given** a valid OAuth2 token and an existing account ID,
- **When** a client calls `PUT /api/v1/accounts/{accountId}` with valid data,
- **Then** the service SHALL update the account, persist changes, publish an event, and return the updated account.

#### Scenario: Delete Account
- **Given** a valid OAuth2 token and an existing account ID,
- **When** a client calls `DELETE /api/v1/accounts/{accountId}`,
- **Then** the service SHALL delete the account, publish an event, and return 204.

#### Scenario: List Transactions for Account
- **Given** a valid OAuth2 token and an account ID,
- **When** a client calls `GET /api/v1/accounts/{accountId}/transactions`,
- **Then** the service SHALL return a paginated list of transactions for that account.

#### Scenario: Authentication and Token Refresh
- **When** a client calls `POST /api/v1/auth/login` or `/api/v1/auth/refresh` with valid credentials/tokens,
- **Then** the service SHALL issue or refresh JWT tokens.

#### Scenario: Health Check
- **When** a client calls `GET /health`,
- **Then** the service SHALL return 200 OK if healthy, 503 if not.

---

### Requirement 2: Data Models

#### Account
- id: string (UUID), required
- type: string, required
- balance: number, required
- currency: string, required
- createdAt: string (date-time), required

#### Transaction
- id: string (UUID), required
- accountId: string (UUID), required
- amount: number, required
- type: string, required
- currency: string, required
- timestamp: string (date-time), required
- description: string, optional

#### PaginationMetadata
- page: integer, required
- size: integer, required
- totalPages: integer, required
- totalElements: integer, required

#### AuthRequest, AuthResponse, RefreshRequest, ErrorResponse
- As per OpenAPI schema (see ApiSpec)

---

### Requirement 3: Security and Error Handling

- All endpoints (except `/health`) MUST require OAuth2 bearer token (JWT) with appropriate scopes.
- mTLS MUST be enforced for all internal service-to-service calls.
- API keys MAY be used for internal automation.
- Standard HTTP status codes and ErrorResponse model MUST be used for errors.
- 401 for unauthorized, 403 for forbidden, 404 for not found, 429 for rate limits, 500 for server errors.

---

### Requirement 4: Component Responsibilities

- **AccountController**: Handles HTTP/REST requests, maps DTOs, enforces security via SecurityInterceptor.
- **AccountService**: Implements business logic, orchestrates workflows, interacts with repository, cache, and event publisher.
- **AccountRepository**: Persists and retrieves account data from PostgreSQL.
- **KafkaPublisher**: Publishes account lifecycle events to Kafka.
- **RedisCache**: Caches hot account data for performance.
- **SecurityInterceptor**: Enforces OAuth2/mTLS on all entry points.
- **ConfigManager**: Loads configuration and secrets from Vault.
- **Logger**: Standardized logging for all operations.

---

### Requirement 5: Integration and Dependencies

- **PostgreSQL**: All account data MUST be persisted here; transient errors MUST be retried with exponential backoff.
- **Kafka**: Account events (created, updated, deleted) MUST be published; failures MUST be logged and retried.
- **Redis**: Frequently accessed account data SHOULD be cached; cache misses MUST fall back to DB.
- **Vault**: All secrets/configuration MUST be loaded at startup and on rotation.
- **Transaction Service (gRPC)**: For transaction listing and validation; errors MUST be handled gracefully.

---

### Requirement 6: Key Flows

#### Account Creation Flow (5–10 steps)
1. Client sends `POST /api/v1/accounts` with payload.
2. SecurityInterceptor validates OAuth2 token and scopes.
3. AccountController validates and maps request to domain model.
4. AccountService applies business rules and creates Account entity.
5. AccountRepository persists Account to PostgreSQL.
6. RedisCache is updated with new account data.
7. KafkaPublisher publishes AccountCreated event.
8. AccountService returns AccountDto to controller.
9. Controller returns 201 response to client.

#### Account Retrieval Flow
1. Client sends `GET /api/v1/accounts/{accountId}`.
2. SecurityInterceptor validates token.
3. AccountController checks RedisCache for account.
4. If cache miss, AccountService loads from PostgreSQL.
5. AccountService returns AccountDto to controller.
6. Controller returns 200 response.

---

### Technologies and Runtime Stack

- Java, Spring Boot
- PostgreSQL
- Kafka
- Redis
- Vault
- REST/gRPC APIs
- OAuth2, mTLS

---

### TODOs
- Clarify detailed error payloads for all edge cases
- Confirm event schema for Kafka topics
- Specify rate limiting and throttling policies

---