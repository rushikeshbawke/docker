# DevBoard

DevBoard is a full-stack project and task management app that runs locally with
Docker Compose. It combines a React interface, a Go/Gin REST API, and PostgreSQL
to demonstrate how a multi-service application can be built, connected, and
run in containers.

## What’s included

- A dashboard with project and task views, including a Kanban board.
- A Go API for projects, tasks, search, and health checks.
- PostgreSQL storage, initialized with the schema and sample data in `init/postgres`.
- OpenTelemetry instrumentation in the backend.
- Dockerfiles and Compose configuration for the frontend, API, and database.

## Technology

- **Frontend:** React, Vite, Tailwind CSS
- **Backend:** Go, Gin
- **Database:** PostgreSQL
- **Local orchestration:** Docker Compose

## Run locally

You’ll need Docker Desktop or Docker Engine with the Compose v2 plugin.

1. Copy the sample environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

   On macOS or Linux, use `cp .env.example .env`.

2. Build and start the services:

   ```sh
   docker compose up --build
   ```

3. Open the app at [http://localhost:8080](http://localhost:8080).

The API is available at `http://localhost:8081` (health check: `/health`).
PostgreSQL is published on port `5432`. You can change host ports and other
local settings in `.env`.

To stop the services, press `Ctrl+C` and run `docker compose down`. The database
volume is kept between runs. To also remove the database volume and its data,
run `docker compose down -v`.

The credentials in `.env.example` are for local development only; change them
before using this setup in any shared or production environment.

## Run checks without Docker

Backend tests:

```sh
cd backend
go test ./...
```

Frontend checks:

```sh
cd frontend
npm ci
npm test
npm run lint
```
