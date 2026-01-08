# RLIMITER - Technical Specification

## 1. Introduction

### Overview

RLIMITER is a rate limiting library for API Gateway built on GoLang. The solution provides flexible rate limiting algorithms, distributed architecture support, comprehensive monitoring through OpenTelemetry/Prometheus, and an administrative panel for operational management.

### Goals

- Protect API Gateway from abuse and DDoS attacks
- Ensure fair resource allocation across clients
- Provide flexible rate limiting policies per endpoint
- Enable operational visibility and control
- Support horizontal scaling with Redis

### Scope

The solution includes:
- Core rate limiting library with multiple algorithms
- Middleware integration for Gin/Chi frameworks
- Distributed storage (Redis) for multi-instance deployments
- Administrative UI for monitoring and management
- OpenTelemetry integration for observability
- RBAC with Keycloak integration

---

## 2. Functional Requirements (FR)

### FR-1: Rate Limiting Algorithms

Support three rate limiting algorithms with configurable parameters:

#### Token Bucket Algorithm
- **Library**: `golang.org/x/time/rate`
- **Parameters**:
  - Rate: 10 requests/second (configurable)
  - Burst: 20 requests (configurable)
- **Behavior**: Allows bursts of traffic while maintaining average rate
- **Use case**: Public endpoints with legitimate burst patterns

#### Sliding Window Algorithm
- **Library**: `Narasimha1997/ratelimiter`
- **Parameters**:
  - Window: 1 minute (configurable)
  - Max requests: configurable per endpoint
- **Behavior**: Precise tracking over time window
- **Use case**: Strict rate enforcement for critical endpoints

#### Leaky Bucket Algorithm
- **Library**: `uber-go/ratelimit`
- **Parameters**:
  - Rate: requests per second (configurable)
  - Mode: blocking
- **Behavior**: Smooth traffic at constant rate
- **Use case**: Backend protection with consistent load

### FR-2: Rate Limit Keys

Support multiple key extraction strategies:

#### IP Address
- Extract from `X-Forwarded-For` (if behind proxy) or `RemoteAddr`
- Support for subnet-based limiting (CIDR notation)
- IPv4 and IPv6 support

#### API Key
- Extract from `X-API-Key` header
- Case-sensitive comparison
- Support for key rotation (multiple keys per client)

#### User ID
- Extract from JWT token (configurable claim, default: `sub`)
- Token validation through standard JWT libraries
- Support for multiple token issuers

### FR-3: Endpoint Configuration

Default rate limits by endpoint groups:

| Endpoint Pattern | Rate Limit | Algorithm | Description |
|-----------------|------------|-----------|-------------|
| `/login` | 100 req/min | Sliding Window | Authentication endpoint |
| `/api/*` | 50 req/min | Token Bucket | General API |
| `/admin/*` | 10 req/min | Leaky Bucket | Administrative operations |
| `/internal/*` | No limit | - | Internal service-to-service |

**Features**:
- Wildcard pattern matching
- Priority-based rule matching (most specific wins)
- Per-endpoint algorithm selection
- Dynamic reconfiguration without restart

### FR-4: HTTP Response for Rate Limit Exceeded

When rate limit is exceeded:
- **Status Code**: `429 Too Many Requests`
- **Headers**:
  - `Retry-After`: seconds until next request allowed
  - `X-RateLimit-Limit`: maximum requests allowed
  - `X-RateLimit-Remaining`: remaining requests in current window
  - `X-RateLimit-Reset`: timestamp when limit resets
- **Body**: JSON with error details

```json
{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Please retry after 30 seconds.",
  "retry_after": 30,
  "limit": 50,
  "remaining": 0,
  "reset": 1704470400
}
```

### FR-5: Storage Backends

#### In-Memory Storage
- **Use case**: Testing, single-instance deployments
- **Implementation**: sync.Map or custom concurrent map
- **Pros**: Fast, no external dependencies
- **Cons**: Lost on restart, not distributed

#### Redis Storage
- **Use case**: Production, multi-instance deployments
- **Implementation**: Redis client with connection pooling
- **Features**:
  - Distributed rate limiting across instances
  - TTL-based automatic cleanup
  - Lua scripts for atomic operations
  - Redis Cluster support
- **Failover**: Graceful degradation to in-memory on Redis failure

### FR-6: Configuration Management

#### Configuration Sources
1. **YAML file** (primary):
```yaml
rate_limiter:
  storage: redis
  redis:
    addr: localhost:6379
    password: ""
    db: 0
    pool_size: 10
  rules:
    - pattern: /login
      rate: 100
      per: 1m
      algorithm: sliding_window
    - pattern: /api/*
      rate: 50
      per: 1m
      algorithm: token_bucket
      burst: 20
```

2. **Environment Variables** (override):
```
RLIMITER_STORAGE=redis
RLIMITER_REDIS_ADDR=redis:6379
RLIMITER_REDIS_PASSWORD=secret
```

#### Hot Reload
- Watch configuration file for changes
- Reload without service restart
- Graceful transition (no dropped requests)
- Validation before applying changes
- Rollback on validation failure

### FR-7: Whitelist and Blacklist

#### Whitelist
- Keys in whitelist bypass rate limiting
- Support IP addresses, CIDR subnets, API keys, User IDs
- Configurable per endpoint group
- Dynamic add/remove through Admin UI

#### Blacklist
- Keys in blacklist receive immediate 403 Forbidden
- Higher priority than rate limits
- Support IP addresses, CIDR subnets, API keys, User IDs
- Audit log for all blacklist additions
- Temporary blacklist with auto-expiry

#### Custom Limits
- Override default limits for specific keys
- Higher or lower limits than default
- Per-endpoint or global override
- Priority: Custom > Default

---

## 3. Non-Functional Requirements (NFR)

### NFR-1: Performance

- **Latency**: < 1ms per rate limit check (p99)
- **Throughput**: 100,000 requests/sec per core
- **Memory**: < 100MB for 1M active keys (in-memory)
- **Redis overhead**: < 2ms additional latency (p99)

**Optimization techniques**:
- Lock-free data structures where possible
- Connection pooling for Redis
- Local caching with short TTL (reduce Redis roundtrips)
- Batch operations for bulk checks

### NFR-2: Scalability

- **Horizontal scaling**: Multiple gateway instances with shared Redis
- **No sticky sessions**: Any instance can handle any request
- **Key distribution**: Consistent hashing for Redis Cluster
- **Limits**: Support 10M+ unique keys in Redis

### NFR-3: Reliability

- **Uptime**: 99.99% availability
- **Graceful degradation**: Continue with local limits if Redis fails
- **No cascading failures**: Circuit breaker for Redis connections
- **Data consistency**: Atomic operations via Lua scripts
- **Recovery**: Automatic reconnection to Redis with exponential backoff

### NFR-4: Security

- **DDoS protection**: Automatic blacklist for extreme violators
- **Key security**: Support for key rotation without downtime
- **Audit logging**: All administrative actions logged
- **OWASP API Top 10**: Address relevant vulnerabilities
- **Admin UI**: HTTPS only, CSRF protection, secure headers

### NFR-5: Monitoring and Observability

Comprehensive observability through Prometheus and OpenTelemetry:

#### Prometheus Metrics
- `rate_limit_requests_total{endpoint, key_type, status}` - Counter
- `rate_limit_blocks_total{endpoint, key_type}` - Counter
- `rate_limit_tokens_available{endpoint, algorithm}` - Gauge
- `rate_limit_check_duration_seconds{endpoint}` - Histogram
- `rate_limit_active_keys{key_type}` - Gauge
- `rate_limit_redis_errors_total` - Counter

#### OpenTelemetry Integration
See dedicated section below.

#### Grafana Dashboards
- Real-time traffic visualization
- Block rate trends
- Top violators
- Algorithm performance
- Redis health

#### Alerting
- Alert when block rate > 10%
- Alert when latency p99 > 5ms
- Alert on Redis connection failures
- Alert when specific endpoints approach limits (90%)


---

## 4. Architecture

### 4.1 System Components

```mermaid
flowchart TD
    Client[Client Request] --> AuthMW[Auth Middleware]
    AuthMW --> RateLimitMW[RateLimit Middleware]
    RateLimitMW --> Handler[Request Handler]
    
    RateLimitMW --> KeyExtractor[Key Extractor]
    KeyExtractor --> Storage{Storage Backend}
    
    Storage -->|Development| InMemory[In-Memory Store]
    Storage -->|Production| Redis[Redis Cluster]
    
    InMemory --> RLCore[Rate Limiter Core]
    Redis --> RLCore
    
    RLCore --> TokenBucket[Token Bucket]
    RLCore --> SlidingWindow[Sliding Window]
    RLCore --> LeakyBucket[Leaky Bucket]
    
    RLCore --> Decision{Allowed?}
    Decision -->|Yes| Handler
    Decision -->|No| Block[HTTP 429]
```

**Components**:
1. **Middleware**: HTTP middleware integration (Gin/Chi/net/http)
2. **Key Extractor**: Extracts rate limit keys from requests
3. **Rate Limiter Core**: Algorithm implementations
4. **Storage**: In-memory or Redis backend
5. **Config Manager**: Configuration loading and hot reload
6. **Metrics Exporter**: Prometheus + OpenTelemetry

### 4.2 Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant AuthMW as Auth Middleware
    participant RateLimitMW as RateLimit Middleware
    participant Storage
    participant Handler
    participant Observability
    
    Client->>AuthMW: HTTP Request
    AuthMW->>AuthMW: Validate Token/API Key
    AuthMW->>RateLimitMW: Authenticated Request
    
    RateLimitMW->>RateLimitMW: Extract Key (IP/APIKey/UserID)
    
    RateLimitMW->>Storage: Check Blacklist
    alt In Blacklist
        RateLimitMW-->>Client: 403 Forbidden
    end
    
    RateLimitMW->>Storage: Check Whitelist
    alt In Whitelist
        RateLimitMW->>Handler: Pass Through
        Handler-->>Client: 200 OK
    end
    
    RateLimitMW->>RateLimitMW: Determine Endpoint Rule
    RateLimitMW->>Storage: Check Rate Limit
    
    alt Limit Exceeded
        RateLimitMW->>Observability: Log Block Event
        RateLimitMW-->>Client: 429 Too Many Requests + Retry-After
    else Allowed
        RateLimitMW->>Storage: Decrement Quota
        RateLimitMW->>Observability: Log Allow Event
        RateLimitMW->>Handler: Forward Request
        Handler->>Handler: Process
        Handler-->>Client: 200 OK
    end
```

**Flow Steps**:
1. Request arrives at gateway
2. **Authentication middleware** validates user/API key
3. **Rate Limit middleware**:
   - Extract key (IP/APIKey/UserID)
   - Check blacklist → return 403 if blocked
   - Check whitelist → skip rate limit if whitelisted
   - Determine endpoint group and rule
   - Check rate limit via storage backend
   - If exceeded: return 429 with headers
   - If allowed: decrement quota and pass through
4. **Handler** processes request
5. **Observability**: Log, trace, metrics throughout

### 4.3 Distributed Architecture (Redis)

For multi-instance gateway deployments:

```mermaid
flowchart TD
    subgraph Clients
        C1[Client 1]
        C2[Client 2]
        CN[Client N]
    end
    
    subgraph LoadBalancer[Load Balancer]
        LB[NGINX/HAProxy]
    end
    
    subgraph GatewayCluster[Gateway Cluster]
        GW1[Gateway Instance 1]
        GW2[Gateway Instance 2]
        GWN[Gateway Instance N]
    end
    
    subgraph RedisCluster[Redis Cluster]
        subgraph Shard1[Shard 1]
            M1[Master 1]
            R1[Replica 1]
        end
        subgraph Shard2[Shard 2]
            M2[Master 2]
            R2[Replica 2]
        end
    end
    
    C1 --> LB
    C2 --> LB
    CN --> LB
    
    LB --> GW1
    LB --> GW2
    LB --> GWN
    
    GW1 --> M1
    GW1 --> M2
    GW2 --> M1
    GW2 --> M2
    GWN --> M1
    GWN --> M2
    
    M1 -.replication.-> R1
    M2 -.replication.-> R2
```

**Redis Operations**:
- Use Lua scripts for atomic increment + TTL operations
- Connection pooling to reduce latency
- Read from replicas for stats (eventual consistency OK)
- Write to master for rate limit checks (strong consistency)

**Example Lua Script** (atomic rate limit check):
```lua
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local ttl = tonumber(ARGV[2])
local current = redis.call('GET', key)
if current and tonumber(current) >= limit then
    return 0
end
redis.call('INCR', key)
if tonumber(redis.call('TTL', key)) == -1 then
    redis.call('EXPIRE', key, ttl)
end
return 1
```

### 4.4 Middleware Integration

#### Gin Example
```go
import (
    "github.com/gin-gonic/gin"
    "github.com/romanitalian/rlimiter"
)

func main() {
    r := gin.Default()
    
    // Initialize rate limiter
    limiter, _ := rlimiter.New(rlimiter.Config{
        Storage: rlimiter.StorageRedis,
        RedisAddr: "localhost:6379",
    })
    
    // Apply middleware
    r.Use(limiter.Middleware())
    
    r.GET("/api/users", func(c *gin.Context) {
        c.JSON(200, gin.H{"data": "users"})
    })
    
    r.Run(":8080")
}
```

#### Chi Example
```go
import (
    "github.com/go-chi/chi/v5"
    "github.com/romanitalian/rlimiter"
)

func main() {
    r := chi.NewRouter()
    
    limiter, _ := rlimiter.New(rlimiter.Config{...})
    r.Use(limiter.MiddlewareHTTP)
    
    r.Get("/api/users", handler)
    http.ListenAndServe(":8080", r)
}
```

---

## 5. OpenTelemetry Integration

```mermaid
flowchart LR
    subgraph Gateway[API Gateway]
        App[Application]
        OTelSDK[OpenTelemetry SDK]
    end
    
    subgraph Collector[OTLP Collector]
        Receiver[OTLP Receiver]
        Processor[Processor]
        Exporter[Exporters]
    end
    
    subgraph Backends[Observability Backends]
        Jaeger[Jaeger - Traces]
        Prometheus[Prometheus - Metrics]
        Loki[Loki - Logs]
    end
    
    App -->|Traces/Metrics/Logs| OTelSDK
    OTelSDK -->|OTLP/gRPC| Receiver
    Receiver --> Processor
    Processor --> Exporter
    
    Exporter -->|Jaeger Protocol| Jaeger
    Exporter -->|Remote Write| Prometheus
    Exporter -->|Loki Push| Loki
```

### 5.1 Traces

**Span Creation**:
- Create span for each rate limit check: `rate_limit.check`
- Parent span: HTTP request span (context propagation)

**Span Attributes**:
- `ratelimit.endpoint`: endpoint path
- `ratelimit.key_type`: IP | APIKey | UserID
- `ratelimit.key_value`: hashed key value
- `ratelimit.algorithm`: token_bucket | sliding_window | leaky_bucket
- `ratelimit.result`: allowed | blocked
- `ratelimit.limit`: configured limit value
- `ratelimit.remaining`: remaining quota
- `ratelimit.retry_after`: seconds (if blocked)

**Context Propagation**:
- Extract trace context from HTTP headers (W3C Trace Context)
- Propagate to Redis operations
- Link spans across gateway instances

### 5.2 Metrics

**OTLP Metrics** (in addition to Prometheus):
- `ratelimit.requests` (Counter): total requests checked
- `ratelimit.blocks` (Counter): total blocks
- `ratelimit.latency` (Histogram): check latency distribution
- `ratelimit.tokens` (Gauge): available tokens per algorithm

**Metric Attributes**:
- `endpoint`: endpoint path
- `key_type`: IP | APIKey | UserID
- `status`: allowed | blocked
- `algorithm`: algorithm used

### 5.3 Logs

**Structured Logs via OTLP**:
- Format: JSON
- Levels: INFO (allowed), WARN (blocked), ERROR (errors)

**Log Fields**:
- `timestamp`: RFC3339
- `trace_id`: current trace ID
- `span_id`: current span ID
- `level`: log level
- `endpoint`: endpoint path
- `key`: rate limit key (hashed)
- `key_type`: IP | APIKey | UserID
- `result`: allowed | blocked
- `limit`: configured limit
- `remaining`: remaining quota
- `retry_after`: seconds (if blocked)

**Example Log Entry**:
```json
{
  "timestamp": "2024-01-08T10:30:00Z",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "level": "WARN",
  "message": "rate limit exceeded",
  "endpoint": "/api/users",
  "key": "ip:203.0.113.0",
  "key_type": "IP",
  "result": "blocked",
  "limit": 50,
  "remaining": 0,
  "retry_after": 30
}
```

### 5.4 OTLP Exporters

**Configuration**:
```yaml
observability:
  otlp:
    endpoint: localhost:4317
    protocol: grpc  # or http
    headers:
      api-key: secret
    timeout: 10s
  traces:
    enabled: true
    sampler: parentbased_always_on
  metrics:
    enabled: true
    interval: 30s
  logs:
    enabled: true
```

**Export Targets**:
- **OTLP Collector**: Centralized collector (recommended)
- **Jaeger**: Traces (via OTLP or Jaeger exporter)
- **Zipkin**: Traces (OTLP compatible)
- **Prometheus**: Metrics (via OTLP or native endpoint)

**Failover**:
- Buffer telemetry data on export failure
- Retry with exponential backoff
- Drop oldest data if buffer full (prevent memory leak)


---

## 6. Administrative Panel (Admin UI)

### 6.1 Purpose

The Admin UI is essential for production operations:
- Real-time monitoring and incident response
- Dynamic configuration without service restart
- Operational visibility (blocks, violators, trends)
- Whitelist/blacklist management
- Audit trail for compliance

### 6.2 Dashboard (Real-time Monitoring)

**Key Performance Indicators**:
- Total requests/sec (current and historical)
- Blocked requests/sec
- Block rate percentage
- Active unique keys (IP/APIKey/UserID)
- System latency (p50, p95, p99)
- Redis cluster health

**Visualizations**:
- Time series graphs: requests vs blocks (WebSocket real-time)
- Top 10 violators (by block count)
- Requests distribution by endpoint
- Requests distribution by key type
- Geographic distribution (if GeoIP available)
- Algorithm performance comparison

**Auto-refresh**: WebSocket connection for live updates (1-second interval)

### 6.3 Rate Limit Management

**View Rules**:
- List all configured rules (endpoint, algorithm, limit, burst)
- Search/filter by endpoint pattern
- Show inherited rules vs custom rules

**Create/Edit Rules**:
- Endpoint pattern (exact or wildcard)
- Rate limit (requests per time unit)
- Time unit (second, minute, hour)
- Algorithm selection (token bucket, sliding window, leaky bucket)
- Burst size (for token bucket)
- Priority (for overlapping patterns)
- Enable/disable toggle

**Temporary Rules**:
- Apply rule for fixed duration (e.g., 1 hour)
- Auto-expiry with notification
- Use case: Temporary restrictions during incidents

**Validation**:
- Pattern syntax validation
- Rate limit range checks (min/max)
- Conflict detection (overlapping patterns)

### 6.4 Key Management

#### Whitelist
- **Add**: IP address/CIDR, API key, User ID
- **Scope**: Global or per-endpoint-group
- **Duration**: Permanent or temporary (auto-expiry)
- **Reason**: Required field for audit
- **Actions**: View list, search, delete

#### Blacklist
- **Add**: IP address/CIDR, API key, User ID
- **Scope**: Global (affects all endpoints)
- **Duration**: Permanent or temporary
- **Reason**: Required field for audit
- **Auto-blacklist**: Automatic addition for extreme violators (configurable threshold)
- **Actions**: View list, search, delete, bulk import

#### Custom Limits
- **Override limits** for specific keys
- Higher or lower than default
- Per-endpoint or global
- Priority: Custom > Whitelist > Default > Blacklist

### 6.5 Statistics and History

**Statistics View**:
- Time range selector (last hour, day, week, month, custom)
- Aggregate metrics: total requests, blocks, block rate
- Breakdown by endpoint, key type
- Export: CSV, JSON

**Block History**:
- Paginated table of recent blocks
- Columns: timestamp, endpoint, key, key_type, limit, retry_after
- Filters: time range, endpoint, key
- Search: by key or endpoint
- Details: Click for full request context

**Analytics**:
- Pattern detection: Repeated violators
- Peak hours analysis
- Anomaly detection: Unusual traffic spikes
- Geographic trends (if GeoIP enabled)

### 6.6 System Configuration

**Storage Settings**:
- Current backend: in-memory or Redis
- Redis connection: address, pool size, timeout
- Redis health: connection status, latency, ops/sec
- TTL settings for keys

**Algorithm Defaults**:
- Default algorithm for new rules
- Default burst size (token bucket)
- Default window size (sliding window)
- Retry-After calculation strategy

**Admin UI Settings**:
- WebSocket update interval
- Dashboard refresh rate
- Data retention for history (days)
- Auto-blacklist thresholds

### 6.7 Admin UI Technical Stack

**Backend API**:
- Language: Go
- Framework: Gin or Chi
- Port: 8081 (separate from main gateway)
- Authentication: JWT from Keycloak
- Authorization: RBAC based on JWT claims
- WebSocket: gorilla/websocket for real-time updates

**Frontend**:
- Framework: React + TypeScript (recommended)
- State: Redux or Zustand
- Charts: Recharts or Chart.js
- Real-time: WebSocket client
- Build: Vite
- Responsive: Mobile-friendly

**Security**:
- HTTPS only (enforce TLS 1.3)
- CORS: Strict origin validation
- CSRF: Token-based protection
- Rate limiting: Admin API itself is rate-limited
- Session: Short-lived JWT (15 min access, 7 day refresh)
- Audit: All actions logged with user, timestamp, changes

### 6.8 Admin API Endpoints

**Authentication**:
- `POST /admin/api/auth/login` - Login (redirects to Keycloak)
- `POST /admin/api/auth/refresh` - Refresh token
- `POST /admin/api/auth/logout` - Logout

**Dashboard**:
- `GET /admin/api/dashboard/stats` - Current KPIs
- `GET /admin/api/dashboard/history` - Historical stats (time range)
- `GET /admin/api/dashboard/top-violators` - Top N violators
- `WS /admin/api/dashboard/stream` - Real-time WebSocket

**Rules Management**:
- `GET /admin/api/rules` - List all rules
- `GET /admin/api/rules/:id` - Get rule details
- `POST /admin/api/rules` - Create rule
- `PUT /admin/api/rules/:id` - Update rule
- `DELETE /admin/api/rules/:id` - Delete rule
- `POST /admin/api/rules/:id/toggle` - Enable/disable

**Keys Management**:
- `GET /admin/api/whitelist` - List whitelist
- `POST /admin/api/whitelist` - Add to whitelist
- `DELETE /admin/api/whitelist/:id` - Remove from whitelist
- `GET /admin/api/blacklist` - List blacklist
- `POST /admin/api/blacklist` - Add to blacklist
- `DELETE /admin/api/blacklist/:id` - Remove from blacklist
- `POST /admin/api/blacklist/bulk` - Bulk import
- `GET /admin/api/custom-limits` - List custom limits
- `POST /admin/api/custom-limits` - Create custom limit
- `DELETE /admin/api/custom-limits/:id` - Delete custom limit

**History**:
- `GET /admin/api/history/blocks` - Block history (paginated)
- `GET /admin/api/history/audit` - Audit log (admin actions)
- `GET /admin/api/history/export` - Export statistics (CSV/JSON)

**System**:
- `GET /admin/api/system/health` - System health check
- `GET /admin/api/system/config` - Current configuration
- `PUT /admin/api/system/config` - Update configuration
- `POST /admin/api/system/reload` - Reload configuration

### 6.9 Integration with Rate Limiter

**Communication**:
- Admin UI runs on separate HTTP server (port 8081)
- Rate limiter gateway runs on main port (8080)
- Shared storage: Both access same Redis instance
- Configuration changes: Applied via Redis pub/sub or direct API

**Configuration Sync**:
1. Admin UI updates configuration in Redis
2. Redis pub/sub notifies all gateway instances
3. Gateway instances reload configuration
4. Zero downtime, no request drops

**Multi-Instance Management**:
- Admin UI can manage multiple gateway instances
- View per-instance metrics (if instances report separately)
- Unified view: Aggregate metrics across all instances


---

## 7. Role-Based Access Control (RBAC) - Hybrid Approach with Keycloak

### 7.1 Architecture Principle

**Separation of Concerns**:
- **Keycloak**: Identity Provider (IdP)
  - User management and authentication
  - Role and group management
  - JWT token issuance (OAuth2/OIDC)
  - Single Sign-On (SSO) for multiple services
- **Admin UI**: Policy Enforcement Point (PEP)
  - Authorization based on JWT claims
  - Rate limit rule management
  - Operational monitoring and control

**Benefits**:
- **Standardization**: OAuth2/OIDC protocols, industry standards
- **Scalability**: One Keycloak instance for all services
- **Separation**: IAM separate from business logic
- **Flexibility**: Extend roles without changing gateway code

### 7.2 Roles and Permissions

#### Roles

| Role | Description | Permissions |
|------|-------------|-------------|
| `super_admin` | Full system access | All operations, user management, system config |
| `admin` | Administrative operations | Manage rules, keys, view all stats |
| `operator` | Operational tasks | Manage rules (limited groups), view stats |
| `viewer` | Read-only access | View dashboards and history only |

#### Endpoint Groups

Endpoints are organized into groups for access control:

- `public`: Public endpoints (`/login`, `/register`)
- `api`: General API endpoints (`/api/*`)
- `admin`: Administrative endpoints (`/admin/*`)
- `internal`: Internal service endpoints (`/internal/*`)

#### Permission Matrix

| Operation | super_admin | admin | operator | viewer |
|-----------|-------------|-------|----------|--------|
| View dashboard | ✅ | ✅ | ✅ | ✅ |
| View history | ✅ | ✅ | ✅ | ✅ |
| Manage rules (public, api) | ✅ | ✅ | ✅ | ❌ |
| Manage rules (admin) | ✅ | ✅ | ❌ | ❌ |
| Manage rules (internal) | ✅ | ❌ | ❌ | ❌ |
| Whitelist/Blacklist | ✅ | ✅ | ❌ | ❌ |
| System configuration | ✅ | ❌ | ❌ | ❌ |
| User management | ✅ | ❌ | ❌ | ❌ |

### 7.3 JWT Claims Structure

**Required Claims**:
```json
{
  "sub": "user-uuid",
  "iss": "https://keycloak.example.com/realms/rlimiter",
  "aud": "rlimiter-admin-ui",
  "exp": 1704470400,
  "iat": 1704469500,
  "roles": ["admin"],
  "endpoint_groups": ["public", "api", "admin"]
}
```

**Claim Descriptions**:
- `sub`: User ID (UUID)
- `iss`: Token issuer (Keycloak realm URL)
- `aud`: Intended audience (Admin UI client ID)
- `exp`: Expiration timestamp
- `iat`: Issued at timestamp
- `roles`: Array of assigned roles
- `endpoint_groups`: Array of endpoint groups user can manage

**Optional Claims**:
- `tenant_id`: For multi-tenant deployments
- `project_id`: For multi-project environments
- `email`: User email (for audit logs)
- `name`: User full name (for UI display)

### 7.4 Keycloak Configuration

#### Realm Setup
```
Realm: rlimiter
- Realm Settings:
  - Display name: "RLIMITER Admin"
  - User registration: Disabled (invite-only)
  - Email as username: Enabled
  - Login with email: Enabled
  - Require SSL: All requests
```

#### Client Configuration
```
Client ID: rlimiter-admin-ui
- Access Type: confidential
- Valid Redirect URIs: https://admin.rlimiter.example.com/*
- Web Origins: https://admin.rlimiter.example.com
- Standard Flow: Enabled (Authorization Code)
- Direct Access Grants: Disabled
- Service Accounts: Enabled (for automation)
```

#### Roles
```
Realm Roles:
- super_admin
- admin
- operator
- viewer

Client Roles (optional):
- rlimiter-admin-ui specific roles if needed
```

#### Groups
```
Groups:
- /endpoint_groups/public
- /endpoint_groups/api
- /endpoint_groups/admin
- /endpoint_groups/internal

Group Attributes:
- endpoint_group: <group_name>
```

#### Mappers (Custom Claims)

**Roles Mapper**:
```
Name: roles-mapper
Mapper Type: User Realm Role
Token Claim Name: roles
Claim JSON Type: String Array
Add to ID token: Yes
Add to access token: Yes
Add to userinfo: Yes
```

**Endpoint Groups Mapper**:
```
Name: endpoint-groups-mapper
Mapper Type: Group Membership
Token Claim Name: endpoint_groups
Full group path: No
Add to ID token: Yes
Add to access token: Yes
Add to userinfo: Yes
```

### 7.5 OIDC Integration Flow

#### Authorization Code Flow (Browser)

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant AdminUI as Admin UI
    participant Keycloak
    participant AdminAPI as Admin API
    
    User->>Browser: Visit Admin UI
    Browser->>AdminUI: GET /
    AdminUI-->>Browser: Redirect to Keycloak
    
    Browser->>Keycloak: GET /auth?client_id=...&redirect_uri=...&code_challenge=...
    Keycloak-->>Browser: Login Page
    
    User->>Keycloak: Enter Credentials
    Keycloak->>Keycloak: Authenticate User
    
    Keycloak-->>Browser: Redirect to Admin UI with code
    Browser->>AdminUI: GET /callback?code=xyz
    
    AdminUI->>Keycloak: POST /token (code + code_verifier)
    Keycloak->>Keycloak: Validate PKCE
    Keycloak-->>AdminUI: access_token + refresh_token + id_token
    
    AdminUI->>Browser: Set secure session
    Browser->>AdminAPI: API Request + Authorization: Bearer <token>
    
    AdminAPI->>AdminAPI: Validate JWT signature
    AdminAPI->>AdminAPI: Check claims (roles, endpoint_groups)
    AdminAPI-->>Browser: API Response
```

**Flow Steps**:
1. User visits Admin UI
2. UI redirects to Keycloak: `/auth/realms/rlimiter/protocol/openid-connect/auth`
   - `client_id=rlimiter-admin-ui`
   - `redirect_uri=https://admin.rlimiter.example.com/callback`
   - `response_type=code`
   - `scope=openid profile email`
   - `code_challenge=<PKCE_challenge>`
3. User authenticates in Keycloak
4. Keycloak redirects back with authorization code
5. UI exchanges code for tokens: POST `/token`
   - `grant_type=authorization_code`
   - `code=<authorization_code>`
   - `redirect_uri=...`
   - `code_verifier=<PKCE_verifier>`
6. Keycloak returns:
   - `access_token` (JWT)
   - `refresh_token`
   - `id_token`
7. UI stores tokens securely
8. UI calls Admin API with `access_token` in Authorization header

#### Client Credentials Flow (Service-to-Service)

For automation/CI/CD:
```
POST /auth/realms/rlimiter/protocol/openid-connect/token
- grant_type=client_credentials
- client_id=rlimiter-admin-ui
- client_secret=<secret>
- scope=admin
```

### 7.6 JWT Validation in Admin UI

**Validation Steps**:
1. **Signature verification**:
   - Fetch JWKS from Keycloak: `/.well-known/jwks.json`
   - Cache JWKS with TTL (5 minutes)
   - Rotate cache on signature verification failure
   - Verify JWT signature using public key

2. **Claims validation**:
   - `iss`: Must match Keycloak realm URL
   - `aud`: Must match Admin UI client ID
   - `exp`: Token not expired (with 30s clock skew tolerance)
   - `nbf`: Token valid from (if present)

3. **Role extraction**:
   - Extract `roles` claim
   - Validate role is one of: super_admin, admin, operator, viewer

4. **Endpoint groups extraction**:
   - Extract `endpoint_groups` claim
   - Validate groups exist in configuration

**Middleware Example** (Go):
```go
func KeycloakAuthMiddleware(jwksURL string) gin.HandlerFunc {
    return func(c *gin.Context) {
        token := extractBearerToken(c)
        if token == "" {
            c.AbortWithStatusJSON(401, gin.H{"error": "missing token"})
            return
        }
        
        claims, err := validateJWT(token, jwksURL)
        if err != nil {
            c.AbortWithStatusJSON(401, gin.H{"error": "invalid token"})
            return
        }
        
        // Store claims in context
        c.Set("user_id", claims["sub"])
        c.Set("roles", claims["roles"])
        c.Set("endpoint_groups", claims["endpoint_groups"])
        c.Next()
    }
}

func RBACMiddleware(requiredRole string, requiredGroups []string) gin.HandlerFunc {
    return func(c *gin.Context) {
        roles := c.GetStringSlice("roles")
        groups := c.GetStringSlice("endpoint_groups")
        
        if !hasRole(roles, requiredRole) {
            c.AbortWithStatusJSON(403, gin.H{"error": "insufficient role"})
            return
        }
        
        if len(requiredGroups) > 0 && !hasAnyGroup(groups, requiredGroups) {
            c.AbortWithStatusJSON(403, gin.H{"error": "insufficient group access"})
            return
        }
        
        c.Next()
    }
}
```

### 7.7 Role Management

#### In Keycloak (Recommended)
- **User management**: Create, update, delete users
- **Role assignment**: Assign roles to users
- **Group membership**: Add users to endpoint groups
- **Centralized**: Single source of truth for all services

#### In Admin UI (Operational Only)
- **View users**: Display list of users and their roles (read from Keycloak API)
- **Policy configuration**: Define what each role can do (stored in config file)
- **No user creation**: Users are managed in Keycloak

### 7.8 Break-Glass Access

For emergency access when Keycloak is unavailable:

**Emergency Admin Account**:
```yaml
security:
  break_glass:
    enabled: true
    username: emergency-admin
    password_hash: <bcrypt_hash>
    allowed_ips:
      - 10.0.0.0/8  # Internal network only
    ttl: 3600  # 1 hour session
    audit: true  # All actions logged
```

**Activation**:
1. Set environment variable: `RLIMITER_BREAK_GLASS=true`
2. Login with emergency credentials
3. Limited access: view-only + critical operations
4. All actions logged to audit trail
5. Notification sent to security team

**Restrictions**:
- Only accessible from whitelisted IPs
- Short session TTL (1 hour)
- Cannot modify user roles
- Cannot disable security features
- Every action creates audit log entry

### 7.9 Audit Logging

**Audit Events**:
- User login/logout
- Role changes (in Keycloak)
- Rule creation/modification/deletion
- Whitelist/blacklist additions/removals
- Configuration changes
- Break-glass access usage

**Audit Log Format**:
```json
{
  "timestamp": "2024-01-08T10:30:00Z",
  "event_type": "rule_created",
  "user_id": "user-uuid",
  "user_email": "admin@example.com",
  "user_role": "admin",
  "source_ip": "203.0.113.10",
  "resource": "rules",
  "action": "create",
  "details": {
    "rule_id": "rule-123",
    "endpoint": "/api/users",
    "rate_limit": 50,
    "algorithm": "token_bucket"
  }
}
```

**Storage**:
- Stored in dedicated audit database (append-only)
- Retention: 1 year minimum (configurable)
- Exported to SIEM system (optional)
- Indexed for fast search

### 7.10 Security Best Practices

1. **Token Security**:
   - Short-lived access tokens (15 minutes)
   - Longer-lived refresh tokens (7 days)
   - Rotate refresh tokens on use
   - Revoke tokens on logout

2. **Transport Security**:
   - HTTPS only (TLS 1.3)
   - HSTS headers
   - Secure cookies (HttpOnly, Secure, SameSite)

3. **CORS**:
   - Strict origin validation
   - No wildcard origins in production

4. **CSRF Protection**:
   - Double-submit cookie pattern
   - Or use Authorization header (no cookies)

5. **Rate Limiting**:
   - Admin API itself is rate-limited
   - Per-user limits for API calls
   - Separate limits for read vs write operations


---

## 8. Testing Strategy

### 8.1 Unit Tests

**Scope**: Individual components and algorithms

**Test Coverage**:
- Rate limiting algorithms (token bucket, sliding window, leaky bucket)
- Key extraction logic (IP, API key, JWT)
- Storage backends (in-memory, Redis mocks)
- Configuration parsing and validation
- Middleware logic

**Tools**:
- Framework: `go test`
- Assertions: `github.com/stretchr/testify/assert`
- Mocking: `github.com/stretchr/testify/mock`
- Coverage: `go test -cover` (target: > 80%)

**Example Test**:
```go
func TestTokenBucket_Allow(t *testing.T) {
    limiter := NewTokenBucket(10, 20) // 10/sec, burst 20
    
    // Burst should allow 20 immediate requests
    for i := 0; i < 20; i++ {
        assert.True(t, limiter.Allow())
    }
    
    // 21st request should be blocked
    assert.False(t, limiter.Allow())
    
    // After 1 second, should allow 10 more
    time.Sleep(1 * time.Second)
    for i := 0; i < 10; i++ {
        assert.True(t, limiter.Allow())
    }
}
```

### 8.2 Integration Tests

**Scope**: Component interactions and external dependencies

**Test Scenarios**:
- Rate limiter + Redis integration
- Middleware + HTTP server integration
- Admin UI + Backend API integration
- Keycloak + JWT validation
- Configuration hot reload
- Distributed rate limiting (multiple instances)

**Tools**:
- Docker Compose for dependencies (Redis, Keycloak)
- HTTP client: `net/http/httptest` or real HTTP calls
- Redis client with testcontainers

**Example Setup**:
```yaml
# docker-compose.test.yml
version: '3.8'
services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
  
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"
```

**Example Test**:
```go
func TestDistributedRateLimiting(t *testing.T) {
    // Start Redis container
    redis := startRedisContainer(t)
    defer redis.Stop()
    
    // Create two gateway instances
    gw1 := startGateway(redis.Addr())
    gw2 := startGateway(redis.Addr())
    
    // Send 30 requests to gw1 (limit: 50)
    for i := 0; i < 30; i++ {
        resp := sendRequest(gw1, "/api/users")
        assert.Equal(t, 200, resp.StatusCode)
    }
    
    // Send 20 requests to gw2 (total: 50, at limit)
    for i := 0; i < 20; i++ {
        resp := sendRequest(gw2, "/api/users")
        assert.Equal(t, 200, resp.StatusCode)
    }
    
    // 51st request should be blocked (from any instance)
    resp := sendRequest(gw1, "/api/users")
    assert.Equal(t, 429, resp.StatusCode)
}
```

### 8.3 Load Tests

**Scope**: Performance and scalability under load

**Objectives**:
- Verify throughput: 100k req/sec per core
- Verify latency: < 1ms p99 (in-memory), < 3ms p99 (Redis)
- Verify resource usage: CPU, memory, Redis connections

**Tools**:
- **Vegeta**: HTTP load testing tool
- **k6**: Modern load testing (JavaScript-based)
- **Grafana**: Visualize metrics during tests

**Test Scenarios**:

1. **Baseline Performance**:
```bash
echo "GET http://localhost:8080/api/users" | \
  vegeta attack -rate=10000 -duration=60s | \
  vegeta report -type=text
```

2. **Burst Traffic**:
```bash
echo "GET http://localhost:8080/login" | \
  vegeta attack -rate=0 -max-workers=100 -duration=10s | \
  vegeta report
```

3. **Mixed Workload**:
```javascript
// k6 script
import http from 'k6/http';
export let options = {
  stages: [
    { duration: '2m', target: 10000 },  // Ramp up
    { duration: '5m', target: 10000 },  // Steady
    { duration: '2m', target: 0 },      // Ramp down
  ],
};
export default function() {
  http.get('http://localhost:8080/api/users');
}
```

**Success Criteria**:
- p99 latency < 5ms
- Error rate < 0.01%
- CPU usage < 80% at peak load
- Memory stable (no leaks)

### 8.4 Chaos Engineering

**Scope**: Resilience and failure recovery

**Test Scenarios**:

1. **Redis Failure**:
   - Stop Redis mid-test
   - Verify graceful degradation to in-memory
   - Verify recovery when Redis returns

2. **Network Partition**:
   - Introduce latency/packet loss to Redis
   - Verify timeout handling
   - Verify circuit breaker activation

3. **High Error Rate**:
   - Simulate Redis returning errors
   - Verify error handling and fallback
   - Verify metrics reflect errors

4. **Configuration Corruption**:
   - Provide invalid configuration
   - Verify validation and rollback
   - Verify service continues with old config

**Tools**:
- **Chaos Mesh**: Kubernetes-native chaos engineering
- **Toxiproxy**: Network proxy for simulating failures
- **Pumba**: Docker chaos testing

**Example (Toxiproxy)**:
```bash
# Add latency to Redis
toxiproxy-cli toxic add redis -t latency -a latency=1000

# Add timeout
toxiproxy-cli toxic add redis -t timeout -a timeout=100

# Simulate connection reset
toxiproxy-cli toxic add redis -t reset_peer
```

### 8.5 Security Tests

**Scope**: Authentication, authorization, and security vulnerabilities

**Test Cases**:
- JWT validation (expired, invalid signature, wrong issuer)
- RBAC enforcement (role/group access control)
- CSRF protection
- SQL injection (if applicable)
- XSS in Admin UI
- Rate limiting bypass attempts
- DDoS simulation

**Tools**:
- OWASP ZAP: Automated security scanning
- Manual penetration testing

**Example**:
```go
func TestJWTValidation_ExpiredToken(t *testing.T) {
    expiredToken := createExpiredJWT()
    
    req := httptest.NewRequest("GET", "/admin/api/rules", nil)
    req.Header.Set("Authorization", "Bearer "+expiredToken)
    
    resp := executeRequest(req)
    assert.Equal(t, 401, resp.StatusCode)
    assert.Contains(t, resp.Body, "token expired")
}

func TestRBAC_OperatorCannotAccessSystemConfig(t *testing.T) {
    operatorToken := createJWT(roles: ["operator"])
    
    req := httptest.NewRequest("GET", "/admin/api/system/config", nil)
    req.Header.Set("Authorization", "Bearer "+operatorToken)
    
    resp := executeRequest(req)
    assert.Equal(t, 403, resp.StatusCode)
}
```

### 8.6 CI/CD Pipeline Tests

**GitHub Actions Workflow**:
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-go@v4
        with:
          go-version: '1.21'
      
      - name: Unit Tests
        run: go test -v -race -coverprofile=coverage.out ./...
      
      - name: Integration Tests
        run: |
          docker-compose -f docker-compose.test.yml up -d
          go test -v -tags=integration ./...
          docker-compose -f docker-compose.test.yml down
      
      - name: Coverage Report
        run: go tool cover -html=coverage.out -o coverage.html
      
      - name: Upload Coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage.out
```

---

## 9. Deployment

### 9.1 Docker

**Dockerfile** (multi-stage build):
```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o rlimiter ./cmd/gateway

# Runtime stage
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /app
COPY --from=builder /app/rlimiter .
COPY config.yaml .
EXPOSE 8080 8081
CMD ["./rlimiter"]
```

**Docker Compose** (local development):
```yaml
version: '3.8'
services:
  gateway:
    build: .
    ports:
      - "8080:8080"  # Main gateway
      - "8081:8081"  # Admin UI
    environment:
      RLIMITER_STORAGE: redis
      RLIMITER_REDIS_ADDR: redis:6379
    depends_on:
      - redis
      - keycloak
  
  admin-ui:
    build: ./admin-ui
    ports:
      - "3000:3000"
    environment:
      REACT_APP_API_URL: http://localhost:8081
      REACT_APP_KEYCLOAK_URL: http://localhost:8080
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
  
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: password
    ports:
      - "8080:8080"
    depends_on:
      - postgres
    command: start-dev
  
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: password
    volumes:
      - postgres-data:/var/lib/postgresql/data
  
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
  
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  redis-data:
  postgres-data:
  grafana-data:
```

### 9.2 Kubernetes

**Deployment**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rlimiter-gateway
  namespace: rlimiter
spec:
  replicas: 3
  selector:
    matchLabels:
      app: rlimiter-gateway
  template:
    metadata:
      labels:
        app: rlimiter-gateway
    spec:
      containers:
      - name: gateway
        image: rlimiter/gateway:latest
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 8081
          name: admin
        env:
        - name: RLIMITER_STORAGE
          value: redis
        - name: RLIMITER_REDIS_ADDR
          value: redis-cluster:6379
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 2000m
            memory: 2Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

**Service**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: rlimiter-gateway
  namespace: rlimiter
spec:
  type: LoadBalancer
  selector:
    app: rlimiter-gateway
  ports:
  - name: http
    port: 80
    targetPort: 8080
  - name: admin
    port: 8081
    targetPort: 8081
```

**ConfigMap**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: rlimiter-config
  namespace: rlimiter
data:
  config.yaml: |
    rate_limiter:
      storage: redis
      redis:
        addr: redis-cluster:6379
      rules:
        - pattern: /login
          rate: 100
          per: 1m
          algorithm: sliding_window
        - pattern: /api/*
          rate: 50
          per: 1m
          algorithm: token_bucket
          burst: 20
```

**Helm Chart Structure**:
```
rlimiter-chart/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── hpa.yaml
│   ├── servicemonitor.yaml
│   └── ingress.yaml
```

**Horizontal Pod Autoscaler**:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: rlimiter-gateway-hpa
  namespace: rlimiter
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: rlimiter-gateway
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 9.3 CI/CD Pipeline

**GitHub Actions**:
```yaml
name: Deploy
on:
  push:
    branches: [main]
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Login to Container Registry
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: |
            ghcr.io/romanitalian/rlimiter:latest
            ghcr.io/romanitalian/rlimiter:${{ github.sha }}
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up kubectl
        uses: azure/setup-kubectl@v3
      
      - name: Configure kubeconfig
        run: |
          echo "${{ secrets.KUBECONFIG }}" | base64 -d > kubeconfig
          export KUBECONFIG=kubeconfig
      
      - name: Deploy to Kubernetes
        run: |
          helm upgrade --install rlimiter ./helm/rlimiter-chart \
            --namespace rlimiter \
            --set image.tag=${{ github.sha }} \
            --wait
```

### 9.4 Monitoring Setup

**Prometheus Config**:
```yaml
scrape_configs:
  - job_name: 'rlimiter-gateway'
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
            - rlimiter
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        action: keep
        regex: rlimiter-gateway
      - source_labels: [__meta_kubernetes_pod_ip]
        target_label: __address__
        replacement: $1:8080
```

**Grafana Dashboard**: Provided as JSON export (see `monitoring/grafana-dashboard.json`)

---

## 10. Documentation

### 10.1 API Documentation

- **Swagger/OpenAPI**: Specification for Admin API
- **Postman Collection**: Example requests
- **Code Examples**: Go, Python, Node.js integration examples

### 10.2 User Guides

- **Quick Start Guide**: Setup and basic usage
- **Configuration Guide**: Detailed config options
- **Admin UI Guide**: Using the dashboard
- **Operations Runbook**: Incident response, troubleshooting

### 10.3 Developer Documentation

- **Architecture Decision Records (ADR)**: Key design decisions
- **Contributing Guide**: Code style, PR process
- **API Reference**: GoDoc comments
- **Testing Guide**: How to run tests

---

## Appendix A: Configuration Reference

See `config.example.yaml` for full configuration with comments.

## Appendix B: Metrics Reference

Complete list of Prometheus metrics and OpenTelemetry spans/events.

## Appendix C: Troubleshooting

Common issues and solutions.

