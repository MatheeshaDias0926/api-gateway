# API Gateway — Smart Campus Services

Nginx-based API Gateway that routes requests to all four microservices with path-based routing.

## Architecture

```
Client → API Gateway (port 80)
            ├── /auth/*          → Auth Service (3001)
            ├── /courses/*       → Course Service (3002)
            ├── /timetable/*     → Timetable Service (3003)
            └── /notifications/* → Notification Service (3004)
```

## Features

- **Path-based routing** to all 4 microservices
- **Security headers** (X-Frame-Options, CSP, XSS protection)
- **Rate limiting** (30 req/sec with burst of 20)
- **Proxy timeouts** (10s connect, 30s read)
- **Health check** endpoint at `/health`
- **Non-root** Nginx container

## Run with Full Stack

Use the master `docker-compose.yml` in the project root to run all services:

```bash
cd "CTSE assignment"
docker-compose up --build
```

## License

MIT
