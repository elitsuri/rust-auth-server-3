# rust-auth-server

> Rust Auth Server: Authentication server with Rust, Axum, JWT, and Redis sessions

##  Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Audit logging and activity history
- Background jobs for long-running workflows
- Admin analytics dashboard with operational metrics
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway
- Health checks, readiness checks, and structured logging
- Production-oriented environment configuration

##  Tech Stack
Rust, Axum, SQLite, Rusqlite

##  Architecture
Three-tier architecture: Rust, Axum backend, native frontend, PostgreSQL database. Containerized with Docker.

##  Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/rust-auth-server
cd rust-auth-server

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
