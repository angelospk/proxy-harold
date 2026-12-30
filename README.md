# Proxy Harold

<a href="https://deepwiki.com/angelospk/proxy-harold"><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a>

A self-hosted caching CORS proxy written in Go. Built as a lightweight alternative to public CORS proxies, with disk-backed caching, per-IP rate limiting, and SSRF protection.

## Features

- **HTTP/HTTPS proxying**: Fetches upstream URLs and returns responses with `Access-Control-Allow-Origin: *`.
- **BadgerDB caching**: Key-value cache on disk with configurable TTL (`X-Cache: HIT | MISS`).
- **Per-IP rate limiting**: Token bucket limiter with configurable rate and burst.
- **SSRF & size guards**: Blocks private/loopback targets (including DNS rebinding checks) and enforces a maximum response size.
- **Graceful shutdown**: Handles `SIGINT` and `SIGTERM` cleanly.

## Quick Start

```bash
go build -o proxy-harold ./cmd/server
./proxy-harold
```

By default the server listens on `http://localhost:8888`.

## Usage

```bash
# Proxy a request
curl "http://localhost:8888/?url=https://api.example.com/data"

# Check cache status
curl -I "http://localhost:8888/?url=https://api.example.com/data"

# Health check
curl "http://localhost:8888/health"
```

From browser JavaScript:

```javascript
const res = await fetch("http://localhost:8888/?url=https://api.example.com/data");
const data = await res.json();
```

## Configuration

All settings are configured via environment variables:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `8888` | HTTP listen port |
| `CACHE_TTL` | `1h` | Cache entry lifetime |
| `CACHE_DIR` | `./cache_data` | BadgerDB storage directory |
| `RATE_LIMIT` | `100` | Requests per second per IP |
| `RATE_BURST` | `200` | Token bucket burst size |
| `FETCH_TIMEOUT` | `30s` | Upstream request timeout |
| `MAX_RESPONSE_SIZE` | `10485760` | Maximum response body in bytes (10 MB) |

## Docker

Using Docker Compose:

```bash
docker-compose up -d
docker-compose logs -f
```

Or directly with Docker:

```bash
docker build -t proxy-harold .
docker run -p 8888:8888 -v $(pwd)/cache_data:/app/cache_data proxy-harold
```

If you want HTTPS without managing certificates, put it behind a Cloudflare Tunnel:

```bash
cloudflared tunnel --url http://localhost:8888
```

## API

### `GET /?url=<URL>`

Proxies the target URL and returns its response body and content type.

Response headers include `Access-Control-Allow-Origin: *`, `X-Cache: HIT | MISS`, and `X-RateLimit-Remaining`.

Errors return JSON:

```json
{"error": "message", "code": 400}
```

### `GET /health`

Returns `{"status": "ok"}`.

## Development

```bash
go test -v ./...
go test -race ./...
go run ./cmd/server
```

## License

MIT
