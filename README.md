# EventHub 🎫

[![CI](https://github.com/DenizBitmez/event-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/DenizBitmez/event-hub/actions/workflows/ci.yml)
![.NET 9](https://img.shields.io/badge/.NET-9.0-512BD4?style=flat&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Seat_Holds-DC382D?style=flat&logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React-Vite_%2B_Tailwind-61DAFB?style=flat&logo=react&logoColor=black)

A high-concurrency full-stack event management and ticketing platform built with **.NET 9** and **React**, engineered to prevent overselling under extreme load through strongly consistent locking, distributed seat holds, and transactional payment workflows.

---

## Architecture

```mermaid
flowchart LR
    UI["React + Vite + Tailwind UI"] -->|REST & JWT| API[".NET 9 Web API\n(CQRS / MediatR)"]
    UI <-->|Real-Time Seat Status| Hub["SignalR (SeatHub)"]
    API --> PG[("PostgreSQL 16\n(FOR UPDATE Locks + Hangfire)")]
    API --> Redis[("Redis\n(Distributed Seat Holds)")]
    API --> Stripe["Stripe Payments\n(+ Health Checks)"]
    API --> TM["Ticketmaster Sync\n(Polly Resilience)"]
    Jobs["Hangfire Jobs\n(Reservation Cleanup & Reminders)"] --> PG
```

---

## Engineering Highlights

- **Zero-Oversell Concurrency Control:** Uses PostgreSQL **Pessimistic Locking (`SELECT ... FOR UPDATE`)** inside database transactions, backed by **Redis temporary seat holds** (`RedisReservationService` with in-memory fallback) and real-time seat updates via **SignalR (`SeatHub`)**.
- **Clean CQRS Architecture:** Commands and queries decoupled with **MediatR**, input validation via **FluentValidation**, API versioning (`Asp.Versioning`), and centralized error handling (`GlobalExceptionMiddleware`).
- **Payments & Resilience:** **Stripe** checkout & transactional ticket refunds, **Polly** resilience policies for external Ticketmaster event sync, and live **Health Checks** (PostgreSQL, Redis, Stripe) surfaced in the UI Health Dashboard.
- **Background Processing & Observability:** Scheduled **Hangfire** jobs (PostgreSQL-backed) for expired reservation cleanup and event reminders, plus structured **Serilog** logging.
- **Verification & Load Testing:** Dedicated concurrency, reservation, admin, and end-to-end verification suites under `Tests/` (including a .NET 9 `LoadTest` runner and Node.js race-condition scripts).

---

## Tech Stack

- **Backend:** C#, .NET 9 Web API, Entity Framework Core, MediatR, SignalR, Hangfire, Polly, FluentValidation, Serilog, Stripe.net
- **Data & Infrastructure:** PostgreSQL 16, Redis, Docker Compose, GitHub Actions
- **Frontend:** React, Vite, Tailwind CSS

---

## Getting Started

### Prerequisites
- Docker Desktop
- .NET 9 SDK
- Node.js 20+

### 1. Start Infrastructure (PostgreSQL & Redis)
```bash
docker-compose up -d
```

### 2. Configure Secrets & Run Backend API
Set your database connection string / Stripe keys via `.env` or .NET User Secrets (`dotnet user-secrets`), then start the API (migrations & seed data apply automatically):
```bash
dotnet run
```
*API & Swagger UI run at `http://localhost:5181`.*

### 3. Run Frontend UI
```bash
cd ui
npm install
npm run dev
```

### 4. Run Concurrency & Verification Tests
```bash
# Concurrent booking race-condition & full flow verification
node Tests/verify-concurrency.js
node Tests/verify-full-flow.js
node Tests/verify-reservation.js
node Tests/verify-admin.js

# .NET load test runner
dotnet run --project Tests/LoadTest/LoadTest.csproj
```

---

## License
Licensed under the MIT License — see [LICENSE](LICENSE) for details.