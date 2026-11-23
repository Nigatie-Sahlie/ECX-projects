# ECX Projects

Software engineering projects by **Nigatie Sahlie**, focused on building practical, maintainable applications and learning through complete delivery workflows.

## Projects

### DaycareApp

[`daycareapp/`](daycareapp/) is a full-stack multi-daycare management platform built with:

- **Live demo:** [http://54.246.254.169/](http://54.246.254.169/)

- **Backend:** ASP.NET Core 8 Minimal API
- **Frontend:** React 18 with Vite
- **Database:** PostgreSQL 16 and Entity Framework Core migrations
- **Authentication:** JWT bearer authentication with role-based authorization
- **Real-time features:** SignalR notifications
- **Infrastructure:** Docker Compose for development and production
- **Delivery:** GitHub Actions, Amazon ECR, and AWS deployment through Systems Manager

The application supports daycare administration, staff operations, parent access, attendance, daily reports, announcements, schedules, events, messaging, notifications, and password recovery.

See the [`daycareapp` README](daycareapp/README.md) for the actual implementation details, architecture, setup instructions, API behavior, testing, and deployment.

## Engineering themes

- Role-aware workflows and least-privilege access
- Tenant isolation between daycare centers
- Separation of frontend, backend, persistence, and deployment concerns
- Database migrations and integration testing
- Containerized local development and production deployment
- CI checks before publishing application images
- Configuration through environment variables rather than committed secrets

## Repository structure

```text
ECX-projects/
├── .github/workflows/       # CI/CD automation
├── daycareapp/
│   ├── backend/              # ASP.NET Core API and integration tests
│   ├── frontend/             # React/Vite web application
│   ├── docker-compose.yml    # Development stack
│   └── docker-compose.prod.yml
└── README.md
```

## Quick start

```bash
git clone https://github.com/Nigatie-Sahlie/ECX-projects.git
cd ECX-projects/daycareapp
cp .env.example .env
# Set POSTGRES_PASSWORD and JWT_KEY in .env
docker compose up --build
```

Open the frontend at [http://localhost:5173](http://localhost:5173). The app-specific README contains local, Docker, testing, email, migration, and production instructions.

## Author

**Nigatie Sahlie** — [GitHub](https://github.com/Nigatie-Sahlie)
