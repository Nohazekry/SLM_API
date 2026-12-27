# SLM API
**Live Demo:** [http://slm-api.runasp.net/](http://slm-api.runasp.net/)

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
 cp .env.example .env
   docker-compose up --build
   تفضلي وصف احترافي وجاهز تنسخيه وتحطيه مباشرة في ملف **`README.md`** على GitHub (باللغة الإنجليزية لأنها الأنسب للبورتفوليو والشركات).

اضغطي على الزر الأخضر **`Add a README`** في صفحة الـ Repo، وانسخي النص ده والصقيه جوه، وبعدين اضغطي **`Commit changes`**:

```markdown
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

```

2. Copy the example environment file and fill in your credentials:
```bash
cp .env.example .env

```


3. Run using Docker Compose:
```bash
docker-compose up --build

```


*(Or run directly via .NET CLI using `dotnet run` inside the API project directory).*

## Security Note

Sensitive credentials and connection strings are excluded from version control via environment variables. Always use `.env.example` as a reference template.

## Author

* **Noha Zekry** — [GitHub Profile](https://www.google.com/search?q=https://github.com/Nohazekry)

```

> `.NET Web API integrated with Neon Postgres and Upstash Redis, containerized with Docker.`

```
## SLM
- **SLM** —
- ## AcademiaPro Educational ERP
A comprehensive educational ERP (Enterprise Resource Planning) system designed to streamline institutional operations, manage student and faculty records, and centralize academic and administrative workflows.

- **Key Features:** Integrated administrative modules, responsive modern dashboard UI, and structured management of academic data.
- **Tech Stack:** React / Next.js / Tailwind CSS 
- **Live Demo:** [View Live App](https://academiapro-educational-erp-2wciirh6c-isabellethekri-7123.vercel.app/) *(Hosted on Vercel)*
## Arabi Smart Campus
منصة تعليمية/جامعية ذكية.
- **Tech Stack:** React / Next.js / Tailwind *
- **Demo:** [Live Demo](https://arabi-smart-campus-kdcjdri2x-isabellethekri-7123.vercel.app) *(Hosted on Vercel — repository not public)*
- ## Arabi Private Schools
A modern web platform designed for Arabi Private Schools to showcase school programs, streamline communication with parents and students, and deliver an intuitive Arabic-first experience.

- **Key Features:** Responsive modern UI, clear academic information layout, and easy navigation tailored for students and parents.
- **Tech Stack:** React / Next.js / Tailwind CSS 
- **Live Demo:** [View Live App](https://arabi-private-schools-pl3gogpl1-isabellethekri-7123.vercel.app) *(Hosted on Vercel)*
- 
