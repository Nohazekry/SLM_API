# SLM API

A robust .NET Web API built for scalable backend operations, integrating relational data persistence with **Neon Postgres** and high-performance caching using **Upstash Redis**. The application is fully containerized using Docker for consistent development and deployment environments.

## Tech Stack
- **Framework:** .NET Web API (C#)
- **Database:** PostgreSQL (Neon Serverless Postgres)
- **Caching:** Redis (Upstash)
- **Containerization:** Docker & Docker Compose

## Architecture & Configuration
The API relies on environment variables for secure configuration across different environments. Make sure to configure the following variables before running the application:

| Variable | Description |
| :--- | :--- |
| `ASPNETCORE_ENVIRONMENT` | Application environment (`Development` / `Production`) |
| `ConnectionStrings__DefaultConnection` | PostgreSQL connection string (Neon) |
| `ConnectionStrings__Redis` | Redis connection string (Upstash) |

## Getting Started

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/)
- [Docker](https://www.docker.com/) (optional, for containerized run)

### Local Setup
1. Clone the repository:
   ```bash
   git clone [https://github.com/Nohazekry/SLM_API.git](https://github.com/Nohazekry/SLM_API.git)
   cd SLM_API
