# Task & Notification Platform

**Python · FastAPI · SQLAlchemy (async) · PostgreSQL · Docker Compose**

A personal backend engineering project for an event-driven task management and notification platform. The goal is to explore service boundaries, asynchronous APIs, database transactions and authentication without coupling the business logic to the HTTP or persistence layers.

> **Project status:** AuthService is implemented in this repository. TaskService, NotificationService and message-broker integration are planned components, not yet implemented services.

## Authentication service

The current implementation provides a REST API for account management and session handling:

- User registration, authentication and profile management.
- Asynchronous database access using SQLAlchemy and asyncpg.
- JWT access tokens (HS256, 15-minute lifetime).
- Opaque refresh tokens (7-day lifetime) with SHA-256 hashes stored in PostgreSQL.
- Refresh token rotation: the previous refresh token is revoked when a new one is issued.
- Logout from the current session and revocation of all user refresh tokens.
- Password hashing using Argon2 via Passlib.
- Pydantic request validation and response schemas that do not expose password hashes.
- Database schema migrations with Alembic and a reproducible local development setup with Docker Compose.

The API uses HTTP-only cookies for authentication. Access tokens remain valid until they expire; revoking a refresh token prevents it from being used to obtain new access tokens.

## Architecture

### Implemented

```mermaid
flowchart LR
    Client[Client] -->|HTTP / REST| API[FastAPI routers]
    API --> Service[UserServices / AuthService]
    Service --> Repo[UserRepository / TokenRepository]
    Repo --> DB[(PostgreSQL)]
    API -. Dependency injection .-> Session[AsyncSession]
    Session --> DB
```

The service is organized into layers:

| Layer | Responsibility |
| --- | --- |
| `api/routers` | HTTP endpoints, request handling and cookie management |
| `api/deps.py` | Dependency injection and current-user authentication |
| `services` | Business logic and transaction boundaries |
| `repositories` | Database reads and writes |
| `models` | SQLAlchemy ORM models and relationships |
| `schemas` | Pydantic request and response validation |
| `core` | Configuration, password hashing and token operations |
| `db` | Async engine, session factory and declarative base |

### Target architecture

```mermaid
flowchart LR
    Client[Client] --> Auth[AuthService]
    Client -.-> Tasks[TaskService]
    Auth --> AuthDB[(Auth DB)]
    Tasks -.-> TasksDB[(Tasks DB)]
    Auth -. Account events .-> Broker[RabbitMQ]
    Tasks -. Task events .-> Broker
    Broker -.-> Notifications[NotificationService]
    Notifications -.-> NotificationsDB[(Notification DB)]
```

Solid connections represent the implemented service; dashed connections represent the planned architecture. Future services are intended to own their own data and communicate through HTTP and asynchronous events rather than querying another service's database directly.

## Technology stack

| Area | Currently used |
| --- | --- |
| Language / API | Python 3.12, FastAPI, Uvicorn |
| Validation / settings | Pydantic, pydantic-settings |
| Database | PostgreSQL 18, SQLAlchemy async, asyncpg |
| Migrations | Alembic, psycopg |
| Authentication | python-jose, Passlib (Argon2), SHA-256 |
| Infrastructure | Docker, Docker Compose |

## Repository structure

```text
project_root/
├── docker-compose.yml
└── services/
    └── auth_service/
        ├── app/
        │   ├── api/
        │   │   ├── deps.py
        │   │   └── routers/
        │   ├── core/
        │   ├── db/
        │   ├── models/
        │   ├── repositories/
        │   ├── schemas/
        │   ├── services/
        │   └── main.py
        ├── alembic/
        ├── alembic.ini
        ├── Dockerfile
        ├── requirements.txt
        └── pyproject.toml
```

## Local setup

Requirements: Git, Docker Engine and Docker Compose v2. These instructions are for a local development environment, not a production deployment.

### 1. Clone the repository

```bash
git clone https://github.com/Taichilli/pet_project_fastapi_event_drive.git
cd pet_project_fastapi_event_drive/project_root
```

### 2. Configure environment variables

Create or replace the local `project_root/.env` with development-only values:

```dotenv
POSTGRES_DB=auth_db
POSTGRES_USER=auth_user
POSTGRES_PASSWORD=local_dev_password
DATABASE_URL=postgresql+asyncpg://auth_user:local_dev_password@auth_db:5432/auth_db
JWT_SECRET_KEY=replace_with_a_random_secret
```

Generate a random JWT signing key (for example, `openssl rand -hex 32`) and use it as `JWT_SECRET_KEY`. The database credentials in `DATABASE_URL` must match the PostgreSQL variables. The database hostname is `auth_db`, the Compose service name.

Never commit real credentials or signing keys. The values above are local examples only.

### 3. Start the services and apply migrations

```bash
docker compose up -d --build
docker compose exec auth_db pg_isready -U auth_user -d auth_db
```

Wait until PostgreSQL reports that it is accepting connections. Then apply the migrations:

```bash
docker compose exec auth_service alembic upgrade head
```

- Swagger UI: <http://localhost:8001/docs>
- OpenAPI schema: <http://localhost:8001/openapi.json>
- Health check: <http://localhost:8001/health>

Use `docker compose logs -f auth_service` for application logs and `docker compose down` to stop the local environment.

## API endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/health` | Service liveness |
| `POST` | `/auth/register` | Register a user |
| `POST` | `/auth/login` | Authenticate and issue access / refresh cookies |
| `POST` | `/auth/refresh` | Rotate refresh token and issue a new access token |
| `POST` | `/auth/logout` | Revoke the session refresh token and clear cookies |
| `POST` | `/auth/logout-all` | Revoke all refresh tokens for the user and clear cookies |
| `GET` | `/users/me` | Read the authenticated user's profile |
| `PATCH` | `/users/me` | Update the authenticated user's profile |
| `DELETE` | `/users/me` | Delete the authenticated user's account |

The protected profile endpoints read the `access_token` cookie. The refresh and logout endpoints read the `refresh_token` cookie. Login and refresh also return an access token in JSON.

### Example: authentication flow

Run the following commands from a local shell after starting the service and applying migrations. Use a new email address if the example user already exists.

```bash
BASE_URL=http://localhost:8001
COOKIE_JAR=$(mktemp)

# Register
curl -fsS -X POST "$BASE_URL/auth/register" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Demo User","email":"demo@example.com","password":"DemoPass123!"}'

# Login and retain HTTP-only cookies locally
curl -fsS -X POST "$BASE_URL/auth/login" \
  -H 'Content-Type: application/json' \
  -d '{"email":"demo@example.com","password":"DemoPass123!"}' \
  -c "$COOKIE_JAR"

# Fetch the authenticated profile
curl -fsS "$BASE_URL/users/me" -b "$COOKIE_JAR"

# Refresh and update the cookie jar
curl -fsS -X POST "$BASE_URL/auth/refresh" \
  -b "$COOKIE_JAR" -c "$COOKIE_JAR"

# Logout
curl -fsS -X POST "$BASE_URL/auth/logout" -b "$COOKIE_JAR"
rm -f "$COOKIE_JAR"
```

## Database design

The AuthService owns two tables:

- `users`: ID, name, unique email, hashed password and registration timestamp.
- `refresh_tokens`: ID, user reference, unique token hash, expiration timestamp, creation timestamp and revocation flag.

Database constraints enforce unique emails and token hashes. Indexes support refresh-token lookups and filtering by user ID or expiration time. The schema is managed through versioned Alembic migrations.

## Roadmap

- [x] REST API for AuthService and user profiles
- [x] JWT access tokens and opaque refresh tokens with rotation
- [x] PostgreSQL models, async SQLAlchemy and Alembic migrations
- [x] Docker Compose development environment
- [ ] Automated unit and integration tests, including token expiration and concurrent refresh scenarios
- [ ] Production hardening: secure cookies over HTTPS, secret management, session invalidation and rate limiting
- [ ] TaskService and NotificationService with independent storage
- [ ] Event-driven communication using RabbitMQ
- [ ] Redis integration, observability and deployment configuration

## О проекте

Учебный pet-проект для демонстрации практических навыков Python backend-разработки. На текущем этапе реализован AuthService: регистрация, аутентификация, управление профилем, ротация refresh-токенов и асинхронная работа с PostgreSQL. Разделение на сервисы задач и уведомлений, интеграция брокера сообщений и дальнейшее развитие инфраструктуры входят в план проекта.
