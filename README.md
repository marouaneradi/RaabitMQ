# CineStream — Event-driven Cinema Microservices

CineStream is a sample microservices project demonstrating an event-driven architecture for a cinema platform. Services communicate via RabbitMQ and the whole stack is containerized with Docker Compose for local development and testing.

Features
- Producer/consumer pattern with RabbitMQ (AMQP)
- Lightweight Node.js microservices for Films and Projections
- PHP-based Reservations service (Slim Framework)
- API Gateway that routes requests to services
- Docker Compose orchestration with RabbitMQ Management UI

---

## Table of contents
- [Project overview](#project-overview)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Quick start](#quick-start)
- [Docker setup](#docker-setup)
- [API endpoints](#api-endpoints)
- [RabbitMQ workflow](#rabbitmq-workflow)
- [Folder structure](#folder-structure)
- [Future improvements](#future-improvements)
- [Author](#author)
- [License](#license)

---

## Project overview

CineStream simulates a cinema backend that publishes film events from a `films` service into a RabbitMQ queue. A `projections` service consumes those events to build a projections catalog. A separate `reservations` service (PHP) represents the booking system. An API Gateway provides a unified HTTP entrypoint for clients.

This repository is suitable for learning event-driven integration patterns, Docker-based local development, and basic service decomposition.

---

## Architecture

High-level architecture:

```text
                 +-------------------+
                 |   API Gateway     |  (HTTP)  :3000
                 +---------+---------+
                           |
       +-------------------+-------------------+
       |                   |                   |
       v                   v                   v
 +------------+      +------------+      +---------------+
 | films svc  |      | projections|      | reservations  |
 | (producer) |      | (consumer) |      | (PHP Slim)    |
 | :3001      |      | :3002      |      | :3003         |
 +-----+------+      +-----+------+      +---------------+
       |                   |
       |   publish         |  consume
       +-------->  RabbitMQ <+---------
                 (broker)
                 5672 / 15672
```

Notes:
- The `films` service publishes JSON messages to a queue (e.g. `films_queue`).
- The `projections` service consumes messages from that queue and stores them in-memory (or simple persistence) for API responses.

---

## Technologies

- Node.js (Express)
- PHP (Slim Framework)
- RabbitMQ (AMQP)
- Docker & Docker Compose
- amqplib (Node.js AMQP client)

---

## Quick start

Prerequisites
- Docker Desktop (Windows)
- Docker Compose v2+

From repository root:

```powershell
# Build and start all services
docker-compose up --build

# Or run detached
docker-compose up --build -d

# Stop and remove
docker-compose down
```

Check running containers and health with:

```powershell
docker-compose ps
docker-compose logs -f
```

---

## Docker setup

The project uses a top-level `docker-compose.yml` to define services:

- `rabbitmq` — rabbitmq:3-management (ports: 5672 AMQP, 15672 UI)
- `api-gateway` — Node.js gateway (:3000)
- `microservice-films` — Node.js producer (:3001)
- `microservice-projections` — Node.js consumer (:3002)
- `microservice-reservations` — PHP app (:3003)

Environment variables (example in `.env`):

```env
RABBITMQ_USER=admin
RABBITMQ_PASS=admin123
RABBITMQ_URL=amqp://admin:admin123@rabbitmq:5672/
```

Important: containers must use the Docker service name `rabbitmq` in `RABBITMQ_URL` (not `localhost`).

---

## API endpoints

API Gateway: http://localhost:3000

Microservice Films (Producer) — http://localhost:3001
- GET /health — service health
- POST /api/films — publish a film event

Example request body (JSON):

```json
{
  "title": "Inception",
  "genre": "Sci-Fi",
  "duration": 148
}
```

Microservice Projections (Consumer) — http://localhost:3002
- GET /health — service health
- GET /api/projections — list received films/projections

Microservice Reservations (PHP) — http://localhost:3003
- GET / — reservations homepage or health

---

## RabbitMQ workflow

1. Client POSTs a film to `POST /api/films` on the `films` service (via API Gateway).
2. `films` service publishes a JSON message to `films_queue` in RabbitMQ.
3. `projections` service consumes messages from `films_queue`, processing and storing projection entries.
4. Clients retrieve projection data via `GET /api/projections`.

RabbitMQ management UI: http://localhost:15672 (use credentials from `.env`)

---

## Folder structure

Root layout (trimmed):

```text
Projet-RabbitMQ/
├─ docker-compose.yml
├─ .env
├─ api-gateway/
│  ├─ app.js
│  └─ Dockerfile
├─ microservice-films/
│  ├─ src/
│  │  ├─ app.js
│  │  └─ rabbitmq/producer.js
│  └─ Dockerfile
├─ microservice-projections/
│  ├─ src/
│  │  ├─ app.js
│  │  └─ rabbitmq/consumer.js
│  └─ Dockerfile
└─ microservice-reservations/
   ├─ public/index.php
   └─ src/ReservationController.php
```

See [docker-compose.yml](docker-compose.yml) for service names and network configuration.

---

## Future improvements

- Persist projections to a database (Postgres, MongoDB) instead of in-memory storage.
- Add authentication and authorization at the API Gateway.
- Implement message retry, dead-letter queues and idempotency for message handling.
- Add automated tests (unit + integration) and a GitHub Actions CI pipeline.
- Add observability: tracing (OpenTelemetry), structured logs, and metrics.

---

## Author

Marouane Radi

---

## License

ISC
