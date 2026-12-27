# DeliverTool

# PROJECT_NAME

A live delivery dispatch platform: customers place orders, the system assigns the nearest available courier, and everyone follows the delivery in real time.

> **Status:** work in progress. Phase 1 (order to assigned courier) is being built.

## Why this project

Assigning couriers looks simple until things go wrong: two orders compete for the same courier, a service stops halfway through an assignment, or an event arrives twice. This project explores how to keep a distributed system correct in those situations.

## Tech stack

- **Backend:** Java 25, Spring Boot 4.2
- **Frontend:** Angular 22
- **Messaging:** Apache Kafka
- **Database:** PostgreSQL 18 with PostGIS, one database per service
- **Local environment:** Docker Compose

## Services

| Service | Responsibility | Status |
|---|---|---|
| Order | Order lifecycle, from placed to delivered | In progress |
| Dispatch | Courier availability and assignment | In progress |

The services never call each other directly or share tables. They communicate only through Kafka events.

## Roadmap

- [ ] **Phase 1:** place an order and assign a courier
- [ ] **Phase 2:** live courier tracking on a map, with a city simulator
- [ ] **Phase 3:** timeouts, retries and failure recovery
- [ ] **Phase 4:** arrival estimates and a live operations dashboard
- [ ] **Phase 5:** Kubernetes, CI/CD, tracing, load and chaos tests

## Running locally

Instructions will be added once the local environment is ready.
