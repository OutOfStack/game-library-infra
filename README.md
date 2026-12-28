# game-library-infra

Infrastructure services for [game-library](https://github.com/OutOfStack/game-library) application. Includes distributed tracing, log management, and metrics collection.

## Services

The Kubernetes workflow deploys **Jaeger** for distributed tracing. It no longer deploys Zipkin. Docker Compose still starts both so the local Go example can export traces to each.

| Service | Description |
|---------|-------------|
| **Jaeger** | Distributed tracing system with native OTLP support |
| **Zipkin** | Legacy tracing backend for local development |
| **Graylog** | Log management platform (with MongoDB and OpenSearch) |
| **Prometheus** | Metrics collection and monitoring |
| **Grafana** | Metrics visualization and dashboards |

## Quick Start with Docker

> **Existing Graylog 7.0 volumes** — Back up MongoDB, OpenSearch and the Graylog journal before starting this stack. Run Graylog 7.1.13 with OpenSearch 2.19.4 first and verify ingestion. Stop Graylog, confirm all indices were created on OpenSearch 2.x, then upgrade OpenSearch to 3.7.0. Wait for green cluster health before starting Graylog 7.2.3. See the [Graylog upgrade guide](https://go2docs.graylog.org/current/upgrading_graylog/upgrading_graylog.html).

```sh
# Start all services
make all

# Or start individual services
make zipkin
make jaeger
make prometheus
make graylog
make grafana

# Stop all services
make stop

# Stop and remove volumes
make clean
```

## Access URLs and Credentials

| Service | URL | Credentials |
|---------|-----|-------------|
| Zipkin | http://localhost:9411/zipkin | No authentication required |
| Jaeger | http://localhost:16686 | No authentication required |
| Prometheus | http://localhost:9090 | No authentication required |
| Graylog | http://localhost:9000 | `admin:admin` |
| OpenSearch | http://localhost:9200 | No authentication (security disabled) |
| Grafana | http://localhost:3000 | `admin:admin` |

## Application metrics

Prometheus discovers annotated pods in the `game-library` namespace automatically. Add this to your Deployment's `spec.template.metadata`:

```yaml
labels:
  app: my-component # Prometheus job label
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/path: "/metrics"
  prometheus.io/port: "6060"
```

Declare the same TCP `containerPort` and serve `/metrics` on the pod interface. New components need no infra changes.

For the initial migration, deploy the annotated API, auth, and worker manifests before infra. The infra workflow reloads Prometheus.

game-library and auth (API and worker) serve `/metrics` on their debug port (`APP_DEBUG_ADDRESS`, 6060 in k8s), not on the API HTTP port.

Local Compose uses explicit targets in `docker-compose.yml`, matching the backend repos' local debug ports:

| Job | Target |
|-----|--------|
| `game-library` | `host.docker.internal:6060` |
| `game-library-worker` | `host.docker.internal:6061` |
| `game-library-auth` | `host.docker.internal:6062` |
| `game-library-auth-worker` | `host.docker.internal:6063` |

Run `make prometheus` after changing local targets.

## Graylog Setup

After starting Graylog, you need to create a GELF input to receive logs:

1. Open Graylog at http://localhost:9000 and log in with `admin`/`admin`
2. Go to **System** → **Inputs**
3. Select **GELF UDP** from the dropdown and click **Launch new input**
4. Configure the input:
   - **Global**: Check this box
   - **Title**: `GELF UDP`
   - **Bind address**: `0.0.0.0`
   - **Port**: `12201`
5. Click **Launch** and complete the setup wizard

The input will now accept GELF messages on UDP port 12201.
## Example Application

The `example/` folder contains a sample Go application demonstrating integration with all infrastructure services.

### Features

- **Distributed tracing** - OpenTelemetry with Zipkin exporter and OTLP exporter (Jaeger)
- **Graylog logging** - zap logger with GELF output
- **Prometheus metrics** - request counters, error counters, response duration histograms
- **Connected traces** - HTTP client and server spans are linked via trace propagation

### Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/data` | Returns in 10-100ms (random delay) |
| `GET /api/slow` | Returns in 200-1000ms (random delay), 10% error rate |
| `GET /metrics` | Prometheus metrics |
| `GET /health` | Health check |

### Running the Example

```sh
# Start infrastructure services first
make all

# Run the example app
make run-example
```

### Project Structure

```
game-library-infra/
├── .github/workflows/
│   └── main.yml          # CI/CD pipeline
├── .k8s/
│   ├── namespace.yaml    # Kubernetes namespace
│   ├── cert.yaml         # Let's Encrypt ClusterIssuers (HTTP-01 & DNS-01)
│   ├── secrets.yaml      # Secrets for MongoDB, Graylog, Cloudflare
│   ├── graylog.yaml      # Graylog deployment
│   ├── mongo.yaml        # MongoDB deployment
│   ├── opensearch.yaml   # OpenSearch deployment
│   ├── jaeger.yaml       # Jaeger deployment
│   ├── prometheus.yaml   # Prometheus deployment
│   └── zipkin.yaml       # Legacy manifest excluded from deployment
├── example/
│   ├── main.go           # Application entry point
│   ├── logger.go         # Zap + Graylog logger setup
│   ├── tracer.go         # OpenTelemetry tracer setup (Zipkin + OTLP exporters)
│   ├── metrics.go        # Prometheus metrics middleware
│   ├── handlers.go       # HTTP handlers
│   ├── client.go         # HTTP client with tracing + load generator
│   ├── go.mod
│   └── go.sum
├── docker-compose.yml    # Local development setup
├── Makefile              # Build and run commands
```
