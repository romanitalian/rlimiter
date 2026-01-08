# RLIMITER

**RLIMITER** is a high-performance rate limiting library for API Gateway built on GoLang. It provides flexible rate limiting algorithms, distributed architecture support, comprehensive monitoring, and an administrative panel for operational management.

## Features

- **Multiple Algorithms**: Token Bucket, Sliding Window, Leaky Bucket
- **Flexible Keys**: Rate limit by IP, API Key, or User ID (JWT)
- **Distributed**: Redis-backed for multi-instance deployments
- **Middleware**: Easy integration with Gin, Chi, and net/http
- **Admin UI**: Real-time monitoring and management dashboard
- **Observability**: Full OpenTelemetry integration (traces, metrics, logs)
- **RBAC**: Role-based access control with Keycloak integration
- **High Performance**: < 1ms latency, 100k req/sec per core

## Quick Start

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

## Documentation

📘 **[Technical Specification](SPEC.md)** - Complete technical documentation including:
- Functional and non-functional requirements
- Architecture and design decisions
- OpenTelemetry integration
- Administrative panel features
- RBAC with Keycloak
- Testing strategy
- Deployment guide

## Use Cases

- **API Gateway Protection**: Prevent abuse and ensure fair usage
- **DDoS Mitigation**: Automatic blacklisting of violators
- **Multi-Tenant SaaS**: Per-customer rate limiting
- **Microservices**: Rate limit inter-service communication
- **Public APIs**: Enforce tier-based limits (free vs paid)

## Architecture

RLIMITER supports both single-instance (in-memory) and distributed (Redis) deployments:

- **In-Memory**: Fast, zero dependencies, perfect for testing
- **Redis**: Distributed, persistent, production-ready

See [Architecture Documentation](SPEC.md#4-architecture) for details.

## Admin UI

Real-time dashboard for monitoring and management:

- Live traffic visualization
- Top violators tracking
- Dynamic rule configuration
- Whitelist/blacklist management
- Historical statistics and exports

See [Admin UI Documentation](SPEC.md#6-administrative-panel-admin-ui) for details.

## Requirements

- Go 1.21+
- Redis 7+ (for distributed mode)
- Keycloak (for Admin UI RBAC, optional)

## Installation

```bash
go get github.com/romanitalian/rlimiter
```

## Configuration

```yaml
rate_limiter:
  storage: redis
  redis:
    addr: localhost:6379
    password: ""
    db: 0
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

See [Configuration Reference](SPEC.md#appendix-a-configuration-reference) for all options.

## Testing

```bash
# Unit tests
go test ./...

# Integration tests (requires Docker)
docker-compose -f docker-compose.test.yml up -d
go test -tags=integration ./...

# Load tests
echo "GET http://localhost:8080/api/users" | vegeta attack -rate=1000 -duration=30s | vegeta report
```

## Monitoring

RLIMITER provides comprehensive observability through:

- **Prometheus**: Metrics endpoint at `/metrics`
- **OpenTelemetry**: Traces, metrics, and logs via OTLP
- **Grafana**: Pre-built dashboards (see `monitoring/`)

See [Monitoring Documentation](SPEC.md#5-opentelemetry-integration) for details.

## Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) for details.

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Support

- 📖 [Documentation](SPEC.md)
- 🐛 [Issue Tracker](https://github.com/romanitalian/rlimiter/issues)
- 💬 [Discussions](https://github.com/romanitalian/rlimiter/discussions)
