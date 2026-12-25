# Go-chat

A real-time chat server in Go. **Status: work in progress.**

## What works now

- An HTTP server built on Gin, with configurable host, port, and timeouts.
- A WebSocket handler (Gorilla WebSocket) registered at `GET /`.
- Graceful shutdown on `SIGINT` and `SIGTERM`.

## Planned

- User registration and JWT authentication.
- Chat rooms and persisted messages in PostgreSQL (GORM).
- A hub that broadcasts messages to connected clients.

The database and auth code exists under `internal/`, but it is not yet connected to the server.

## Configuration

| Variable                     | Default   | Description                    |
| ---------------------------- | --------- | ------------------------------ |
| `SERVER_HOST`                | `0.0.0.0` | Address to bind to             |
| `SERVER_PORT`                | `8000`    | Port to listen on              |
| `SERVER_READ_TIMEOUT`        | `10s`     | Max time to read a request     |
| `SERVER_WRITE_TIMEOUT`       | `10s`     | Max time to write a response   |
| `SERVER_READ_HEADER_TIMEOUT` | `5s`      | Max time to read request headers |
| `SERVER_IDLE_TIMEOUT`        | `15s`     | Max idle time for keep-alive connections |
| `SERVER_SHUTDOWN_TIMEOUT`    | `10s`     | Time allowed for graceful shutdown |

## Running

```bash
go run ./cmd/server
```

## Project layout

```
cmd/server/            Server entry point
configs/               Configuration loading
internal/adapter/      HTTP routes, handlers, and WebSocket
internal/application/  DTOs, mappers, and use cases
internal/domain/       Entities and repository interfaces
internal/infrastructure/  Database, repositories, and hub
internal/middleware/   Auth middleware
