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

## Production Deployment

- **API Gateway URL:** [YOUR_API_GATEWAY_URL]
- **Auth Service:** https://auth-service-9b2b.onrender.com
- **Course Service:** https://course-service-5bk1.onrender.com
- **Timetable Service:** https://timetable-service-vzzm.onrender.com
- **Notification Service:** https://notification-service-e8ve.onrender.com

> All frontend and client API calls should use the API Gateway URL above. The gateway will route requests to the correct backend service.

## CI/CD & Security

- Automated build, test, and deploy via GitHub Actions
- Static analysis: SonarCloud
- Dependency scanning: Snyk

---

## Run with Full Stack

Use the master `docker-compose.yml` in the project root to run all services:

```bash
cd "CTSE assignment"
docker-compose up --build
```

## License

MIT
