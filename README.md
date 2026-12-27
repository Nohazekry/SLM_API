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

---

**ملحوظة سريعة عشان شكل البورتفوليو يكمل:**
1. متنساش تمسحي ملف **`.env`** من GitHub لو فيه أي باسوردات حقيقية لـ Neon أو Upstash.
2. تقدري كمان تكتبي الوصف القصير ده في خانة **About** (أيقونة الترس فوق على اليمين في صفحة الـ Repo):
   > `.NET Web API integrated with Neon Postgres and Upstash Redis, containerized with Docker.`

```
## SLM
- **SLM** — *(خلي هنا وصفه وروابطه القديمة زي ما هي)*

## Arabi Smart Campus
منصة تعليمية/جامعية ذكية (أضفي سطر واحد يوضح فكرتها الفعلية).
- **Tech Stack:** React / Next.js / Tailwind *(عدّليها حسب اللي استخدمتيه)*
- **Demo:** [Live Demo](https://arabi-smart-campus-kdcjdri2x-isabellethekri-7123.vercel.app) *(Hosted on Vercel — repository not public)*
- 
