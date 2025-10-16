# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

wsproxy is a lightweight WebSocket-to-TCP proxy written in Go. It accepts WebSocket connections and proxies them to TCP destinations, primarily designed for proxying database connections (like PostgreSQL) over WebSocket. The entire application is contained in a single `main.go` file.

## Architecture

### Core Components

- **ProxyHandler** (`main.go:61-138`): HTTP handler that manages WebSocket upgrades and orchestrates the proxy connections
  - `ExtractProxyDest` (`main.go:84-113`): Determines target TCP address from either query parameter or Host header
  - `HandleWS` (`main.go:140-201`): Manages bidirectional data flow between WebSocket and TCP socket

### Connection Flow

1. Client connects to `/v1` endpoint with WebSocket upgrade request
2. Target address extracted from `?address=` query param OR Host header (depending on `USE_HOST_HEADER` config)
3. Address validated against `ALLOW_ADDR_REGEX` for security
4. WebSocket upgraded, TCP connection established
5. Two goroutines handle bidirectional proxying:
   - Main goroutine: WebSocket → TCP (synchronous read loop)
   - Background goroutine: TCP → WebSocket (async with proper cleanup on TCP close)

### Configuration

All configuration via environment variables (using `github.com/caarlos0/env/v6`):
- `LISTEN_PORT` (default: `:8080`): Main HTTP server port
- `PROMETHEUS_BIND` (default: `:2112`): Metrics endpoint port
- `ALLOW_ADDR_REGEX` (default: `^127.0.0.1:5432$`): Security regex for allowed TCP destinations
- `APPEND_PORT`: Optional port suffix to append to target addresses
- `USE_HOST_HEADER` (default: `false`): Use Host header instead of `?address=` query param
- `LOG_TRAFFIC` (default: `false`): Log base64-encoded traffic for debugging
- `LOG_CONN_INFO` (default: `true`): Log connection details

### Metrics

Prometheus metrics exposed on `/metrics` endpoint:
- `wsproxy_connections_total`: Counter of all connections processed
- `wsproxy_active_connections`: Gauge of current active connections
- `wsproxy_bytes_total{source="ws"|"tcp"}`: Byte counters for each direction

## Development Commands

### Build & Run
```bash
go build -o wsproxy
./wsproxy
```

### Linting
```bash
golangci-lint run
```

Configuration in `.golangci.yml` with strict linting rules enabled.

### Docker
```bash
# Build locally
docker build -t wsproxy .

# Run
docker run -d -p 80:8080 -p 2112:2112 \
  -e ALLOW_ADDR_REGEX="^.*:5432$" \
  wsproxy
```

### CI/CD
- **golangci-lint**: Runs on all pushes/PRs to master/main
- **Docker build**: Builds multi-platform (amd64/arm64) images on master pushes, publishes to ghcr.io

## Important Implementation Details

- **Security**: `ALLOW_ADDR_REGEX` is critical - empty regex allows ALL destinations (logged as warning)
- **Connection cleanup**: TCP close triggers WebSocket close via `WriteControl` with proper timeout
- **Buffer size**: 32KB buffer for TCP reads (`main.go:161`)
- **Message format**: Binary WebSocket messages used for TCP data
- **Server hardening**: `SecureListenAndServe` (`main.go:203-217`) includes `ReadHeaderTimeout` to prevent Slowloris attacks
